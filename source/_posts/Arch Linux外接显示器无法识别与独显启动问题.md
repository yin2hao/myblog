---
title: Arch Linux 外接显示器无法识别与独显启动问题
date: 2026-11-29
tags:
  - Linux
  - Arch Linux
  - NVIDIA
---

## 故障现象

最近我在 Windows 和 Arch Linux 双系统之间切换。安装 Linux 时，我按教程配置了 `optimus-manager`，用来切换集显、混合输出和独显模式。

刚装好系统时，笔记本内屏和外接显示器都能正常显示。一次重启后，Linux 只能使用内屏，外接显示器无法识别。系统日志中持续出现 KWin Wayland 和 KScreen 相关记录。

![KWin Wayland 和 KScreen 日志](https://picgocloud.com/m/8prdf4vz/80e846e2-02fc-41a4-b232-8c01b92a33f6.png)

我尝试用 `optimus-manager` 从集显模式切换到混合输出模式。每次切换时，`optimus-manager-qt` 都会报错，切换无法完成。

![optimus-manager 错误日志](https://picgocloud.com/m/8prdf4vz/7e25808c-f6a5-4afa-9226-4587b5b4a491.png)

查看崩溃日志后，我发现故障发生在启动 NVIDIA 显卡的阶段。显卡启用失败后，桌面也无法使用连接到独显的外接显示接口。

## 排查结果

显卡切换涉及三个部分：

- **驱动层**：加载或卸载 NVIDIA 内核模块。
- **图形层**：选择桌面和应用使用的渲染显卡。
- **硬件层**：控制独显供电、PCIe 设备可见性和 MUX 显示线路。

`optimus-manager` 主要处理驱动层和图形层。它不能在固件已禁用独显时直接为独显供电。

我的华硕笔记本通过 ASUS-WMI 暴露了固件属性 `dgpu_disable`。当该属性的值不是 `0` 时，固件会禁用独显。此时 NVIDIA 驱动无法正常启动。

## 修复方式

我在 `optimus-manager` 的 `enable_nvidia` 脚本中加入检查。在加载 NVIDIA 驱动前，将 `dgpu_disable` 的当前值设为 `0`：

```sh
#!/bin/sh
set -eu

attr=/sys/class/firmware-attributes/asus-armoury/attributes/dgpu_disable/current_value

if [ "$(cat "$attr")" != 0 ]; then
    printf '0\n' > "$attr"
fi
```

完成修改后，`optimus-manager` 可以启动独显，外接显示器也恢复正常。

## 外接显示器无法识别的原因

显示接口由哪张显卡控制，取决于笔记本内部的硬件连接。如果 HDMI 接口连接到 NVIDIA 独显，独显未启用时，核显无法接管这个接口。

`nvidia_drm` 会把独显的显示接口提供给 Linux 显示系统。该模块没有正常加载时，KDE Wayland 无法检测接口，也无法读取显示器的 EDID 信息，因此不会显示外接显示器。
