# Ubuntu16.04安装deb企业微信

之前用wine自己搞很费劲，实际上DeepIn团队已经帮我们做好了完整的企业微信包，只不过是基于DeepIn Linux的，我们可以在Ubuntu上安装一个DeepIn的容器，然后再安装企业微信。

## Step0：安装git

默认已配置Git等基本环境。

如果没有，如下图所示：

“Ctrl + Alt + T”打开terminal，执行如下命令安装git：

```
sudo apt install git
```

## Step1：下载deepin-wine-for-ubuntu

```
git clone https://github.com/wszqkzqk/deepin-wine-ubuntu.git
```

或者

```
git clone https://gitee.com/wszqkzqk/deepin-wine-for-ubuntu.git
```

## Step2：安装deepin-wine-for-ubuntu

cd到deepin-wine-for-ubuntu文件夹下面，执行安装命令，一路“Y”即可。

```
cd deepin-wine-for-ubuntu
./install.sh
```

## Step3：下载deepin企业微信

进入你想安装的文件夹根目录,我命名的是software，然后cd进入software，执行如下命令：

```
cd ~/software/
wget http://mirrors.aliyun.com/deepin/pool/non-free/d/deepin.com.weixin.work/deepin.com.weixin.work_2.4.16.1347deepin0_i386.deb
# 或者
wget http://mirrors.aliyun.com/deepin/pool/non-free/d/deepin.com.weixin.work/deepin.com.weixin.work_2.8.10.2010deepin0_i386.deb
```

其他诸如微信、QQ、淘宝、百度云盘、Foxmail、微信开发工具等资源下载地址：

```
http://mirrors.aliyun.com/deepin/pool/non-free/d/
```

## Step4：安装deepin企业版微信

在sofeware目录下，执行：

```
sudo dpkg -i deepin.com.weixin.work_2.4.16.1347deepin0_i386.deb
```

卸载
```
sudo dpkg -r deepin.com.weixin.work
```

## Step5：安装完毕

最后：在ubuntu的搜索器中搜索“wechat”，打开运行即可。

## 其他问题

（1）中文显示方块的问题

系统语言非中文时，中文全显示成方块，需要在
`/opt/deepinwine/tools/run.sh`
中将 WINE_CMD 那一行修改为
`WINE_CMD="LC_ALL=zh_CN.UTF-8 deepin-wine"`

（2）在微信或QQ中使用搜狗输入法

进入QQ和微信的默认安装目录：

```
cd /opt/deepinwine/apps
```

以QQ为例：

```
cd Deepin-QQ/
sudo vim run.sh
```

在文件的最上面添加：

```
set -e
export LANG=zh_CN.utf8
export XMODIFIERS="@im=fcitx"
export GTK_IM_MODULE="fcitx"
export QT_IM_MODULE="fcitx"
```

```
wq
sudo chmod +x run.sh
```

重启QQ就可以了。

（3）企业微信无法显示图片

原因：系统中缺少企业微信和微信需要的图片库。
```
sudo apt-get install libjpeg62:i386
```