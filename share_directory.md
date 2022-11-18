# 设置共享文件夹

目标：在虚拟机 ubuntu 系统中共享 win10 主机的目录

标签：`share`，`ubuntu`，`win10`

(0) 安装 vmware-tools

这一步必不可少，否则可能出现找不到`hgfs`文件夹，或者该文件夹下没有共享文件夹等情况。

(1) 启用共享文件夹

在关闭虚拟机 ubuntu 系统状态下，打开该虚拟机的设置`虚拟机-->设置-->选项-->共享文件夹`，在右侧上方选择`文件夹共享-->总是启用`

(2) 添加共享的主机目录

右侧下方`文件夹`框内是共享的主机的路径，点击下方的`添加`按钮，弹出添加共享文件夹向导，点击`下一步(N)>`，选择共享的目录，可以自定义共享目录的名称，指定共享文件夹的属性(`启用此共享(E)/只读(R)`)，最后点击`完成`。

(3) 在虚拟机 ubuntu 系统中找到共享的主机目录

打开虚拟机 Ubuntu 系统，查询共享文件夹名称`vmware-hgfsclient`。`/mnt/hgfs` 目录下就是共享的主机目录，进入后可以访问。

实践到这里是能够直接打开这个目录的，说明已经挂载了`mnt/hgfs`，目录下能查看到设置的共享文件夹。如果存在问题，继续下面的设置。

对`hgfs`进行挂载操作：

```
# 按道理说，安装好VMware Tools后，mnt下会出现hgfs，如果没有则先创建一个
sudo mkdir /mnt/hgfs

# 若挂载过，先取消挂载
sudo umount /mnt/hgfs

# 进行挂载 ShareVMware是上面查找的共享文件夹
sudo /usr/bin/vmhgfs-fuse .host:/ShareVMware /mnt/hgfs -o allow_other -o uid=1000 -o gid=1000 -o umask=022
# 挂载这一步可以简化命令
vmhgfs-fuse .host/ShareVMware /mnt/hgfs
```

需要重启虚拟机完成配置。

(4) 软连接

最后为了方便，可以将`/mnt/hgfs/share`创建软连接到`/home`目录下：

`ln -s /mnt/hgfs/share/ ~/share`