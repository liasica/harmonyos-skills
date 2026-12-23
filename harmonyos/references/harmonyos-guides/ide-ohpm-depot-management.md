---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-depot-management
title: 仓库管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 仓库管理
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:35+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:12ea5f91fd1c46b247d94c2c76942bf645a1a92eec73583c96b00dc8144a7a6e
---

仓库管理主要负责管理仓库信息，包括仓库中所有包权限管理，包的上传与下架和uplinks管理。

## 管理仓库

ohpm-repo从5.3.0开始支持多仓配置，并且支持对每个仓库进行权限编辑。

仓库权限分为读权限和写权限。当用户在执行下载包、上传包、下架现有包和编辑包标签时，需要同时具有仓库的对应权限和[包的对应权限](ide-package-permission-management.md)，缺一不可。

| 仓库权限类型 | 前提条件 | 可执行操作 | 典型场景 |
| --- | --- | --- | --- |
| 可读 | 1. 公开可读  2. 授权可读，用户位于授权可读白名单中 | * 下载包 | 开发者获取依赖包 |
| 可写 | 1. 公开可写  2. 授权可写，用户位于授权可写白名单中 | * 下载包 * 上传包 * 下架现有包 * 编辑包标签（Tag） | 维护者更新仓库内容 |

管理仓库页面展示当前所拥有的仓库信息，包含如下四个功能：

1. 管理仓库三方包。
2. 编辑仓库。
3. 删除仓库。
4. 新增仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/krfXbrfnRkyHGjKzG9ejdw/zh-cn_image_0000002810590076.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A72AF3F27BD33F6B13AD62866D6FA05FC7170B1F2346832FFB9C682D49C78BA "单击放大")

### 管理三方包

管理三方包页面包含权限管理和上下架两部分。

### 权限管理

ohpm-repo从5.3.0版本开始支持配置包级别的访问权限。系统管理员能够对仓库中所有的包进行权限管理，支持配置包的可见性、白名单和管理所有者。支持通过包名模糊检索到需要管理权限的包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/CBYBMSKkQuWr94KoyMXSKg/zh-cn_image_0000002810430090.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=3511C264CACF17EFA83E91EF8C63B9835181C1BE046DDAA56C6D6B1FAAD0F7C7 "单击放大")

* 区域1：可见性配置，能够配置一个包的可见性，默认为公开可读。当配置为授权可读时，支持在区域2中添加可读白名单。当包设置为公开可读时，所有用户对包具有下载和查看权限；当包设置为授权可读时，仅添加在可读白名单中的用户具有包的下载权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/pmYWBmHaQtqy8xHiBygIww/zh-cn_image_0000002838589981.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=28BF983095D933488D1F7D221CAA2F6CC25A16F5F575FF46D02D77D14E1F78A9 "单击放大")

* 区域2：白名单配置，在白名单中的用户将具有包的下载和查看权限，包的所有者和维护者会自动添加到包的白名单中。点击“新增用户”或“删除”按钮，可以在白名单配置中添加或者删除查看者用户，所有者和维护者用户禁止被删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/75/v3/wgPJCnNbRQW_gw4tDn7VKw/zh-cn_image_0000002838589975.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A474AA7F364A8875A425240AC46D8C2B50BACEBBF5DA02DF78A16E48814F895 "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载，上传，下架和编辑包tag权限。支持对包所有者进行新增和删除，当包仅剩唯一一个所有者用户时，禁止被删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/4HpXqYRiR-2sN-6x7LWF-g/zh-cn_image_0000002838710021.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C5B5B92F6C117DBBE632801BC52E65BA6243E1AD7FE573D8EFC9B1A0B2C8464 "单击放大")

### 上下架

点击“管理ohpm仓库三方包”按钮，进入仓库管理详情面板，展示所有已上传至ohpm-repo的三方包信息。上下架包含上传三方包、批量上传三方包、单个包下架、批量包下架和搜索三方包功能。

ohpm-repo从6.0.1版本开始，支持批量上传三方包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/AVoA4fj_RJ2xPVPrjly-YQ/zh-cn_image_0000002838710023.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=7955EFD31DB22D0764E72C3AA44841743092E4EF87535FE818EADEFD453E6020 "单击放大")

* 区域1：上传三方包，点击“上传三方包”按钮，选择本地的三方包文件，将其上传至仓库中，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/UZAqyryzTmWYJ8XqOl4sUg/zh-cn_image_0000002838589987.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=6FB4A1CEE807A41B870196733E1B5FEC1126DF1CEBF5B97C6B27C02087869914 "单击放大")
* 区域2：批量上传三方包，点击“批量上传三方包”按钮，选择本地的.zip文件，将其上传至仓库中，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/5oy8EygoQ6q8ysjWLeq3iQ/zh-cn_image_0000002838710007.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BF42EF7DBE615E1D27008CCF0E1FCCDC6B1390B62098A49E24B207B93986E83 "单击放大")
* 区域3：下架，点击指定包右边的“下架”按钮，进行单个包下架操作，输入下架原因即可完成包的下架，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/i80xtppIT66uYwiwlZgUZA/zh-cn_image_0000002810430078.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=99950A057B489640704937815EB0ED8BA662FC0A866EDA21FA45566222792E34 "单击放大")
* 区域4：批量下架，勾选包左边的待选框，点击“批量下架”按钮，能够批量下架已勾选的包，可以通过改变页面底部每页包含的数据值，批量下架更多的包。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/qbQqVEgOS2qbrf39UfwUrw/zh-cn_image_0000002838590007.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=21EB794E5430AD8776512A40F7FF0793E79B56334ED865858E70B28656F01439 "单击放大")
* 区域5：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选。支持通过Name、Version、Publisher、Author和PublishTime字段筛选包数据。例如筛选出Name带有数字3，版本号大于等于2.0.0，发布人为accessToken1的包，数据筛选效果如下图所示：

  - Name：支持对包名进行模糊搜索。

  - Version：支持输入最小版本号和最大版本号，进行版本号区间搜索。

  - Publisher：支持对包发布者名称进行模糊搜索。

  - Author：支持对包作者名称进行模糊搜索。

  - PublishTime：支持对包发布时间进行区间搜索。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/-OT-5gpNQbGZP4-LuTUd3w/zh-cn_image_0000002810590098.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=802A133D5CD9921A5CB356A7376656AA7C6D510E73A9775244EE1A341E5FB4D9 "单击放大")

### 编辑仓库

**ohpm-repo 6.0.0及以上版本**

从ohpm-repo 6.0.0版本开始，发布策略设置发生变化，支持分别设置标准版本发布策略和先行版本发布策略。标准版本（如1.0.0）和先行版本（如1.0.0-snapshot快照）的定义具体请参考[版本号格式](ide-ohpm-version-rules.md#section1340910343311)。

点击指定仓库的“编辑”图标按钮，进入仓库信息编辑界面，可以修改仓库的Name 、Uplink、可读策略、授权可读白名单、可写策略，授权可写白名单、标准版本发布策略、先行版本发布策略和描述信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0a/v3/6QB6cTqSTyeieUIFb8tv-g/zh-cn_image_0000002810430096.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5792CCB9D944DDD44F4250BB314A4B5815E8DD176BB876A5CC7D909369BF186 "单击放大")

* Name：仓库的名称。当仓库发过包或者已添加授权可读白名单或可写白名单时，禁止修改仓库名。
* Uplink：配置代理仓库地址。其中Uplink为下拉框选择，选项为仓库管理页面的[uplinks](ide-ohpm-depot-management.md#zh-cn_topic_0000001792256181_uplinks)面板配置的Uplink仓库。
* 可读策略： 分为公开可读和授权可读。当一个仓库被设置为授权可读时，将出现授权可读名单配置项，系统管理员默认具有仓库读和写权限。当仓库设置为公开可读时，所有用户对仓库具有读权限，能够访问仓库中包的信息和下载包；当设置为授权可读时，仅授权可读白名单中用户拥有仓库的读权限。当仓库可读策略设置为授权可读时，可写策略默认选择授权可写，不可修改。
* 授权可读名单：当可读策略选择授权可读时，将出现授权可读名单配置项，能够逐个添加仓库可读用户。授权可读白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 可写策略：分为公开可写和授权可写。当一个仓库被设置为授权可写时，将出现授权可写名单配置项，仅在可写名单中的用户具有仓库的写权限，具有写权限默认具有读权限，系统管理员默认具有仓库读写权限。当仓库设置为公开可写时，所有用户对仓库具有写权限，能够对仓库中的包进行下载，上传，下架和编辑tag操作；当设置为授权可写时，仅授权可写白名单中用户拥有仓库的写权限。
* 授权可写名单：当可写策略选择授权可写时，将出现授权可写名单配置项，能够逐个添加仓库可写用户。授权可写白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 标准版本发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式，只针对标准版本生效。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示“该三方库已存在此版本”，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。
* 先行版本发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式，只针对先行版本生效。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示“该三方库已存在此版本”，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。

**ohpm-repo 6.0.0以下版本**

点击指定仓库的“编辑”图标按钮，进入仓库信息编辑界面，可以修改仓库的Name 、Uplink、可读策略、授权可读白名单、可写策略，授权可写白名单、发布策略和描述信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/yVafjRv0RF2WF7rno3_Rfw/zh-cn_image_0000002810430070.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9F1D6B1F0F587BC2B14F37A5E2DFD854B54FE9F0AD48A49EE0C0688EC210E6C "单击放大")

* Name：仓库的名称。当仓库发过包或者已添加授权可读白名单或可写白名单时，禁止修改仓库名。
* Uplink：配置代理仓库地址。其中Uplink为下拉框选择，选项为仓库管理页面的[uplinks](ide-ohpm-depot-management.md#zh-cn_topic_0000001792256181_uplinks)面板配置的Uplink仓库。
* 可读策略： 分为公开可读和授权可读。当一个仓库被设置为授权可读时，将出现授权可读名单配置项，系统管理员默认具有仓库读和写权限。当仓库设置为公开可读时，所有用户对仓库具有读权限，能够访问仓库中包的信息和下载包；当设置为授权可读时，仅授权可读白名单中用户拥有仓库的读权限。当仓库可读策略设置为授权可读时，可写策略默认选择授权可写，不可修改。
* 授权可读名单：当可读策略选择授权可读时，将出现授权可读名单配置项，能够逐个添加仓库可读用户。授权可读白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 可写策略：分为公开可写和授权可写。当一个仓库被设置为授权可写时，将出现授权可写名单配置项，仅在可写名单中的用户具有仓库的写权限，具有写权限默认具有读权限，系统管理员默认具有仓库读写权限。当仓库设置为公开可写时，所有用户对仓库具有写权限，能够对仓库中的包进行下载，上传，下架和编辑tag操作；当设置为授权可写时，仅授权可写白名单中用户拥有仓库的写权限。
* 授权可写名单：当可写策略选择授权可写时，将出现授权可写名单配置项，能够逐个添加仓库可写用户。授权可写白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示“该三方库已存在此版本”，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。

### 删除仓库

点击“删除”图标按钮将删除当前选中的仓库。当仓库下存在上架包时禁止删除仓库，当仅剩最后一个仓库时禁止删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e9/v3/LA6dJIU-QSaYJCUowUbMXQ/zh-cn_image_0000002810590070.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=99C3E968BC82392EC5DA088CF173558597BAA4FECEE74C04AB4483D313534E48 "单击放大")

### 新增仓库

**ohpm-repo 6.0.0及以上版本**

点击“+”图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，标准版本（如1.0.0）发布策略默认为禁止同版本覆盖，先行版本（如1.0.0-snapshot快照）发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/v239tAEXS2SoEwgbyi-05A/zh-cn_image_0000002838590011.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DADD7B7B40CDDABA3B245EDA171922527C71D41E774C209D7511AA44CF9C5AE "单击放大")

**ohpm-repo 6.0.0以下版本**

点击“+”图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/aV8SzLF_SbmNfNy6kIDr6g/zh-cn_image_0000002810430082.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DD4201E611E4EED3908BE1A0F349157891C112E8E0ECC830A1B85896F1993C7 "单击放大")

## uplinks

uplinks功能可以让当前仓库获取配置的uplink仓库的所有包，若从某个已配置uplink的仓库下载当前仓库中不存在的三方包时，则会通过uplink仓库下载该包，如果访问uplink仓库需要代理，请配置好所需代理信息，uplink页面如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/JzwNMb1LQ12B1EYS5bBQCQ/zh-cn_image_0000002838710001.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C2A761A8D082E0D3E9FA5BFF7DB0D5185ADC7195C4B91FA8B1C0121604F022D "单击放大")

1. 点击新增按钮，可以创建新的uplink仓库。一旦完成新增uplink仓库的设置，必须前往仓库管理 > 管理仓库 > 编辑页面进行应用，这样该功能才会生效，且ohpm-repo只允许同时配置一个uplink仓库。uplink仓库地址不建议配置为其他ohpm-repo的地址，避免出现仓库A配置uplink为仓库B，仓库B配置uplink为仓库A，导致循环查找问题。

   ohpm-repo从6.0.1版本开始，新增uplink证书校验开关（默认开启）。开启状态下，系统将验证HTTPS协议uplink地址的服务器证书，请提前在config.yaml的uplink\_ca\_files中配置可信CA证书，详见[配置文件](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_uplink)，关闭开关则跳过证书校验。

   页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/Fa8RsWmkSjaTEUiL86r16A/zh-cn_image_0000002810590064.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=FDB24F93A62FF00BC15677A0284166C322D3E5F3EE51EFE48B6D3786EC1F168F "单击放大")
2. 点击编辑，可以修改已配置的uplink仓库信息，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4d/v3/NEUXP5ZOTqupDLo92RbG7A/zh-cn_image_0000002838710003.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB7DAA99022DD32EBC52C51B58C159BD0607D9A1A0CBF090886C0C60E8E84DD2 "单击放大")
3. 点击删除，可以删除配置的uplink仓库，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/UwgEZj3gTSyL8Td20FabEg/zh-cn_image_0000002810590090.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=55DD1A9368CACFDC828211B0BF1A909F32DE20E7E46C03044E32D94DBE38110A "单击放大")
4. 由于搭建的ohpm-repo私仓可能需要通过代理来访问已配置的uplink仓库，因此ohpm-repo提供了代理功能。点击配置代理，可以添加代理信息，页面效果如下图所示：

   **说明** 

   HttpProxy、HttpsProxy和uplinks仓库地址有关，与搭建的代理服务器协议无关。若uplinks仓库地址是http协议，则选择HttpProxy配置代理；若uplinks仓库地址是https协议，则选择HttpsProxy配置代理。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/8CXeKjeHTz-sL5F5yWalyw/zh-cn_image_0000002810590088.png?HW-CC-KV=V1&HW-CC-Date=20261223T001535Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E0EA1FF5CF03C964CC3EF80C91F93178C4C466BF93EA09BC1AF4EC4500BC8E8 "单击放大")
