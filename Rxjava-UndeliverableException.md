数据发射器里有Thread.sleep(),取消订阅后


```
FATAL EXCEPTION: RxCachedThreadScheduler-1
Process: com.lehow.plogin, PID: 29411
io.reactivex.exceptions.UndeliverableException: java.lang.InterruptedException
```

代码如下


```

//循环发送数据
Flowable.create(new FlowableOnSubscribe<Long>() {
      @Override public void subscribe(FlowableEmitter<Long> emitter) throws Exception {
        for (int i=1;i>0;i++) {
          Log.i(TAG, "subscribe: i=" + i +" Thread="+Thread.currentThread());
          emitter.onNext((long) i);
          //睡眠
            Thread.sleep(2*1000);
            
             //  emitter.onError(e);这个抛出异常也会
        }
      }
    },BackpressureStrategy.BUFFER).compose(rxLifeCycleHelper.io_main()).compose(rxLifeCycleHelper.bindTolifecycle(
        RxLifeCycleHelper.ActivityEvent.DESTROY)).onTerminateDetach().subscribe(new FlowableSubscriber<Long>() {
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
    
    
    //取消订阅
    rxLifeCycleHelper.unsubscribe(RxLifeCycleHelper.ActivityEvent.DESTROY);
```

## 原因
是由于取消订阅后，发射器抛出的异常无人处理，导致Rxjava抛出异常，崩溃

[RxJava2 取消订阅后，抛出的异常无法捕获，导致程序崩溃](https://blog.csdn.net/sr_code_plus/article/details/77189478)

## 解决方案

```
RxJavaPlugins.setErrorHandler(new Consumer<Throwable>() {
      @Override public void accept(Throwable throwable) throws Exception {
        Log.i(TAG, "accept: errorHandle ="+throwable);
      }
    });
```
或者对Thread.sleep() try catch


```
Flowable.create(new FlowableOnSubscribe<Long>() {
      @Override public void subscribe(FlowableEmitter<Long> emitter) throws Exception {
        for (int i=1;i>0;i++) {
          Log.i(TAG, "subscribe: i=" + i +" Thread="+Thread.currentThread());
          emitter.onNext((long) i);
          try {
            Thread.sleep(2*1000);
          } catch (InterruptedException e) {
            e.printStackTrace();
            //emitter.onError(e); //如果这里二次抛出，就必须使用上面的方式setErrorHandler
            return;
          }
        }
      }
    },BackpressureStrategy.BUFFER).compose(rxLifeCycleHelper.io_main()).compose(rxLifeCycleHelper.bindTolifecycle(
        RxLifeCycleHelper.ActivityEvent.DESTROY)).onTerminateDetach().subscribe(new FlowableSubscriber<Long>() {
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
