LDE，全名为 L Desktop Environment，可在 i386/amd64/mipsel(龙芯)/armv5/armv7 等平台上执行。最近，LDE正在准备向 iOS/Android 移动平台进行移植。LDE 项目旨在向用户提供一个低硬件门槛的桌面环境，在轻量化的前提下，尽可能实现更强大的功能。LDE 以 Qt 5 作为图形界面库，有强大的移植性，在 mipsel 以外的平台也可编译运行。LDE 提供了一些配套的可独立运行元件。LDE 使用 Openbox 为其默认视窗管理器，并且希望能够提供一个建立在可独立的套件上。

主页: http://xuzhuoyi.github.io

### 安装与编译

* Arch Linux: The whole desktop is available in the AUR as the `lxqt-desktop-git` metapackage.
* openSUSE: Git snapshots are available in `devel:cloverleaf:lxqt` for openSUSE:13.1 and openSUSE:Factory
* Ubuntu: Daily builds from git available in ppa:lubuntu-dev/lubuntu-daily (https://launchpad.net/~lubuntu-dev/+archive/lubuntu-daily), install lxqt-metapackage package.
* Gentoo: LXQt 0.7.0 is available in official portage tree(gentoo repository). To install, "emerge lxqt-meta". Also you can find ebuild files for git snapshots in qt overlay. If you need, do "layman -a qt" and emerge them.
* Slackware: SlackBuilds for git snapshots are available on Ponce's `slackbuilds.org` fork for -current. (https://github.com/Ponce/slackbuilds)
`AlienBob`'s repository  (http://taper.alienbase.nl/mirrors/people/alien/slackbuilds/lxqt/) also offers 14.1 and -current binary packages for the latest stable 0.7.0 release and an unified SlackBuild for building all components from source.