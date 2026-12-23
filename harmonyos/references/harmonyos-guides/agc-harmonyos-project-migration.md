---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-project-migration
title: 历史工程转换为端云一体化开发工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 历史工程转换为端云一体化开发工程
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:36+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:09e083f5414894a470644b4481f005da26bca581fd0742e28aa72ae8755bb434
---

如您此前已经创建了非端云一体化开发工程，希望直接转换为端云一体化开发工程，可执行如下操作：

1. [创建一个端云一体化开发工程](agc-harmonyos-clouddev-devproject.md)，其中工程的类型（HarmonyOS应用或元服务）必须与您历史工程类型一致，同时Bundle name必须指定为您历史工程的Bundle name。在创建端云一体化开发工程过程中，该Bundle name会关联到HarmonyOS 开发者中心应用、项目等云端资源。
2. 打开创建的端云一体化开发工程，右击端开发工程“Application”，选择“Open In > Explorer”，打开工程文件所在的目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/hXPxql8ZTFG3WVCEohi7NA/zh-cn_image_0000002214858725.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=DC2B59153822A7935CB643716AD7FE598EEF6DB914D59298C6FA2ED6B4C9A51B)
3. 删除端云一体化开发工程的端侧工程目录“Application”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/ynVVfso2SPiMAxhw3RJ_MA/zh-cn_image_0000002277950390.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=98B057B34B53CFF48D042358EAE7055966E5D19A4CD2CA0B56AC8FAA12055718)
4. 将历史工程目录（如“MyApplication30”）拷贝至[步骤3](agc-harmonyos-project-migration.md#li104559101267)的端云一体化开发工程目录下，并改名为“Application”。
5. 重新打开端云一体化开发工程，可发现历史工程的端侧代码已迁移至端云一体化开发工程。
