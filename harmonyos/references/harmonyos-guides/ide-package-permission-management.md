---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-package-permission-management
title: 包权限管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 包权限管理
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:26+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2131536d56ffa73d9090e84f8619f5befc9bbe4ebbfe01f63b6e94c5eebccb4e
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a3/v3/YARSTVj1Te6G8IuyNgpQGg/zh-cn_image_0000002821743561.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FD37FD688AEBB4E2743DD26450A2F6D4C108ECF2DD40B20ACB2A4F2A9D83504 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有group3，仓库名为ohpma的包，数据筛选效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/TGyS7xuZSKCSJaGHQcU53A/zh-cn_image_0000002821743567.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC8959FB2978874ED7E90584ACFC7125671CA8916C74542D0E5BE5EEA31B40E9 "单击放大")
* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/nyaCjw47RxyYdil4w5SDFA/zh-cn_image_0000002821743549.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D2A1D675BBCCA87280599841EDEF9A84E7DB1E8CAE846E4AB0A8D4049C52F6A "单击放大")
* 区域3：管理所有者，包的所有者具有包的下载、上传、下架和编辑包Tag权限，支持对包所有者进行新增和删除。

  当包仅剩唯一一个所有者用户时，禁止删除。当一个用户已经是包的维护者时，禁止被添加为包的所有者。禁止删除当前用户的所有者权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/zQHjUMs4RtmE8HeFYlrbmQ/zh-cn_image_0000002792863644.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=37C6896B3AD6805C0AA9DBEEDEB78DC4712F40E8A77DA24C88143B02B8CA998B "单击放大")
* 区域4：管理维护者，包的维护者具有包的下载，上传和编辑Tag权限，支持对包维护者进行新增和删除。当一个用户已经是包的所有者时，禁止被添加为包的维护者。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/HWIJhiBAT8Wu3qYaF1o_2A/zh-cn_image_0000002821823573.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=B793A11AA541A211C00B19BDBE4744A9327065D5B36AD2BE0B676FDAD0A2D887 "单击放大")
* 区域5：转移所有者，支持当前用户将包的所有者转移给其他非包所有者或维护者。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/a-TNQ8b2RpOKhQygTHhFfg/zh-cn_image_0000002792863668.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC5CCB23033032BD3205D9B8F366F3341A7450D9C2AB8A2B8A8864F1E01667E6 "单击放大")

## 所维护的包

在所维护的包界面，支持完成如下操作：

1. 筛选。
2. 查看包所有版本列表。
3. 查看包的所有者用户列表。
4. 查看包的维护者用户列表。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/Ks0W_qH_SIugb0w26TbGIQ/zh-cn_image_0000002793023632.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=2E6265B51DC4DC2FC90135E6B327D3BA4E5F8D41A2D15780CD602C0519C29356 "单击放大")

* 区域1：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选，支持针对包名和仓库名进行模糊搜索。例如筛选出包名含有a1，仓库名为ohpm的包，数据筛选效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/cbxTq0naTLeAkVHk7VQShQ/zh-cn_image_0000002792863652.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=1197C12DC8E9E39D3F3AFAE79F2B632C17497C7772224E7B51DB704FC0DDE678 "单击放大")
* 区域2：查看包所有版本列表，点击版本数量中的值，能够查看当前包具有多少个版本。
* 区域3：查看包的所有者用户列表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/LHK1kDpWSViJTmVWkLkWyw/zh-cn_image_0000002821743555.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=97FD7263D0BB669EED4A531590EC28801C3A88D4E94200CFE65D7CB6F74995F9 "单击放大")
* 区域4：查看包的维护者用户列表。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/LKwnYkPXSamH5ReXmtupzA/zh-cn_image_0000002793023618.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=49B0D752EFF93334E3304F7E47EA85A16ABBA9ACAEE7D10F36D616DADDDD5098 "单击放大")
