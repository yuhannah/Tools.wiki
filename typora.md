# 下载

```c++
# or run:

# sudo apt-key adv --keyserver keyserver.ubuntu.com--recv-keys BA300B7755AFCFAE

wget -qO - https://typora.io/linux/public-key.asc | sudo apt-key add -

# add Typora's repository

sudo add-apt-repository 'deb https://typora.io/linux ./'

sudo apt-get update

# install typora

sudo apt-get install typora
```


# 设置

文件->偏好设置

- Markdown扩展语法：全部打勾选取(启用公式编辑等快捷键功能)
- 图片插入：复制图片到./assets文件夹 + 全部打勾选取(防止插入图片链接失效)
- 其他

# 语法

待补充