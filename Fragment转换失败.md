在插件化集成plogin的时候 

报错，提示Fragment转成失败
```
 Caused by: java.lang.ClassCastException: com.lehow.plogin.LoginFragment cannot be cast to android.support.v4.app.Fragment
```

因为我已经剥离了v4的fragment，而还是出现这样的问题，初步怀疑是因为引用的其他lib或者module里面依赖到了v4的fragment。

在AS的 Terminal中输入如下

```
gradlew plogin:dependencies

```

输出的结果中搜索，确实发现了fragment的依赖
![image.png](https://upload-images.jianshu.io/upload_images/1760078-f91732b5f13a4e16.png?imageMogr2/auto-orient/strip%7CimageView2/2/w/1240)

于是在build_plugin中调整为如下配置，在plugin模式下CompileOnly fragment.jar,并且在编译和运行时都移除support-fragment（本质是aar lib）的依赖。

之前的依赖

```
dependencies {
    devSelfImplementation rootProject.supportAppcompat
    //插件编译时依赖repluginPluginLib
    pluginImplementation rootProject.repluginPluginLib

    //作为插件的时候才这样
    pluginImplementation(rootProject.supportAppcompat) {
        exclude group: 'com.android.support', module: 'support-fragment'
    }
    pluginCompileOnly files('../build_config/p_libs/fragment-26.1.0.jar')
}
```

调整后
```

dependencies {
    implementation rootProject.supportAppcompat
    //插件编译时依赖repluginPluginLib
    pluginImplementation rootProject.repluginPluginLib

    //作为插件的时候才这样
    pluginCompileOnly files('../build_config/p_libs/fragment-26.1.0.jar')
}

android.applicationVariants.all{
    variant ->
        if(variant.flavorName.startsWith("plugin")) {
            println("flavorName="+variant.flavorName)
            variant.getCompileConfiguration().exclude group: 'com.android.support', module: 'support-fragment'
            //getRuntimeConfiguration 运行时移除，相当于CompileOnly，只在编译时参与。
            // 而support-fragment本质是aar依赖，不能只CompileOnly，需要编译时也移除，所以必须上面这句
            variant.getRuntimeConfiguration().exclude group: 'com.android.support', module: 'support-fragment'
        }
}
```
