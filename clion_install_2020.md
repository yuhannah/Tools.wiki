# CLion 2020 安装及破解

## 下载 CLion 2020

目前已有 CLion 2022 版。没有尝试过使用或破解。

官网下载`CLion-2020.3.4.tar.gz`。放在新建的`~/tools`文件夹下，专门用于安装软件。解压，进入`bin`文件夹，安装脚本在这里。

`./clion.sh`进行安装，默认配置，最后要激活时，选择30天试用，退出。

## 破解

需要破解文件`ide-eval-resetter-2.1.9.zip`。将破解文件直接拖入CLion代码编辑界面，不需要解压。

正确拖入后，会自动弹出窗口，提示需要重启应用插件：Plugin "jetbrains-agent" is installed. Restart WebStorm to apply changes in plugins?

选择`Restart`。弹出激活窗口，勾选是否需要自动定期重置试用时间：Auto reset before per restart

选择`Reset`立即重置试用时间。

可以通过以下两种方式进入重置试用时间界面：

方式一：`Help/Eval Reset`

方式二：没有默认打开项目的欢迎界面右下角，`Get Help/Eval Reset`

在`Eval Reset`界面可以查看上次重置时间`Last Reset Time`，和到期时间`UNTIL`

## 其他

如果按照上述操作，每次启动软件还是会出现激活窗口，说明激活失败。极有可能时之前破解过，或者修改过host文件。

解决办法：在`Help/Edit Custom VM Options`里，删除`-javaagent`这一行，把原先hosts文件里添加的官网网址删除，重启软件即可。

