---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-package-permission-management
title: 包权限管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 包权限管理
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:07+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:ee7bb80566aa6d3d08857d68e35151d7b159b778d972427df885acfa4de19e6d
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/lKl-ACtRTKeJ_9a95xqLFw/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9012CF8C53F7710362CCF3B3F8DCDB35C596A5E698E19208DAFCEA061531105 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/58/v3/vZKfxKH5QJm-bU0VG4eRDQ/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AAC0F081A311EA0A2950967882149E0BE088DBB2CBF40399267902ED24580AE "单击放大")
* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/b2EliPkNSZu1gPymxKNQfA/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=199079B22A60D0DEBF962822863EE98003785DBFA6F0FC1120E0293D17C02644 "单击放大")
* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。

  当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/1JW0QutNSuSePgPNd6ncgw/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=104E510F23AF173479FCAA64D96AACE0267565B36C769EBB8AD25B0E208F026D "单击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/DOXvbCgAQymYn7-mXAEvvg/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=87C15B45F05ECB53225F040655B375E6687396371386727291D1DF5F6DF9511A "单击放大")
* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/9-Zmz87NQnW8pR5Qo0A_Rw/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F1E1BA0E71C14270A2DBECDA6748CD7627BF3AE97AF98A5579BCDB2793E7F4E "单击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/vElsAWR1RgO_5kbqUH6Z4w/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=647BDB8FB4B5B8C965BE454DD01B06E1850D29C5777469328DB8E844451DEE52 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/uTnTq2SiT9i8W8dB8j4ltw/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6CC808E46759C940D27125AF4167F9898BFCC38BF972F8AC1F84E648D7C2D80 "单击放大")
* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/8f0rtCgyQtWBe4veqwpRdw/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F80C626590E91387A4A692DEBC9747FE7A03754564F4725A159F8B716F8E72D "单击放大")
* 区域4：查看包的维护者用户列表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/XbFKeVVITAKHL-x2N0tpvg/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261209T043907Z&HW-CC-Expire=31536000000&HW-CC-Sign=E112C0E50B2D7C4B746F22EFA535BD0FE3B8638CC91C6C7086ABFF6497392522 "单击放大")
