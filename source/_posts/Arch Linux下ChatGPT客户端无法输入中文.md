---
title: Arch Linux 下 ChatGPT 客户端无法输入中文
date: 2026-11-29
tags:
  - Linux
  - ChatGPT
  - Fcitx 5
---

## 故障现象

在 Linux 上安装 ChatGPT 客户端后，我发现中文输入法无法正常输入中文。按键会直接以英文字母的形式输入。

## 使用 Wayland 启动参数

我先在 ChatGPT 的桌面启动项中添加 Wayland 输入法参数：

```bash
mkdir -p ~/.local/share/applications
cp -n /usr/share/applications/chatgpt.desktop ~/.local/share/applications/chatgpt.desktop
```

然后将用户目录中的 `chatgpt.desktop` 里的 `Exec` 修改为：

```ini
Exec=chatgpt --ozone-platform=wayland --enable-wayland-ime --wayland-text-input-version=3 %U
```

添加参数后，中文输入可以正常工作。为了确认原因，我检查了没有这些启动参数时的进程参数：

```bash
ps -eo pid,args | grep -i chatgpt
```

进程参数中出现了 `--ozone-platform=x11`。这说明客户端默认运行在 XWayland 下。

Wayland 程序通过 Wayland 文本输入协议接入输入法。XWayland 程序则依赖 GTK 输入法模块或 XIM。查询资料后，我发现可以通过 `GTK_IM_MODULE=xim` 或 `XMODIFIERS=@im=fcitx` 为 XWayland 程序配置输入法。

## 恢复 Fcitx 环境变量

我检查之前按教程创建的环境变量文件时，发现 `~/.config/environment.d/im.conf` 已经不见了。把配置文件补回后，不修改 ChatGPT 的启动参数也能唤出中文候选框。

配置内容如下：

```ini
# fix fcitx problem
GTK_IM_MODULE=fcitx
QT_IM_MODULE=fcitx
XMODIFIERS=@im=fcitx
SDL_IM_MODULE=fcitx
GLFW_IM_MODULE=ibus
```

![Fcitx 环境变量配置](https://picgocloud.com/m/8prdf4vz/8abedc51-5783-4f46-9f56-673cfac29373.png)

参考：[在 Wayland 下使用 Fcitx 5](https://fcitx-im.org/wiki/Using_Fcitx_5_on_Wayland/zh-cn)
