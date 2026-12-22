---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-faq-0006
title: 蓝牙/星闪MTU协商与发送限制常见问题
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 常见问题 > 蓝牙/星闪MTU协商与发送限制常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4c452a67de375ae9e60b5e265639f862dd54e499f0b0b6631df84e2ce1f95a16
---

**Q：在BLE蓝牙开发流程中，setBLEMtuSize()接口在什么时候调用最合适？**

**A**：setBLEMtuSize()方法只能在调用[connect()](../doccenter-references/api/js-apis-bluetooth-ble.md#connect-1)接口成功连接上蓝牙之后调用。建议在调用[getServices()](../harmonyos-references/js-apis-bluetooth-ble.md#getservices)接口获取server端支持的所有服务能力之前调用。

**Q：星闪SSAP协议中，未协商MTU时每次最多能发送多少字节数据？**

**A**：未调用requestMtuSize接口协商MTU时，MTU取值与API版本有关：[旧版API](../doccenter-references/api/nearlink-ssap.md#requestmtusize)默认MTU为256字节、最高可协商到512，扣除协议头约8字节后，默认有效载荷约248字节；[新版API](../doccenter-references/api/js-apis-nearlink-ssap.md#requestmtusize)MTU取值范围为22-1024字节，默认251。协商成功后，单次最大可发送的有效数据为MTU减去协议头（约8字节）后的字节数。如需传输更大数据，应用层需自行实现分包发送和组包接收逻辑。
