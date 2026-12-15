---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-project-migration
title: 历史工程转换为端云一体化开发工程
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 创建端云一体化开发工程 > 历史工程转换为端云一体化开发工程
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:37+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:c4b3d0eb9936d7dd0b86b09abe7b3c390663cfd2a560840fe287287f53bab574
---

如您此前已经创建了非端云一体化开发工程，希望直接转换为端云一体化开发工程，可执行如下操作：

1. [创建一个端云一体化开发工程](agc-harmonyos-clouddev-devproject.md)，其中工程的类型（HarmonyOS应用或元服务）必须与您历史工程类型一致，同时Bundle name必须指定为您历史工程的Bundle name。在创建端云一体化开发工程过程中，该Bundle name会关联到HarmonyOS 开发者中心应用、项目等云端资源。
2. 打开创建的端云一体化开发工程，右击端开发工程“Application”，选择“Open In > Explorer”，打开工程文件所在的目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/RPoyTc1yS0-orWMzrcIvpA/zh-cn_image_0000002214858725.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC80F294C6D4220CC131B8EFFB2E18B5195FDD3EC6D4D5E92BBFB2F9BFBAF8DE)
3. 删除端云一体化开发工程的端侧工程目录“Application”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/sGKPECqTRxWZcJQB7wYuxg/zh-cn_image_0000002277950390.png?HW-CC-KV=V1&HW-CC-Date=20261215T145837Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA8AFB832278784120D5D798AE706C2B42FDD4A2E64E9449EFC4920B9561B274)
4. 将历史工程目录（如“MyApplication30”）拷贝至[步骤3](agc-harmonyos-project-migration.md#li104559101267)的端云一体化开发工程目录下，并改名为“Application”。
5. 重新打开端云一体化开发工程，可发现历史工程的端侧代码已迁移至端云一体化开发工程。
