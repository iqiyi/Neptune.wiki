我们提供了Host和Plugin两个Sample示例

## 构建Plugin工程

打开工程代码，USB连接手机，在AS的Configuration里选择PluginApp，点击run生成插件apk，同时会自动将生成的apk拷贝到Host宿主工程的asset目录下

## 构建Host工程

在AS的Configuration里选择HostApp，点击run生成宿主apk，安装到手机上，点击界面上的安装插件和启动插件，可以看到插件界面被打开了。

Demo效果

![Demo展示](https://github.com/iqiyi/Neptune/blob/master/screenshots/host_sample.gif)

## AndroidSupport工程

演示宿主如何打包需要共享的jar包给插件业务使用，以及如何生成固定资源id的aar包