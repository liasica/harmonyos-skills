---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-attach-arkts-debug
title: attach启动调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > attach启动调试
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:51+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:2dfd02e718eacc8e56f91f6c1c3a54c0c691c60d1168b7537a209d0dc75164b9
---

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 约束与限制

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示“**所选进程与当前项目的包名不匹配！**”，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/CbQkScDwSxKzgwJnjNh7lQ/zh-cn_image_0000002810326960.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=43B6386E6197F29CA9F1904E40AA9D826C431C3731D2DB1AE3B96DF56ED88B4A)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/-QD1vQvQRbKJJk8x1_cEKA/zh-cn_image_0000002838366895.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=44EBAB84E3B5DC0ABE007485BECF4305D0EA6A63ECF403CD9D99A97E414C25BF)
2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/QJgif3a-RfmZ2ZfVYh78mQ/zh-cn_image_0000002810326966.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=143EC41FFBBCDC47351C06238EE08C6506F882AB6C43879F05F27CD9D356A2B3)
3. 选择需要使用的调试配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/LitoPrfUSVqWFW_m1TSGWA/zh-cn_image_0000002838446909.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=1283E164FDE8BDA122520FC12767F1F1DA29936CEBDE1F24D3B99CD1762F063F)
4. 选择好调试配置进行附加调试后，**调试类型**不可改变，只可在**运行/调试配置**界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/hEY0xuYPSDSk2r6A1c_xDQ/zh-cn_image_0000002810166976.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=62D725024C1A77A3ED96EA352A91799BA3D71175EB25FDE5CC76922F06095B83)
5. 点击**确定**开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4/v3/_eJdXBmiSLGqiO210JKYcQ/zh-cn_image_0000002838366901.png?HW-CC-KV=V1&HW-CC-Date=20261230T011651Z&HW-CC-Expire=31536000000&HW-CC-Sign=B425B8C049EA3562086FDC9BA6AECAF2E5342684177907729D428D293BF78CFB)
