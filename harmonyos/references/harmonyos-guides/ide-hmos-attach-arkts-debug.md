---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-attach-arkts-debug
title: attach启动调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > attach启动调试
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:35+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:69df81a9e624c664f5dca6725ce5ecbf0ae9a25ff4937b3be52e9b4ddc9d59d8
---

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 使用约束

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示“**所选进程与当前项目的包名不匹配！**”，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/AFoMHHxbTPap7w7nCkDJKg/zh-cn_image_0000002792001174.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=9686786796EDAE17BF09688820D10F0BD19722F778FD1511B0B9FE63B95CEE37)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/J9ul2QYHSwK5ZrJJ1gAYcg/zh-cn_image_0000002791841202.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DA86289F3DB5E93FA42BD8D5CB7D458B5BD52BD299194B352A5AB33E5BCF55A)
2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/VJ3nVoqwRGuhN01UoKZYRA/zh-cn_image_0000002791841204.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC9105D2FCF8701E1D0641D0C5946BA33F4C89FD95F2193C171465F675D5F899)
3. 选择需要使用的调试配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/sis345zrSPyxxzB5cOtEwg/zh-cn_image_0000002792001176.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=6975ACEB4577926ACFAE9173A22C53F4E0B76FA421B0505576B028DB69BDD940)
4. 选择好调试配置进行附加调试后，**调试类型**不可改变，只可在**运行/调试配置**界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/iuPtMzRzQ1uGSFIdClhsZg/zh-cn_image_0000002820721143.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DEFE2355B0373D605617673312C8E8D4DEF4FDDCAE0850DE2BAE8339A19D481)
5. 点击**确定**开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/8msrdi4CSrSO5wpNoT12wQ/zh-cn_image_0000002820681139.png?HW-CC-KV=V1&HW-CC-Date=20261201T092135Z&HW-CC-Expire=31536000000&HW-CC-Sign=14E954D715CC3EE1E825591495BDC08151BC9FBD377183F672634425782BF542)
