---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-multi-process
title: 多进程调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 多进程调试
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:46+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:486fcb28b5b5b5548ebf0c48eb8d57b039899869d0c3ae241b797400cac489cb
---

部分设备上，UIAbility支持以独立进程的方式运行并调试，详细请参考[动态指定进程](isolation-process-development-guideline.md#动态指定进程)，可按照以下步骤对UIAbility进行调试。

## 编译构建配置

1. 新建一个Ability，该Ability继承AbilityStage，作为独立进程的入口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/Eh5lkADiSdmrcn9C8BYJjQ/zh-cn_image_0000002821742625.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=245F12A5B06BDD8C734B091316752551284FE9A4FB35B6CB00CB8E47263CE208)
2. 右键ets目录，新建其它需要作为独立进程启动的UIAbility。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/MWV7c9uoSNibbegA_kLOsA/zh-cn_image_0000002792862712.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4E4B061A7D815837B7FEF9269B2F78A87E35B251A4FFEFF07ED7B9FFD059298 "单击放大")
3. 修改module.json5配置文件，增加独立进程入口及isolationProcess配置项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/5d0KNNY4Toye_fCIB0IW3g/zh-cn_image_0000002793022676.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=D22DAAFF446445ED0E2809F06D8E1D6B11A18709B80B1398D335456BA59A607B)

## 调试

1. 编写跳转UIAbility的代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/5vrftqhmRjGJp-oJqsQfzg/zh-cn_image_0000002821742619.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=39C6E1B4A77D1217E411990B9BDDD23E9BD99A6E9C566D0D55CA78851A75C488)
2. 在跳转的UIAbility中或独立进程入口处设置断点，启动调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/pAYMuVznTkOVji-NL-wmIw/zh-cn_image_0000002793022682.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C2BDEC1E0F936A5C21EF7EE6A5B0F74F3D545C8DDC9B3DD4459F13D0699D35A)

   跳转到以独立进程启动的UIAbility时将会新启动一个调试会话窗口。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/edptcXP7SoGY3As06EQ3Dg/zh-cn_image_0000002821822615.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=B60F80B7F7E86622021B75B05F53A11DFF111AD69424E13F39411D0FE028D74F)
