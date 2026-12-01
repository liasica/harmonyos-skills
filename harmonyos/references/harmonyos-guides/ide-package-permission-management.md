---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-package-permission-management
title: 包权限管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 包权限管理
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:05+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:29e9e27f1b25fef0ecedf8302995043e12721db81ec1de4c456ad5c10a33dbc9
---

ohpm-repo从5.3.0版本开始支持配置包级别的权限管理。系统支持对单个三方包配置精细的权限控制，包含包的所有者、包的维护者和包的查看者。

系统管理员在仓库管理页的[包的可见性配置](ide-ohpm-depot-management.md#li183931814142614)，能够把包设置为授权可读，并通过[白名单配置](ide-ohpm-depot-management.md#li174331117117)，添加包的查看者。当用户在执行下载、上传、下架和编辑Tag标签时，需要同时具有[管理仓库](ide-ohpm-depot-management.md#section8501304122)和包的对应权限，缺一不可。

| 包权限角色 | 操作权限 | 适用场景 |
| --- | --- | --- |
| 所有者 | * 下载包 * 上传新包 * 下架现有包 * 编辑包标签（Tag） | 包的管理员，需要所有控制权限 |
| 维护者 | * 下载包 * 上传新包 * 编辑包标签（Tag） | 核心开发者，允许更新但不允许删除包（下架包） |
| 查看者 | * 下载包 | 仅需访问权限的成员或外部协作者 |

在包权限管理页，支持对所拥有的包执行如下操作：管理所有者、管理维护者、转移所有者；对所维护的包执行如下操作：查看所有者、查看维护者。

## 所拥有的包

在所拥有的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 管理所有者。
4. 管理维护者。
5. 转移所有者。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/x_oaDneGT-C7H_C257Gu4g/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C92D88AB04C09D5B943A22C148CA6CB4448E41D535CDBD254CAF52716675CA7 "点击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/22S8pQdVSySS7afqK2YCnQ/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=25F7B7D3E54F0316FD214FDEFBB04E692841E3BF76E402E5D69C2810AD32080E "点击放大")
* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/p3mlkBGzRaKpfiIuLK8zLA/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=573ABF7761B196F0F926E569DB524B544E55FD93122622091F274850B7D66C09 "点击放大")
* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。

  当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/ibbmmyHmTWqpX7Fke18d2Q/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=2634E62082867B0607B6A33FEBAFDD4EA9D055E4418AA60AE36C10CB64252A26 "点击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/IK8_zfBWSWm2hqclmp28Hw/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9DFC3166F2DABD27B9F564D2ADC83C786372F49BAE84273E989A32BC7F17983 "点击放大")
* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/aXKJKW7rSAeUT10b6SeMgg/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=B992A8C42DAA4746F2316142A26C32DBA363935F7265AAD02016C18ECC23348D "点击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Jw09i7HySw2PC_SRz-jIjA/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=18299ADEE94B7004BE42CC60F0C4FC2319939EFBA28B522E6C1BD78CC61FFFF3 "点击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/8efEr7ikTOuQCk_kz1X69g/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=30F7AF2F2ABEC6F0734422C8D6DBC60BD7335934824289EA9F5B89C0D563E44E "点击放大")
* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/96UkNSGoROip4lVH5yplLg/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=651B2A0DC3B616BCBD9CF79472852F5C62D9CE9EC238F96FEED1B7062AE95226 "点击放大")
* 区域4：查看包的维护者用户列表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/vE6FVfT5TVmEjsyGYjdz-w/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261201T092105Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDADBB4E5AE51973DDA8C2372316CE8AC305BBB04C90C3DC16480DE34468B940 "点击放大")
