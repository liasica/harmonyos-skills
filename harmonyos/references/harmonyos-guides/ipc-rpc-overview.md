---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ipc-rpc-overview
title: IPC Kit简介
breadcrumb: 指南 > 应用框架 > IPC Kit（进程间通信服务） > IPC Kit简介
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:46+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:d6109e2dcb41760d14131e315f738a713c09f167455f5087c6a0d05f6d0c6aad
---

IPC Kit（进程间通信服务）为开发者提供进程间通信（IPC）与远程过程调用（RPC）能力，是HarmonyOS中实现跨进程、跨设备接口调用与数据传递的基础通信服务。其中，IPC面向设备内的跨进程通信，RPC面向跨设备的远程过程调用。二者采用统一的客户端-服务端（Client-Server）编程模型，开发者可使用一致的接口风格完成两类场景的开发。

HarmonyOS采用多进程架构，每个进程拥有独立的虚拟地址空间和资源，各进程相互隔离，无法直接访问彼此的内存与接口。这种隔离机制保障了系统的安全性与稳定性，但也意味着：当应用需要调用其他进程（如系统后台服务）提供的接口、与其他进程交换数据，或在多端协同场景下调用远端设备的能力时，必须借助一套通信机制来跨越进程边界。IPC Kit正是为此而生——它在进程间建立通信通道，让一个进程能够像调用本地方法一样使用另一个进程（甚至另一台设备上的进程）提供的服务，从而打破进程隔离带来的壁垒。开发者只需在客户端获取服务端的代理（Proxy）并发起请求，由服务端的Stub处理请求并返回结果，无需关注底层数据拷贝与传输细节。

此外，IPC Kit还通过MessageSequence提供丰富的数据序列化能力，支持基本数据类型、自定义对象、文件描述符等多种数据的跨进程传递；对于超过单次传输上限的大块数据，可通过匿名共享内存（Ashmem）实现高效传输。并提供远端状态订阅（死亡通知）机制，当远端Stub对象所在进程退出或RPC通信连接断开时，自动触发回调以通知客户端清理资源。在语言支持上，IPC Kit提供ArkTS与C API两套接口，满足不同开发场景的需求。

## 基本概念

| 缩写 | 全称 | 中文描述 | 说明 |
| --- | --- | --- | --- |
| IPC | Inter Process Communication | 进程间通信 | 指设备内的进程间通信。 |
| RPC | Remote Procedure Call | 远程过程调用 | 指设备间的进程间通信。 |
| Client | Client | 客户端 | 请求服务的一端，称为代理（Proxy）。 |
| Server | Server | 服务端 | 提供服务的一端，称为Stub。 |

**说明** 

* 使用IPC和RPC进行跨进程通信时，需要先调用元能力的连接服务接口获取Proxy对象。IPC和RPC的典型使用场景包括：
* IPC典型使用场景是后台服务，后台服务通过IPC机制提供单设备跨进程接口调用与数据传递能力。
* RPC典型使用场景是多端协同，多端协同通过RPC机制提供跨设备远端接口调用与数据传递能力。

## 实现原理

IPC和RPC用于实现跨进程通信。IPC使用Binder驱动，适用于设备内的跨进程通信；RPC使用软总线驱动，适用于跨设备的跨进程通信。每个进程拥有独立的资源和内存空间，其他进程无法直接访问，因此需要使用IPC和RPC实现跨进程通信。

IPC和RPC采用客户端-服务端（Client-Server）模型。在使用时，Client进程可以获取Server进程的代理（Proxy），通过Proxy读写数据和发起请求，Stub处理请求并应答结果，实现进程间通信。

## 约束与限制

* 单个设备上跨进程通信时，传输的数据量最大为200KB。超过200KB的数据量传输可以使用[Ashmem](../harmonyos-references/js-apis-rpc.md#ashmem8)匿名共享内存。
* 不支持在RPC中订阅匿名Stub对象（没有向SAMgr注册的Stub对象）的[死亡通知](subscribe-remote-state.md)。
* 不支持把跨设备的Proxy对象回传到该Proxy对象指向的Stub对象所在的设备。
* 指向远端设备Stub的Proxy对象不能在本设备内二次跨进程传递。

## 模拟器支持情况

本Kit支持模拟器。

模拟器与真机存在通用差异，详情请参见“[模拟器与真机的差异](ide-emulator-specification.md#section1227613205203)”。
