---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ndk-development-faq-0008
title: 修改编译配置文件参数后导致so文件异常变大的问题如何处理
breadcrumb: FAQ > 应用框架开发 > NDK开发 > NDK开发 > 常见问题 > 修改编译配置文件参数后导致so文件异常变大的问题如何处理
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:23+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:c811b46b927c0c0584bf594d3c1a164bd719cf31a535fd4b68845b56ab1744e7
---

**Q：在模块级build-profile.json5里面添加"arguments": "-v -DOHOS\_STL=c++\_static"，本来是想要去除libc++\_shared.so的，结果修改编译配置后，so文件还异常变大，该如何处理？**

**A**：可通过如下方式来优化编译后的so大小：

* 设置构建类型参数-DCMAKE\_BUILD\_TYPE为Release来去除调试信息；
* 设置cppFlags参数为-s来剥离符号表信息；
* 设置-DOHOS\_STL来修改链接方式。参考[使用命令行CMake构建NDK工程](../harmonyos-guides/build-with-ndk-cmake.md)；
* 可以添加Os或Oz编译选项进一步减小大小。

以上参数可在模块级build-profile.json5中设置，设置"arguments"参数为"arguments": "-DOHOS\_STL=c++\_shared -DCMAKE\_BUILD\_TYPE=Release"，设置"cppFlags"参数为"cppFlags": "-s"。
