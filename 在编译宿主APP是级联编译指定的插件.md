用于前面的编译，需要先编译插件，然后再把apk重命名为jar拷贝到宿主的assert下，比较繁琐，所以接下来就会在宿主中来级联编译指定的插件，实现一键编译运行。

在宿主的build.gradle中添加如下代码

`//定义打包是要参与编译的插件
def moduleName=[':pa':true]
import com.android.build.gradle.api.ApplicationVariant
android.applicationVariants.all{
    ApplicationVariant variant ->
        moduleName.findAll {it->it.value==true}.each { pluginModule->
            def pluginName=pluginModule.key
            def pluginPrj=rootProject.project(pluginName);

            //找到插件对应的assemble flavor task
            def subAssemble=pluginPrj.tasks.
                getByPath("$pluginName:${variant.assemble.name.replace('assemble','assemblePlugin')}")

            subAssemble.doLast {
                def apkName="${pluginPrj.name}-plugin-${variant.flavorName}-${variant.buildType.name}.apk"
                def chars=variant.flavorName.chars
                chars[0]=chars[0].toUpperCase() //首字母大写
                copy {
                    //从插件的生成的apk 路径
                    from "../../${pluginPrj.parent.name}/${pluginPrj.name}/build/outputs/apk/plugin${chars}/${variant.buildType.name}/${apkName}"
                    //拷贝到宿主的assert下
                    into "/src/main/assets/plugins/"
                    //并且重命名
                    rename("${apkName}", "${pluginPrj.name}.jar")
                }
            }

            //app的assemble flavor 的preBuild task依赖 插件 对应的 assemble flavor
            //防止上面拷贝插件的jar没有打包到app的apk里面
            variant.preBuild.dependsOn subAssemble
        }
        //先卸载，防止插件不及时更新
        variant.assemble.dependsOn variant.uninstall
}
`
同时需要调整插件中 关于提速对Replugin的gradle的处理

插件的调整如下，通过自定义的gradle来判断添加
`
class GreetingPlugin implements Plugin<Project> {
  void apply(Project project) {

    project.gradle.startParameter.taskRequests.each { TaskExecutionRequest taskq ->
      println '==startParameter=taskRequest=' + taskq
      if (taskq.args.toString().contains('assembleDevSelf')) {
        //在DevSelf下就不apply replugin。这样调整主要是方便宿主直接打包插件时能apply replugin
      }else if(taskq.args.toString().contains('assemble')){//防止 sync gradle的时候replugin插件运行
        //作为插件编译的时候，才apply replugin，这样可以避免单体调试的时候replugin，Unzip Jar和Repackage依赖的jar包，这个过程太慢
        println '===plugin=replugin-plugin-gradle==='
        project.plugins.apply('replugin-plugin-gradle')
        project.apply {
          repluginPluginConfig {//配置replugin
            // Name of 'App Module'，use '' if root dir is 'App Module'. ':app' as default.
//            appModule = ':app'
          }
        }
      }
    }
  }
}

apply plugin: GreetingPlugin

`
