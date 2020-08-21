# Ubuntu 系统汉语输入

目标：在 Ubuntu 系统中输入汉语。

区别：输入汉语和将系统语言设置成汉语不同。

标签：`system settings`，`language support`，`text entry`，`ibus`

(1) 添加汉语

`system settings-->language support`，(等待更新语言)。

> `language for menus and windows`表示设置系统语言，首行点亮的语言就是系统语言，其他行灰色的语言是系统中其他可用语言。如需更换成其他语言，在添加对应语言后，将该语言从列表中拖拽置首行，重启即可。

`install/remove languages...`，在列表中选择需要添加的语言，本例中选择`Chinese(simplified)`，在`installed`栏点选，选择`Apply`并退出。

> 添加的语言将出现在`language for menus and windows`的列表中。

(2) 选择输入系统

`keyboard input method system`下拉框选择`iBus`。

> `fcitx`系统如何使用？

(3) 添加汉语输入法

`system settings-->text entry`，`input sources to use`表格表示可用的输入法，左下角的`+-`号表示添加/移除某种输入法。选择`+`打开可用语言列表，从中选择`Chinese(Pinyin)(iBus)`和`English(US)`作为本例的输入法。

(4) 调整切换输入法的快捷键

`system settings-->text entry`，`switch to next source using`点击框内，在提示下按想用的快捷键。看到快捷键已经变成刚才的按下的键。

(5) 显示输入法菜单

`system settings-->text entry`，`show current input source in the menu bar`选框打勾。

(6) 退出重启后，上述配置生效。桌面右上角出现输入法菜单，快捷键切换不同输入法。

(7) 问题1：切换到拼音输入法后，打字是拼音/乱码。

> 打开终端(ctrl+alt+t)，输入：
>
> ```shell
> ibus-daemon -drx
> ```
>
> 即可修复上述问题。

(8) 问题2：用`ibus-setup`手动启动`iBus`失败，提示`iBus daemon is not started.Do you want to start it now?`仍无法启动。

试过：

从终端(ctrl+alt+t)重启：

```shell
killall ibus-daemon
ibus-daemon -d
```

安装`IBus`框架：

```shell
sudo apt-get install ibus
```

启动`IBus`框架：

```shell
im-switch -s ibus	
```

设置IBus框架：

```
ibus-setup
```

都没用。(1)-(7)过程反复了好几遍，突然就好了。

2020.08.21