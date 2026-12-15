---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-attach-arkts-debug
title: attach启动调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > attach启动调试
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:03+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:e007a8844287abd425598ca4556d49fd9227d88f363ea3c3232ebf299b6ef0c4
---

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 使用约束

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示“**所选进程与当前项目的包名不匹配！**”，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/NtfapgrbQZW62LTYPRGT_Q/zh-cn_image_0000002798751006.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=B92ECC4BCD0524C2AB8B3CB93962F014B44C27F272ABC8971672E9B605CA5BCD)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a9/v3/pXWqnWxQSwK9kvxkIh3xFw/zh-cn_image_0000002827190935.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F78068D7255E5B690A40AFAC4672DF605E9544928401091E2C51E6EA17A9F37)
2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/N0vDvNY_R1eyJTyeEJbW6A/zh-cn_image_0000002827190937.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=905F4CC1C48DBBD76EDD9025C7B46E885915E84FF49C5E846F37F9833459376D)
3. 选择需要使用的调试配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/EoaTH6-XRHq-LxUz7Ew84Q/zh-cn_image_0000002798591088.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=3CA0CA646CFB5DBF3C3B708587AB364FBB44663E3946FC3EB7CFF5CEBACCE15D)
4. 选择好调试配置进行附加调试后，**调试类型**不可改变，只可在**运行/调试配置**界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/oKWqjtGbQcCT-JaTwaI-3A/zh-cn_image_0000002798751010.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=46BB7C43763DD3BAFE9321BCD95BD9421087AFD298E761A5D4193DEAEE88E3BC)
5. 点击**确定**开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/aGSlSEBlQDq6xakJKdBTJg/zh-cn_image_0000002798751008.png?HW-CC-KV=V1&HW-CC-Date=20261215T145903Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D1E859DB535A7BD6941AFA58BB6420F84F4482E1F820A588CF9E55D137F230E)
