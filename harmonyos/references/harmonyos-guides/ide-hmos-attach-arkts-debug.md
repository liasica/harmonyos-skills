---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-attach-arkts-debug
title: attach启动调试
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > attach启动调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:04+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:d180c49ae4a7ae424a14f1ad6a7f2cb97d140faa57b54b2b1eab3caa1d6ba4a2
---

开发者也可以通过将调试程序附加到已运行的应用进行调试。

附加调试和调试的区别在于，附加调试可以先运行应用/元服务，然后再启动调试，或者直接启动设备上已安装的应用/元服务进行调试；而调试是直接运行应用/元服务后立即启动调试。

## 前提条件

当前设备上被附加调试的应用代码和本地代码一致，且已提前进行构建生成必要的sourceMap文件。

## 使用约束

附加调试不支持的场景：

* 本地无源码。
* 应用包名不匹配，将出现提示“**所选进程与当前项目的包名不匹配！**”，但不阻塞调试过程。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/2Zd2hiZLTCSa8PVVhB5zMQ/zh-cn_image_0000002798751006.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB907FA47C7CFB39C3A33B18C9523DD8D17996BBBBF3DDAD2B54E3BCD8A92298)

## 操作步骤

1. 在工具栏中，选择调试的设备，并单击附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/Ocdxecy2SX2eCLnDaKvfyA/zh-cn_image_0000002827190935.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE0895E6695457D6454F5A31D374C7DF9CA33927A2DC8469F874994CD9FB2215)
2. 选择要调试的应用进程，若应用包名与当前工程不一致，则需勾选**显示所有进程**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/4v2Z5fw4TWmXVOobns0fCQ/zh-cn_image_0000002827190937.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D6582DE0220478401BB17130495A206DD311A3D8D6B55CB19C6519112649586)
3. 选择需要使用的调试配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/dWyC2LzuQOqPU50Pq7044w/zh-cn_image_0000002798591088.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA15CE7FE6E25259E6397A6DB7CACC90B3B16994C8A38BF93843EFFDF29F9249)
4. 选择好调试配置进行附加调试后，**调试类型**不可改变，只可在**运行/调试配置**界面修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/MiW_Kh-fQEqpne-dJZxz4Q/zh-cn_image_0000002798751010.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FD99E3574F59231D26F86929AB8E97F316CA6D0B61C18625EE0505E87729945)
5. 点击**确定**开始附加调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/pGm19rwnSi-7hO9dqv9IHw/zh-cn_image_0000002798751008.png?HW-CC-KV=V1&HW-CC-Date=20261210T084803Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBE2B148CB4797D5A3FE6D79D781103AE83E0250C3F052425FB7EFF74BE1EACE)
