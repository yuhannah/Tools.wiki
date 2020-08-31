# Aria2c文档

- 官方文档 <!--超详细-->

  > https://aria2.github.io/manual/en/html/index.html#

- 中文文档 <!--包括百度盘、迅雷等的浏览器脚本配置-->

  > http://aria2c.com/usage.html

- 12



# 在Firefox上安装配置aria2插件

- 在firefox插件库中搜索**Aria2**和**BaiduExporter**

  > https://addons.mozilla.org/zh-CN/firefox/addon/baidu-pan-exporter/

- 配置aria2中PRC SERVERS的`path=/home/yu/Downloads`，`protocal=http`，`host=192.168.1.109`(电脑IPv4，也有说是localhost)，其他默认即可
- 重启电脑
- 打开`aria2 download manager`，进入`details`，在`aria2 status`一栏看到状态为`connected`，代表连接成功可以使用
- 打开百度网盘，出现**导出下载**选项，选择`aria2 rpc`下载，建立下载任务并开始下载



# 在Ubuntu上安装配置aria2c

==安装成功，但是下载失败==

## 第一步、命令行安装：

```c
sudo apt-get install aria2
sudo mkdir /etc/aria2    #新建文件夹 
sudo touch /etc/aria2/aria2.session    #新建session文件
sudo chmod 777 /etc/aria2/aria2.session    #设置aria2.session可写 
sudo vi /etc/aria2/aria2.conf    #创建配置文件
```

## 第二步、aria2.conf文件配置

```c
dir=/home/username/Desktop/Downloads 
disable-ipv6=true

#打开rpc的目的是为了给web管理端用
enable-rpc=true
rpc-allow-origin-all=true
rpc-listen-all=true
#rpc-listen-port=6800
#断点续传
continue=true
input-file=/etc/aria2/aria2.session
save-session=/etc/aria2/aria2.session

#最大同时下载任务数
max-concurrent-downloads=20
save-session-interval=120

# Http/FTP 相关
connect-timeout=120
#lowest-speed-limit=10K
#同服务器连接数
max-connection-per-server=10
#max-file-not-found=2
#最小文件分片大小, 下载线程数上限取决于能分出多少片, 对于小文件重要
min-split-size=10M

#单文件最大线程数, 路由建议值: 5
split=10
check-certificate=false
#http-no-cache=true
```

## 第三步、启动aria2

```c
sudo aria2c --conf-path=/etc/aria2/aria2.conf
```

如果没有提示错误，按ctrl+c停止运行命令，转为后台运行：

```c
sudo aria2c --conf-path=/etc/aria2/aria2.conf -D
```

## 第四步、参数使用

使用 aria2 下载文件，只需在命令后附加地址即可。注意：命令是**aria2c**。比如我们下载ubuntu如：

```c
aria2c http://www.mirror.tw/pub/ubuntu/releases/jaunty/ubuntu-9.04-desktop-i386.iso
```

分段下载利用 aria2 的分段下载功能可以加快文件的下载速度，对于下载大文件时特别有用,为了**使用 aria2 的分段下载功能，你需要在命令中指定 s 选项**。如：

```c
aria2c -s 2 http://www.mirror.tw/pub/ubuntu/releases/jaunty/ubuntu-9.04-desktop-i386.iso
```

这将使用 2 个连接来下载该文件，s 后面的参数值介于 1~5 之间，你可以根据实际情况选择。
**使用 c 选项可以断点续传文件**如：

```c
aria2c -c http://www.mirror.tw/pub/ubuntu/releases/jaunty/ubuntu-9.04-desktop-i386.iso
```

下载 torrent 文件你也可以使用 aria2 下载 BitTorrent 文件。如：

```c
aria2c -o gutsy.torrent http://cdimage.ubuntu.com/daily-live/current/gutsy-desktop-i386.iso.torrent
```

关于 aria2 的更多用法，可以通过 man aria2c查阅。





