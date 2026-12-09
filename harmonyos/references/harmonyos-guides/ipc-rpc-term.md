---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ipc-rpc-term
title: IPC与RPC通信术语
breadcrumb: 指南 > 应用框架 > IPC Kit（进程间通信服务） > IPC与RPC通信术语
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:46+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:3bceda8c59aaf9064e729ae85c0a08ccd6416defc37b1203590fe310b915c48f
---

## D

### DeathRecipient；死亡通知

用于订阅远端Stub对象状态变化的通知机制。Proxy侧注册回调后，当远端Stub对象所在进程退出或RPC通信依赖的软总线连接断开时，自动触发回调通知，用于Proxy侧清理本地代理对象及相关资源。

## I

### Inter Process Communication (IPC)；进程间通信

基于Binder驱动实现的设备内跨进程通信机制。采用客户端-服务端模型，Client进程获取Server的Proxy代理后发起请求，Server端Stub处理请求并应答结果。典型使用场景为后台服务，提供单设备跨进程接口调用与数据传递能力。

## P

### Proxy；客户端对象

IPC/RPC通信模型中的客户端对象。Proxy持有远端Stub对象的引用，封装请求参数，通过Binder驱动（IPC）或软总线（RPC）将请求发送至Stub，并接收Stub返回的处理结果。Proxy使调用远端接口如同调用本地接口，屏蔽底层通信细节。

## R

### Remote Procedure Call (RPC)；远程过程调用

基于软总线实现的跨设备进程间通信机制，采用与IPC相同的客户端-服务端模型和Proxy-Stub对应关系。典型使用场景为多端协同，提供跨设备远端接口调用与数据传递能力。与IPC的关键区别在于通信范围跨设备而非设备内。

## S

### Stub；服务端对象

IPC/RPC通信模型中包括服务端对象（Stub）和客户端对象（Proxy），Stub接收并处理Proxy发起的请求，返回处理结果。Stub定义具体的业务逻辑，Proxy实现对应的请求发起方法。
