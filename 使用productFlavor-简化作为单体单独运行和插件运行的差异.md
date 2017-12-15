# implementation 和 compileOnly 
当pa作为单体独自调试运行时，需要 完整的 implementation appcompat,

而作为宿主的插件的时候，需要exclude implementation appcompat中的fragment，只compileOnly fragment

在编译的时候需要手动去更改，容易遗忘出错。

这个问题可以通过flavorDimensions 优雅的解决


```

  flavorDimensions "buildType","environment"

  productFlavors {

    //编译类型的维度

    //作为单体运行
    devSelf {
      dimension  "buildType"
    }

    //作为插件编译
    plugin{
      dimension  "buildType"
    }

    //环境的配置
    envOnline{

      dimension  "environment"
      buildConfigField 'String', 'API_HOST_URL', '"http://uat_api.fy13322.com/"'
    }
    envTmode{
      dimension  "environment"
      buildConfigField 'String', 'API_HOST_URL', '"http://192.168.10.217:7080/"'
    }
    envDev{
      dimension  "environment"
      buildConfigField 'String', 'API_HOST_URL', '"http://192.168.10.224:7080/"'
    }

  }
}

apply plugin: 'replugin-plugin-gradle'


dependencies {
  compile 'com.qihoo360.replugin:replugin-plugin-lib:2.2.1'
  devSelfImplementation 'com.android.support:appcompat-v7:26.1.0'


  //作为插件的时候才这样
  pluginImplementation('com.android.support:appcompat-v7:26.1.0') {
    exclude group: 'com.android.support', module: 'support-fragment'
  }
  pluginCompileOnly files('libs/fragment-26.1.0.jar')



  implementation 'com.android.support.constraint:constraint-layout:1.0.2'
  testImplementation 'junit:junit:4.12'
  androidTestImplementation 'com.android.support.test:runner:1.0.1'
  androidTestImplementation 'com.android.support.test.espresso:espresso-core:3.0.1'
}


gradle.startParameter.taskRequests.each {
  TaskExecutionRequest taskq ->
    println '==startParameter=taskRequest='+taskq
    if(taskq.args.toString().contains('assemblePlugin')){
      //作为插件编译的时候，才apply replugin，这样可以避免单体调试的时候replugin，Unzip Jar和Repackage依赖的jar包，这个过程太慢
      println '===plugin=replugin-plugin-gradle==='
      apply plugin: 'replugin-plugin-gradle'
    }
}


```

1. 先定义productFlavors  
2. 定义flavorDimensions  先定义productFlavors参与混合的维度
3. 定义指定Flavor 再编译时的依赖方式，gradle会自动处理

```

    //在devSelf 时Implementation
  devSelfImplementation 'com.android.support:appcompat-v7:26.1.0'


  //作为插件的时候才这样
  //在plugin 时Implementation 并exclude
  pluginImplementation('com.android.support:appcompat-v7:26.1.0') {
    exclude group: 'com.android.support', module: 'support-fragment'
  }
  //在plugin时 CompileOnly
  pluginCompileOnly files('libs/fragment-26.1.0.jar')
```

## 提高插件作为单体独自编译时的速度

由于apply replugin后，每次编译replugin就会Unzip Jar和Repackage依赖的jar包，这个过程实在太慢。

注意上面脚本最后的一段代码，获取当前gradle执行的task，如果是assemblePluginXXX则apply replugin，否则不apply。这样就可以在插件单体运行时，加快编译速度了。

```
gradle.startParameter.taskRequests.each {
  TaskExecutionRequest taskq ->
    println '==startParameter=taskRequest='+taskq
    if(taskq.args.toString().contains('assemblePlugin')){
      //作为插件编译的时候，才apply replugin，这样可以避免单体调试的时候replugin，Unzip Jar和Repackage依赖的jar包，这个过程太慢
      println '===plugin=replugin-plugin-gradle==='
      apply plugin: 'replugin-plugin-gradle'
    }
}

```
# Context获取

单体运行时context是当前的Context没有问题，但是在宿主中加载fragment时，context默认指向到了宿主的context，会导致layout的ID找不到，所以需要使用RePlugin.getPluginContext()

于是抽取了一个BaseFragment，分别放置在flavor 的devSelf和plugin 路径下，在各自里面做差异化的处理，保证子fragment代码的统一性

![image.png](http://upload-images.jianshu.io/upload_images/1760078-6403a84ef9fcaea9.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

