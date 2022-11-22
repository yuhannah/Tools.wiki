# linux 系统下 Clion 输入中文

1、在`bin/clion.sh`文件中加入下面三行

```
export XMODIFIERS="@im=ibus"
export GTK_IM_MODULE="ibus"
export QT_IM_MODULE="ibus"
```

2、点击菜单 `Help ->Edit Custom VM options` ，将 `-Drecreate.x11.input.method=true` 添加到最后一行

3、重启编译器