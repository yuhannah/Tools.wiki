# GPU 安装驱动

## (0)查询显卡型号，下载驱动

通过命令并没有找到显卡型号：

```
$ lshw -c display
WARNING: you should run this program as super-user.
  *-display               
       description: VGA compatible controller
       product: NVIDIA Corporation
       vendor: NVIDIA Corporation
       physical id: 0
       bus info: pci@0000:01:00.0
       version: a1
       width: 64 bits
       clock: 33MHz
       capabilities: vga_controller bus_master cap_list rom
       configuration: driver=nouveau latency=0
       resources: irq:126 memory:a2000000-a2ffffff memory:90000000-9fffffff memory:a0000000-a1ffffff ioport:3000(size=128) memory:c0000-dffff
WARNING: output may be incomplete or inaccurate, you should run this program as super-user.
```

```
$ lspci
00:00.0 Host bridge: Intel Corporation Device 9b33 (rev 05)
00:01.0 PCI bridge: Intel Corporation Sky Lake PCIe Controller (x16) (rev 05)
00:14.0 USB controller: Intel Corporation Device 06ed
00:14.2 RAM memory: Intel Corporation Device 06ef
00:15.0 Serial bus controller [0c80]: Intel Corporation Device 06e8
00:15.1 Serial bus controller [0c80]: Intel Corporation Device 06e9
00:16.0 Communication controller: Intel Corporation Device 06e0
00:17.0 SATA controller: Intel Corporation Device 06d2
00:1b.0 PCI bridge: Intel Corporation Device 06c0 (rev f0)
00:1c.0 PCI bridge: Intel Corporation Device 06b8 (rev f0)
00:1c.4 PCI bridge: Intel Corporation Device 06bc (rev f0)
00:1d.0 PCI bridge: Intel Corporation Device 06b0 (rev f0)
00:1f.0 ISA bridge: Intel Corporation Device 0685
00:1f.3 Audio device: Intel Corporation Device 06c8
00:1f.4 SMBus: Intel Corporation Device 06a3
00:1f.5 Serial bus controller [0c80]: Intel Corporation Device 06a4
01:00.0 VGA compatible controller: NVIDIA Corporation Device 1c31 (rev a1)
01:00.1 Audio device: NVIDIA Corporation Device 10f1 (rev a1)
04:00.0 Ethernet controller: Intel Corporation Device 15f3 (rev 02)
05:00.0 Non-Volatile memory controller: Samsung Electronics Co Ltd Device a808
```

上述显示VGA型号：**1c31**
但是官网没有1c31的型号信息。http://pci-ids.ucw.cz/read/PC?restrict=1

```
1c2c    Silicom Denmark    previously Fiberblaze
1c32    Highland Technology, Inc.    Used on V120 VME Crate Controller
1c33    Daktronics, Inc    
1c36    Annapurna Labs Ltd.    
1c3b    Accensus, LLC    
1c44    Enmotus Inc   
```

最后是根据另一台一样的高配电脑一样的显卡查询了驱动信息：**NVIDIA QUADRO P2200**

在NVIDIA官网找到最新驱动并下载：

https://www.nvidia.cn/Download/index.aspx?lang=cn

```
在下方的下拉列表中进行选择，针对您的 NVIDIA 产品确定合适的驱动。
产品类型:NVIDIA RTX/Quadro
产品系列:Quadro Series
产品家族:Quadro P2200
操作系统:Linux 64-bit
下载类型:生产分支生
语言:Chinese(Simplified)

Linux x64 (AMD64/EM64T) Display Driver
 
版本:     535.54.03
发布日期:     2023.6.14
操作系统:     Linux 64-bit
语言:     Chinese (Simplified)
文件大小:     331.03 MB
Quadro Series:

Quadro GV100, Quadro GP100, Quadro P6000, Quadro P5200, Quadro P5000, Quadro P4000, Quadro P2200, Quadro P2000, Quadro P1000, Quadro P620, Quadro P600, Quadro P400, Quadro M6000 24GB, Quadro M6000, Quadro M5000, Quadro M4000, Quadro M2000, Quadro K2200, Quadro K1200, Quadro K620
```

将下载好的驱动放在容易记住的目录下，后续安装没有图形界面，只能通过命令进行操作，方便起见，建议放在/home下。


## (1)查询是否使用nouveau驱动

```
$ lsmod | grep nouveau
nouveau              1724416  2
mxm_wmi                16384  1 nouveau
i2c_algo_bit           16384  1 nouveau
ttm                   106496  1 nouveau
drm_kms_helper        172032  1 nouveau
drm                   401408  5 nouveau,ttm,drm_kms_helper
wmi                    24576  5 asus_wmi,wmi_bmof,intel_wmi_thunderbolt,mxm_wmi,nouveau
video                  45056  2 asus_wmi,nouveau
```

## (2)禁用nouveau（添加到黑名单）

```
$ sudo gedit /etc/modprobe.d/blacklist.conf
```

# 在文件末尾添加下面两行

```
blacklist nouveau
options nouveau modeset=0
```

## (3)更新内核，否则禁用nouveau不起作用，会导致驱动安装失败

```
$ sudo update-initramfs -u
```

## (4)验证已经禁用nouveau，没有输出表示已经禁用

```
$ lsmod | grep nouveau
```

## (5)卸载已经安装的nvidia驱动

```
$ sudo apt-get remove --purge nvidia*
```

## (6)重启，重启后登陆界面分辨率变低，表示上述禁用成功

## (7)不要登陆，ctrl+alt+f1进入系统命令模式tty（纯命令，没有界面，要熟悉命令和目录）

## (8)输入账号密码

## (9)关闭图形界面，需要输入密码

```
$ sudo service lightdm stop
```

## (10)修改驱动权限

```
$ sudo chmod a+x NVIDIA-Linux-x86_64-535.54.03.run
```

## (11)安装驱动，参数不要opengl

```
$ sudo bash NVIDIA-Linux-x86_64-535.54.03.run  -no-opengl-files
```

## (12)等待安装完成，重启，重启后会恢复图形界面，登陆界面分辨率恢复，表示驱动安装成功

```
$ reboot
```

## (13)验证驱动安装成功

```
$ nvidia-smi
Fri Jun 16 18:08:03 2023       
+---------------------------------------------------------------------------------------+
| NVIDIA-SMI 535.54.03              Driver Version: 535.54.03    CUDA Version: 12.2     |
|-----------------------------------------+----------------------+----------------------+
| GPU  Name                 Persistence-M | Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp   Perf          Pwr:Usage/Cap |         Memory-Usage | GPU-Util  Compute M. |
|                                         |                      |               MIG M. |
|=========================================+======================+======================|
|   0  Quadro P2200                   Off | 00000000:01:00.0  On |                  N/A |
| 48%   38C    P8               5W /  75W |    117MiB /  5120MiB |      0%      Default |
|                                         |                      |                  N/A |
+-----------------------------------------+----------------------+----------------------+
                                                                                         
+---------------------------------------------------------------------------------------+
| Processes:                                                                            |
|  GPU   GI   CI        PID   Type   Process name                            GPU Memory |
|        ID   ID                                                             Usage      |
|=======================================================================================|
|    0   N/A  N/A      1039      G   /usr/lib/xorg/Xorg                          115MiB |
+---------------------------------------------------------------------------------------+
```

显卡驱动版本：Driver Version: 535.54.03

显卡驱动支持的CUDA版本（不代表安装了CUDA）：CUDA Version: 12.2

显卡编号，可以通过命令调用（export CUDA_VISIBLE_DEVICES=0）：GPU: 0

显卡型号：Name: Quadro P2200