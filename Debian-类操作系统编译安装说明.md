本页介绍如何在 Debian 类操作系统上手动编译安装 LDE。


重要提示
-------

如果你有能力并愿意维护本软件的 deb 打包工作（比如能够设立 Debian 软件仓库、保证同步更新），或者你就是 Debian 官方源维护者（如果可能），请在 Github 开 Issue 通知作者。

If you are able and willing to maintain the software package deb work (for example, can set up Debian software warehouse, ensure synchronous update), or are you just Debian official source maintenance (if possible), please inform the author of the Github Issue.


编译环境
-------

1. **安装必备的软件**。

    ```bash
    sudo apt-get install git build-essential devscripts
    sudo apt-get install libqt5core5a libqt5gui5 libqt5network5 libqt5webkit5-dev
    sudo apt-get install libqt5widgets5 qt5-qmake openbox razorqt-panel
    ```

    Debian 7 用户请注意，你需要切换到 Debian 8 源，[[切换到 Debian 8 源方法]]

2. **下载源代码**。

    ```bash
    git clone https://github.com/xuzhuoyi/LDE
    ```

    这会在当前目录下生成一个名为`LDE`的子目录。

3. **切换到`LDE`目录中的源代码目录`src`**。

    ```bash
    cd LDE/src
    ```


编译
----

你需要切换到 LDE 的源代码目录`LDE/src`

1. **使用 QMake 生成 Makefile**。

    ```bash
    qmake lde.pro
    ```

    **注意：这里的`qmake`必须是 QMake 3.0 以上版本，即 Qt 5 附带的`qmake`如果你同时安装了 Qt 4/5，请用绝对路径执行 Qt 5 的`qmake`**

2. **使用 Make 编译**。

    ```bash
    make
    ```


安装
---

**执行`install.sh`安装脚本**

```bash
sudo ./install.sh
```


升级
----

你需要切换到下载的`LDE`主目录(就是包含 README.md ldemanual.txt 的目录)

1. 为避免升级造成的问题，建议每次更新前，仔细阅读更新列表。

2. **同步源代码**。

    ```bash
    git pull
    ```

3. 从编译环境的第3步开始重新做一遍


使用
----
使用说明