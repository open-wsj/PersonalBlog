---
title: "在 Ubuntu 24.04 安装 QEFI Entry Manager：Qt6 依赖与 efibootmgr 覆盖"
abbrlink: qefi-entry-manager-ubuntu-24-04-an-zhuang
date: "2026-12-12 22:40:00"
updated: "2026-12-12 22:40:00"
categories:
    - "Linux 桌面"
tags:
    - UEFI
    - Qt6
    - Ubuntu
    - EFI 启动项
desc: "在 Ubuntu 24.04 上装 QEFI Entry Manager v0.5.0 时踩到的两个坑：Qt6 运行库包名变成了 t64 变体，官方 deb 又声明了一个在 Ubuntu 上不存在的依赖 qt6-base。顺带记录重打包修依赖、efibootmgr 被覆盖的处理，以及桌面快捷方式的做法。"
---

QEFI Entry Manager 是一个 Qt 写的 UEFI 启动项管理 GUI，能改启动顺序、临时指定下次启动的系统、启停或删除启动项，还能顺带看看 EFI 系统分区。项目地址在 [Inokinoki/QEFIEntryManager](https://github.com/Inokinoki/QEFIEntryManager)，这次装的是 `v0.5.0`（release 名 Koa）。

目标机器是 Ubuntu 24.04.5 LTS，x86_64。整个过程不复杂，但有两个依赖相关的坑值得记一下。

## 选哪个安装包

Release 页面提供了 Windows 压缩包、Linux AppImage 和 Linux deb 三类，各自又分了 Qt5 / Qt6 两个构建。Ubuntu 24.04 自带的是 Qt 6.4，所以选 Qt6 的 deb：

```bash
mkdir -p /tmp/qefi && cd /tmp/qefi
curl -fL -o qefi-deb-qt6.zip \
  "https://github.com/Inokinoki/QEFIEntryManager/releases/download/v0.5.0/QEFI.Entry.Manager.x86_64.deb.Qt6.zip"
unzip -o qefi-deb-qt6.zip
# qefientrymanager-0.5.0-Linux.deb
```

如果不想动系统目录，AppImage 版本也可以；但它同样依赖系统里的 Qt6，除非用打包了 Qt 的构建。

## 坑一：Qt6 运行库在 Ubuntu 上叫 t64

直接 `dpkg -i` 之前先查一下缺什么：

```bash
dpkg-deb -x qefientrymanager-0.5.0-Linux.deb extracted
ldd extracted/usr/bin/QEFIEntryManager | grep "not found"
```

输出是典型的三个缺失：

```text
libQt6Widgets.so.6 => not found
libQt6Gui.so.6 => not found
libQt6Core.so.6 => not found
```

直觉上会去装 `libqt6widgets6`，但在 Ubuntu 24.04（noble）里这个包已经因为 64 位 time_t 迁移改名成了 `t64` 变体：

```bash
apt-cache policy libqt6widgets6      # 候选：(无)
apt-cache policy libqt6widgets6t64   # 候选：6.4.2+dfsg-21.1build5
```

所以要装的是：

```bash
sudo apt-get update
sudo apt-get install -y libqt6widgets6t64 libqt6gui6t64 libqt6core6t64
```

装完再跑一次 `ldd`，`not found` 应该变成 0 个。

## 坑二：deb 的依赖写成了 qt6-base

看一下包元数据：

```bash
dpkg-deb -I qefientrymanager-0.5.0-Linux.deb | grep Depends
# Depends: qt6-base
```

`qt6-base` 在 Ubuntu 上是**源码包**名，不是二进制包名（Debian 系也没有这个名字的二进制包），于是 `apt` 会认为依赖无法满足。此时如果直接：

```bash
sudo dpkg -i qefientrymanager-0.5.0-Linux.deb
```

dpkg 会拒绝配置；就算加 `--force-depends` 装上了，`apt-get check` 也会留下一个坏依赖：

```text
qefientrymanager : 依赖: qt6-base 但无法安装它
E: 有未能满足的依赖关系。
```

这种状态会让后续的 `apt install` / `apt upgrade` 都不舒服。与其留个坏状态，不如把 deb 拆开、改掉那一行依赖再重新打包，只改元数据，不动程序本体：

```bash
dpkg-deb -R qefientrymanager-0.5.0-Linux.deb build
sed -i 's/^Depends: qt6-base$/Depends: libqt6widgets6t64 | libqt6widgets6/' build/DEBIAN/control
grep '^Depends' build/DEBIAN/control
# Depends: libqt6widgets6t64 | libqt6widgets6

dpkg-deb -b build qefientrymanager-0.5.0-Linux-fixed.deb
sudo dpkg -i --force-overwrite qefientrymanager-0.5.0-Linux-fixed.deb
sudo apt-get check
```

`apt-get check` 不再报错，就说明依赖树干净了。

## 注意：它会覆盖 /usr/bin/efibootmgr

这个 deb 除了 GUI 本体，还自带一个改过的 CLI：

```text
/usr/bin/QEFIEntryManager
/usr/bin/qefientrymanager-launcher
/usr/bin/qefibootmgr
/usr/bin/efibootmgr -> qefibootmgr
```

也就是说系统里原来的 `efibootmgr`（来自 `efibootmgr` 包）会被符号链接顶掉。这是作者有意为之，用来支持它自己的额外功能；安装时需要用 `--force-overwrite` 才能覆盖已有的文件。

装完后验证一下读操作正常：

```bash
sudo qefibootmgr
# BootCurrent / Timeout / BootOrder ... 正常列出启动项
```

如果以后想让系统恢复原版，可以：

```bash
sudo apt install --reinstall efibootmgr
```

但恢复之后，这个工具的部分功能可能会受影响，按需取舍。

## 桌面快捷方式

deb 已经装了菜单项（`/usr/share/applications/qefientrymanager.desktop`），应用菜单里搜「EFI 启动管理器」就能找到。要在桌面再放一个入口，复制一份并标记为可信即可：

```bash
cp /usr/share/applications/qefientrymanager.desktop ~/Desktop/
chmod +x ~/Desktop/qefientrymanager.desktop
gio set ~/Desktop/qefientrymanager.desktop metadata::trusted true
desktop-file-validate ~/Desktop/qefientrymanager.desktop
```

`Exec` 指向的是 `qefientrymanager-launcher`，里面用 `pkexec` 提权，所以双击后会弹密码框，输完 sudo 密码才出界面——改启动项本来就需要 root。

## 小结

- Ubuntu 24.04 的 Qt6 运行库是 `libqt6core6t64 / libqt6gui6t64 / libqt6widgets6t64`，别去装没有候选的旧名字。
- 第三方 deb 的 `Depends` 不一定符合发行版的二进制包命名，先看 `dpkg-deb -I`，必要时重打包修依赖，比留下坏依赖状态干净。
- 这类 EFI 工具常会顺带覆盖 `efibootmgr`，装之前心里有数，装之后用只读命令验证一遍。
