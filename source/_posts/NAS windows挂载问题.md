---
title: NAS windows挂载问题
date: 2026-12-01 16:26:33
tags:
  - NAS
  - windows
---


## NAS 挂载

我们实验室有一个位于校园网内网环境的 NAS，差不多 20 个 T 的空间。

一般而言，我们都是通过 Windows 的资源管理器挂载 SMB 来访问 NAS 存储服务。

但是 Windows 资源管理器挂载网络位置存在一个问题：在内网能够正常访问，但如果离开内网到公网的话，资源管理器会一直尝试连接 NAS 服务，但实际上当前网络并不存在这一个服务，导致 TCP 连接超时。连接不到就一直尝试重新连接，直到最后，有概率会导致整个资源管理器卡死、无响应、API 调用异常，以及不会自动更新。

这似乎是一个 windows 的 bug ，但是 Microsoft 一直没修
https://learn\.microsoft\.com/en\-us/answers/questions/4208421/file\-explorer\-slow\-hangs\-when\-mapped\-drive\-not\-ava


为了避免这种问题，可以选择到卡死的时候取消挂载网络位置，也可以选择

![image\.png](https://picgocloud.com/m/8prdf4vz/2cdecc60-0ddb-42db-95ce-f2afeacc4c75.png)

在这个地方添加，这种添加方式不会注册盘符，而资源管理器的自动轮询只会轮询有盘符的驱动

又或者使用脚本检测环境自动挂载或取消挂载?\(我还没试过\)
