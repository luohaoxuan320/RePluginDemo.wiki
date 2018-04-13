该方案参考的是[RxLifecycle](https://github.com/trello/RxLifecycle)的实现

首先实现转换器


```

//定义一个BehaviorSubject
private final BehaviorSubject<ActivityEvent> lifecycleSubject = BehaviorSubject.create();


  public  <T> FlowableTransformer<T, T> io_main() {

    return new FlowableTransformer<T, T>() {
      @Override public Publisher<T> apply(Flowable<T> upstream) {
        return upstream.subscribeOn(Schedulers.io()).observeOn(AndroidSchedulers.mainThread());
      }
    };
  }

  //不能定义成<T> FlowableTransformer<T, T> 否则否编译报错
  public  <T> FlowableTransformer bindTolifecycle(final ActivityEvent lifeEvent) {

    return new FlowableTransformer<T, T>() {
      @Override public Publisher<T> apply(Flowable<T> upstream) {
        return upstream.takeUntil(takeUntilEvent(lifecycleSubject,lifeEvent).toFlowable(BackpressureStrategy.LATEST));
      }
    };
  }


  private  <R> Observable<R> takeUntilEvent(final Observable<R> lifecycle, final R event) {
    return lifecycle.filter(new Predicate<R>() {
      @Override
      public boolean test(R lifecycleEvent) throws Exception {
        return lifecycleEvent.equals(event);
      }
    });
  }

```


使用

```
 Flowable.interval(2, TimeUnit.SECONDS).compose(bindTolifecycle(ActivityEvent.DESTROY)).subscribe(new FlowableSubscriber<Long>() {
      @Override public void onSubscribe(Subscription s) {
        Log.i(TAG, "onSubscribe: ");
        s.request(Integer.MAX_VALUE);
      }

      @Override public void onNext(Long aLong) {
        Log.i(TAG, "onNext: "+aLong);
      }

      @Override public void onError(Throwable t) {
        Log.i(TAG, "onError: "+t);
      }

      @Override public void onComplete() {
        Log.i(TAG, "onComplete: ");
      }
    });
```

解除绑定

```
lifecycleSubject.onNext(ActivityEvent.DESTROY);
```

[参考文章](https://blog.csdn.net/mq2553299/article/details/78927617)