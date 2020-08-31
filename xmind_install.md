# Ubuntu16.04LTS安装及破解 XMIND8 Pro

## 下载安装包

官网地址：http://www.xmind.net/download/linux/

## 安装

1. 解压xmind-8-update8-linux.zip压缩包，生成xmind-8-update8-linux文件夹
2. 将xmind-8-update8-linux文件夹移动到/opt目录下（应用程序安装目录）（`sudo mv /home/yu/Downloads/xmind-8-update8-linux /opt/`）
3. 打开终端，进入xmind-8-update8-linux目录，输入`sudo ./steup.sh`，安装必要的组件

## 运行

1. 安装完成后，在xmind-8-update8-linux目录下，如果是64位系统，进入XMind_amd64，32位系统进入XMind_i386
2. 输入`./XMind`运行xmind

## 快捷启动

1. 准备xmind快捷方式的图标，保存在`/opt/xmind-8-update8-linux/XMind_amd64/`目录

2. 创建快捷方式快速启动

   `sudo gedit /usr/share/applications/xmind.desktop`

   在applications目录下新建快捷方式xmind.desktop

3. 在xmind.desktop文件中输入：

   ```
   [Desktop Entry]
   Encoding=UTF-8
   Version=1.0
   Name=XMind
   Comment=The Most Popular Mind Mapping Software on The Planet
   Path=/opt/xmind-8-update8-linux/XMind_amd64
   Exec=/opt/xmind-8-update8-linux/XMind_amd64/XMind
   Icon=/opt/xmind-8-update8-linux/XMind_amd64/XMind.png
   Type=Application
   Categories=Application
   Terminal=false
   StartupWMClass=XMind;
   ```

   Exec=64位xmind的运行目录

   Icon=xmind快捷方式的图标的路径

   Type=Application 说明这是一个应用程序

   Categories=Application表示所属的大目录是Application的分类

   StartupWMClass=XMind防止运行时产生两个图标，仅保留名为`XMind`的图标

4. 
   最后，就可以在Application的目录下看到xmind的图标了，双击即可打开xmind 

## 激活

1. 下载XMindCrack.jar，链接：https://pan.baidu.com/s/1j8oFLu1C02-u9CuKjyc5kg 密码：md21
2. 将XMindCrack.jar移动到`/opt/xmind-8-update8-linux/`目录下
3. 修改hosts，在终端输入`sudo gedit /etc/hosts`，在文件最后一行添加0.0.0.0 www.xmind.net
4. 修改`/opt/xmind-8-update8-linux/XMind_amd64/XMind.ini`，在最后一行加上`-javaagent:/opt/xmind-8-update8-linux/XMindCrack.jar`（注意是XMindCrack.jar的目录）
5. 
   运行XMind，在帮助->序列号中输入自己的邮箱和序列号即可，序列号可用：`XAka34A2rVRYJ4XBIU35UZMUEEF64CMMIYZCK2FZZUQNODEKUHGJLFMSLIQMQUCUBXRENLK6NZL37JXP4PZXQFILMQ2RG5R7G4QNDO3PSOEUBOCDRYSSXZGRARV6MGA33TN2AMUBHEL4FXMWYTTJDEINJXUAV4BAYKBDCZQWVF3LWYXSDCXY546U3NBGOI3ZPAP2SO3CSQFNB7VVIY123456789012345`

