---
title: "Linux Kernel"
weight: 1
bookCollapseSection: true
bookFlatSection: false
bookHidden: false
bookComments: true
bookSearchExclude: false
---


内核在线源码站

https://elixir.bootlin.com/linux/v6.16/source


官方主站

Kernel.org：https://git.kernel.org/


Git 仓库（推荐）

git clone https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git


GitHub 镜像

git clone https://github.com/torvalds/linux.git

网页查看： https://github.com/torvalds/linux


下载指定版本源码包
wget https://cdn.kernel.org/pub/linux/kernel/v6.x/linux-6.12.tar.xz
tar xf linux-6.12.tar.xz

源码下载目录：
https://cdn.kernel.org/pub/linux/kernel/v6.x/
https://cdn.kernel.org/pub/linux/kernel/v5.x/


查看所有 tag
cd linux
git tag -l | tail


查看某个版本：
git tag -l "v6.*"

