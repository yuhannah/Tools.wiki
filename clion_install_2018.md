# CLion 2018 安装及破解

**重要！国内破解网站：http://idea.imsxm.com** 

## CLion 的简单介绍 

CLion 是以 IntelliJ 为基础，专为开发 C 及 C++ 所设计的跨平台 IDE ，可以在 Windows 、Linux 及 MacOS 使用。本文档介绍在 ubuntu 16.04 上安装 clion-2018.3.4 。

## Linux 平台 CLion 的安装及破解

- 得到 Linux 版 Clion 的`.tar.gz`的压缩包

  方法一：去官网直接下载  https://www.jetbrains.com/clion/

  方法二：使用 wget 命令直接获取安装包（没试过）

  wget https://download.jetbrains.8686c.com/cpp/CLion-2018.3.4.tar.gz

- 解压`CLion-2018.3.4.tar.gz`到~~当前文件夹~~（建议将软件安装到`/opt`文件夹下）

  ```shell
  # 将压缩包拷贝到 /opt文件夹下，注意 sudo 权限
  sudo cp ~/路径/CLion-2018.3.4.tar.gz /opt/
  # 在 /opt 文件夹下解压压缩包
  sudo tar -zxvf /opt/CLion-2018.3.4.tar.gz
  # 等待解压完成，出现 clion-2018.3.4 文件夹，最后可以删除压缩包
  sudo rm -rf /opt/CLion-2018.3.4.tar.gz
  ```

- 破解

  - 准备破解补丁，在 Jetbrains 系列破解网站https://www.imsxm.com/jetbrains-license-server.html中，找到破解补丁下载位置。

    **PS：该网站持续更新最新破解方法，以前的方法会失效，直接找到最新通知，根据说明进行破解。内容可能与文档不同，按照网页说明为准。**

    **PS：不同的补丁版本对应能够破解的最新软件版本不同，如果发生破解失败的情况，更换最新补丁重试即可。**

  - 下载当前最新破解补丁 JetbrainsIdesCrack-4.2-release-enc.rar （对应的最新的 CLion 版本为 2018.3.4 ），解压后得到 JetbrainsIdesCrack-4.2-release-enc.jar

  - 将破解补丁拷贝到 CLion 安装包的 bin 文件夹下

    ```shell
    sudo cp ~/路径/JetbrainsIdesCrack-4.2-release-enc.jar /opt/clion-2018.3.4/bin/
    ```

  - 修改 bin 文件夹下的`clion.vmoptions`和`clion64.vmoptions`文件

    ```shell
    # 开头添加破解补丁的路径
    -javaagent:/opt/clion-2018.3.4/bin/JetbrainsIdesCrack-4.2-release-enc.jar
    ```

    **PS：路径最好是绝对路径，不能包含空格和其他字符。**

- 修改`/etc`目录下的``hosts`文件

  ```shell
  # 添加下述内容
  0.0.0.0 account.jetbrains.com
  0.0.0.0 www.jetbrains.com
  ```

- 运行 clion-2018.3.4/bin/ 目录下的启动脚本`./clion.sh`，弹出激活码对话框，选择`Activation code`，输入下述破解码（自定义内容）即可完成破解

  ```c
  {
  "licenseId":"ThisCrackLicenseId",//随便填
  "licenseeName":"suxiaomi",//你的名字
  "assigneeName":"suxiaomi",//你的名字
  "assigneeEmail":"suxiaomi@imsxm.com",//你的邮箱
  "licenseRestriction":"Thanks Rover12421 Crack",//激活信息
  "checkConcurrentUse":false,
  "products":[//各个产品的代码以及过期时间
  {"code":"II","paidUpTo":"2099-12-31"},
  {"code":"DM","paidUpTo":"2099-12-31"},
  {"code":"AC","paidUpTo":"2099-12-31"},
  {"code":"RS0","paidUpTo":"2099-12-31"},
  {"code":"WS","paidUpTo":"2099-12-31"},
  {"code":"DPN","paidUpTo":"2099-12-31"},
  {"code":"RC","paidUpTo":"2099-12-31"},
  {"code":"PS","paidUpTo":"2099-12-31"},
  {"code":"DC","paidUpTo":"2099-12-31"},
  {"code":"RM","paidUpTo":"2099-12-31"},
  {"code":"CL","paidUpTo":"2099-12-31"},
  {"code":"PC","paidUpTo":"2099-12-31"},
  {"code":"DB","paidUpTo":"2099-12-31"},
  {"code":"GO","paidUpTo":"2099-12-31"},
  {"code":"RD","paidUpTo":"2099-12-31"}
  ],
  "hash":"2911276/0",
  "gracePeriodDays":7,
  "autoProlongated":false
  }
  ```

  **PS：如果启动脚本运行失败或者输入激活码后无法激活，说明破解补丁和 CLion 版本不匹配，更换新的破解补丁版本或者选择旧的 CLion 版本进行尝试。**

- 继续完成配置，打开 workspace ，选择自己的配置内容，最后新建或者加载工程

## 创建桌面启动图标

- 方法一：在安装 CLion 时勾选创建快捷方式

- 方法二：手动创建快捷方式（所有应用通用方法）

  如果在安装 CLion 的时候忘记了创建快捷方式，之后每次只能在终端运行`./clion.sh`。
  所以这里介绍一下怎么创建桌面快捷方式。

  1. 打开 usr/share/applications/

     ```c++
     cd /usr/share/applications/
     ```

  2. 用 sudo touch 命令创建一个 clion.desktop 文件

     ```c++
     sudo touch jetbrains-clion.desktop
     ```

  3. 用 sudo vim 打开这个文件，将路径和图标改一下

     ```c++
     [Desktop Entry]
     Version=1.0
     Type=Application
     Name=CLion
     Icon=/opt/clion-2018.3.4/bin/clion.svg
     Exec="/opt/clion-2018.3.4/bin/clion.sh" %f
     Comment=The Drive to Develop
     Categories=Development;IDE;
     Terminal=false
     StartupWMClass=jetbrains-clion
     ```

  4. 添加后就可以在 search 里面搜索到 CLion 了

## 快捷键参考手册

打开 IDE，`Help-->Keymap Reference`可打开快捷键参考手册。