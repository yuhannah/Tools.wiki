# 虚拟机 Ubuntu 系统自适应屏幕大小

目标：虚拟机 Ubuntu 系统自适应屏幕大小。

标签：`vmware tools`，`ubuntu`

>  可以解决的问题：
>
> (1) 虚拟机 ubuntu 系统的屏幕很小，`查看-->自动调整大小-->自适应客户机`，没有效果。
>
> (2) `查看-->立即适应客户机(灰色)`
>
> (3) `虚拟机-->安装vmware tools(灰色)`
>
> (4) 安装`vmware tools`后，`查看-->立即适应客户机(还是灰色/点选没有反应)`

(1) 点亮`虚拟机-->安装vmware tools`

关闭虚拟机 ubuntu 系统，在`虚拟机-->设置`中将`CD/DVD`、`CD/DVD2`和`软盘(如果主机没有软盘，可以将该设备移除)`设置为`自动检测`，打开虚拟机 Ubuntu 系统，即可见`虚拟机-->安装vmware tools`为点亮状态。选择`安装vmware tools`，虚拟机将给出安装提示，步骤如下所示。

(2) 安装`vmware tools`

打开 ubuntu 系统，打开装载 `VMware Tools`的虚拟光驱，将`VMwareTools-9.2.0-799703.tar.gz`拷贝到桌面，并解压(命令解压或者右键解压)。

进入`vmware tools`文件夹中，执行以下命令：

```shell
sudo ./vmware-install.pl
```

按照提示选择默认配置。等待安装完成，重启虚拟机系统。

(3) 补充

如果安装`vmware tools`并重启后，还是不能`立即适应客户机(灰色)`，在终端执行以下命令：

```shell
sudo apt-get install open-vm-tools
```

即可自动调整屏幕大小。