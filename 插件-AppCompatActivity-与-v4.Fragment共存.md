# 插件 AppCompatActivity 与 v4.Fragment共存

## 1. 先运行

```
gradlew pa:androidDependencies

```
获取当前appcompat版本依赖的support-fragment版本

![image.png](http://upload-images.jianshu.io/upload_images/1760078-b0e7c59ed58c37a4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

## 2. 将依赖的support-fragment 的class.jar拷贝出来，并重命名为fragment.jar ，放到libs 下。

![image.png](http://upload-images.jianshu.io/upload_images/1760078-845bd6e77a51daca.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


## 3. 修改dependencies
![image.png](http://upload-images.jianshu.io/upload_images/1760078-4a5983fc399da23e.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

注意步骤2 和4.

```
dependencies {

  compile 'com.qihoo360.replugin:replugin-plugin-lib:2.2.1'
  //由于fragment-26.1.0.jar 在libs目录下，所以注释掉fileTree，当然也可以不放在libs路径下
//  implementation fileTree(include: ['*.jar'], dir: 'libs')
    implementation ('com.android.support:appcompat-v7:26.1.0'){
    //移除appcompat对fragment的依赖，下面才能compileOnly
      exclude group: 'com.android.support', module: 'support-fragment'
    }
  compileOnly files('libs/fragment-26.1.0.jar')
  implementation 'com.android.support.constraint:constraint-layout:1.0.2'
  testImplementation 'junit:junit:4.12'
  androidTestImplementation 'com.android.support.test:runner:1.0.1'
  androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.1'
}

```


# 插件代码实现

直接看fragment的实现


```
package com.lehow.pa;

import android.os.Bundle;
import android.support.v4.app.Fragment;
import android.util.Log;
import android.view.LayoutInflater;
import android.view.View;
import android.view.ViewGroup;
import android.widget.Toast;
import com.qihoo360.replugin.RePlugin;

public class PAFragment extends Fragment {

  public PAFragment() {
  }

  @Override
  public View onCreateView(LayoutInflater inflater,  ViewGroup container,
       Bundle savedInstanceState) {

     Log.i("TAG", "onCreateView: getHostContext="+RePlugin.getHostContext());
     Log.i("TAG", "onCreateView: getPluginContext="+RePlugin.getPluginContext());
     Log.i("TAG", "onCreateView: getContext="+getContext());
     Log.i("TAG", "onCreateView: getApplicationContext="+getContext().getApplicationContext());

    //或者这样获取插件context。但是这样获取也有可能为null，如果插件的application没有初始化
    //最好的方式是在宿主提前调用这个
    //Context pluginContext = RePlugin.fetchContext("pa");


     //要用getPluginContext，否则会指向宿主的context，从而fragment_pa ID找不到
    return LayoutInflater.from(RePlugin.getPluginContext()).inflate(R.layout.fragment_pa, container, false);
  }

  @Override public void onViewCreated(View view,  Bundle savedInstanceState) {
    super.onViewCreated(view, savedInstanceState);
    view.findViewById(R.id.button).setOnClickListener(new View.OnClickListener() {
      @Override public void onClick(View v) {
        Toast.makeText(getActivity(), "PA PA PA", Toast.LENGTH_SHORT).show();
      }
    });
  }
}
```

## 注意两点
1. Fragment 是v4的
2. inflate view时的context，要用RePlugin.getPluginContext() 获取到插件的context（或者 使用fetchContext）

主要的配置在宿主，这里坑多

# 宿主的调用代码

## 获取插件的fragment并实例化

```
  private class MFragmentAdapter extends FragmentPagerAdapter {
    Fragment[] fragments;
    public MFragmentAdapter(FragmentManager fm) {
      super(fm);
      String paPluginName = "pa";
      final String paClassName = "com.lehow.pa.PAFragment";

      final ClassLoader paClassLoader = RePlugin.fetchClassLoader(paPluginName);//这里并不会保证插件的application进程被初始化
      //注意这里的坑，如果插件的fragment里面getPluginContext==null,那么这里必须调用fetchContext,才能实例化插件的application进程
      //插件fragment里面getPluginContext 才有效
      Log.i("TAG", "MFragmentAdapter: fetchContext="+RePlugin.fetchContext("pa"));
      try {
        Fragment fragmentPA =
            paClassLoader.loadClass(paClassName).asSubclass(Fragment.class).newInstance();
        fragments = new Fragment[] {
            AFragment.newInstance(), fragmentPA, AFragment.newInstance()
        };
      } catch (InstantiationException e) {
        e.printStackTrace();
      } catch (IllegalAccessException e) {
        e.printStackTrace();
      } catch (ClassNotFoundException e) {
        e.printStackTrace();
      }

    }

    @Override public CharSequence getPageTitle(int position) {
      return "A"+position;
    }

    @Override public Fragment getItem(int position) {
      return fragments[position];
    }

    @Override public int getCount() {
      return 3;
    }
  }
```
## 注意
### 1. 如果插件fragment里面getPluginContext==null,那么在插件里使用fetchContext也可能为空，最好的方式是在宿主里面提前fetchContext，以初始化插件的application


#### fetchClassLoader 和fetchContext 区别

给插件指定一个自定义的application，然后就能看到区别了。

![image.png](http://upload-images.jianshu.io/upload_images/1760078-d37942b90118177a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

fetchClassLoader：插件的application的 onCreate方法不会执行，所以getPluginContext  getHostContext都为null

fetchContext：插件的application 会被create and load。onCreate方法会被执行。

![image.png](http://upload-images.jianshu.io/upload_images/1760078-b94cb61b61ce6f6a.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

### 2. 宿主的application里面需要配置 setUseHostClassIfNotFound(true)

![image.png](http://upload-images.jianshu.io/upload_images/1760078-a98c4ca8ef071ec4.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)


[也可以参考官方Issue](https://github.com/Qihoo360/RePlugin/issues/353#issuecomment-329089626)

RePlugin类中并没有getPluginContext()接口，您可以通过fetchContext接口来主动获取插件的Context，如果您的插件并没有被load过，仅仅是在宿主中使用插件的Fragment，请务必先fetchContext一次插件的Context。

关于Fragment的使用，demo中有示例，如下：

```
   Context pluginContext = RePlugin.fetchContext("demo1");
   if (pluginContext != null) {
        ClassLoader d1ClassLoader = RePlugin.fetchClassLoader("demo1");//获取插件的ClassLoader
        try {
            Fragment fragment =
                    d1ClassLoader
                            .loadClass("com.qihoo360.replugin.sample.demo1.fragment.DemoCodeFragment")
                            .asSubclass(Fragment.class)
                            .newInstance();                                      //使用插件的Classloader获取指定Fragment实例
            getSupportFragmentManager().beginTransaction().add(R.id.container2, fragment).commit(); //添加Fragment到UI
        } catch (InstantiationException e) {
            e.printStackTrace();
        } catch (IllegalAccessException e) {
            e.printStackTrace();
        } catch (ClassNotFoundException e) {
            e.printStackTrace();
        }
    }
```
