---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-troubleshooting-0010
title: 如何解决TCPSocket发送数据报错"send failed, socket is 72, errno is 32"
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 故障排查 > 如何解决TCPSocket发送数据报错"send failed, socket is 72, errno is 32"
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:34+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:62b718c43bbb5936f0961b53e4f84b568fcd66ef86e340445ac83933b80122cb
---

## 问题现象

使用TCPSocket给打印机循环发送文件数据时中途报错：[socket\_exec.cpp:2654] send failed, socket is 72, errno is 32，但是使用Debug方式一步一步的执行可以发送成功，如何解决？

## 定位过程

* 通过TCPDump日志分析是否对端主动关闭连接。
* 检查是否循环发送数据量过大导致服务端处理不过来。

## 分析结论

通过抓取TCPDump日志进行分析，关键日志如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3c/v3/NhXuFCG4RuK3mGCiH0P6Eg/zh-cn_image_0000002828410479.png?HW-CC-KV=V1&HW-CC-Date=20261222T020933Z&HW-CC-Expire=31536000000&HW-CC-Sign=9554DF141075315ACA6AAB2A2A8B5ED7990648EBCCECDC9FA3E65D0EEFD9BF80 "单击放大")

结论如下：

* 在非Debug方式下，打印机主动发了一个RST，服务端主动关闭连接。
* 客户端已经发了大量的包，打印机还在应答前面的包，服务端处理不过来了。

## 修改建议

* 减小每次发送的数据大小。
* 在每次发送完添加Sleep延时50毫秒避免数据堆积。
