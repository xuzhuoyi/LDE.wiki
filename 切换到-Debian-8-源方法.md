Debian 7用户安装前请注意，LDE 的一个依赖只在 Debian Testing 源提供。
安装前可临时调整到 Testing 源，安装好后可以调回 Stable 源
，不会影响其他软件包的安装升级。
如果知道如何换成
 Testing 源，可以以自己的方法更换。
这里使用命令行文本编辑器 nano 作为示范：


**1.获得 root 权限**

```bash
su
```

**2.启动 nano**

```bash
nano /etc/apt/sources.list
```

**3.按下键使光标移到最后一行直接输入**

```
deb http://ftp.cn.debian.org/debian/ testing main
```

**4.按 Ctrl + X 退出，再按 Y 确认，最后按回车。**


**5.更新软件包列表。**

```bash
apt-get update
```

**注意：换到 Testing 源期间，最好不要使用 
apt-get dist-upgrade 命令升级。这样会更新到 Debian 8,
Wi-Fi 将会失效。**

**注意：完全安装完毕后可以删除新加的源。和刚才一样，
使用 nano 打开 sources.list，在刚添加的那行最开头加#。
Ctrl + X，Y，回车。保存并退出。**