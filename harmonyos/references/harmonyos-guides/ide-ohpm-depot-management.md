---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-depot-management
title: 仓库管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 仓库管理
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:24+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:1d793c2478b86195c25b6d34eca7ba6d777c696a557cf35515f099ffdff74951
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/oaIxOeEKTiKLK7dAuFVumQ/zh-cn_image_0000002821743605.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F4C983A5A0C753862FA3E390176EA7AD80C01993772960227533DCD575D6DB4 "单击放大")

### 管理三方包

管理三方包页面包含权限管理和上下架两部分。

### 权限管理

ohpm-repo从5.3.0版本开始支持配置包级别的访问权限。系统管理员能够对仓库中所有的包进行权限管理，支持配置包的可见性、白名单和管理所有者。支持通过包名模糊检索到需要管理权限的包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/8hvbv34PRr2Zi9e9CiCCmg/zh-cn_image_0000002821823621.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B97D44DB909C8F1A463FAA7469D755875B6448A082540D33DD0434E9773EBA0 "单击放大")

* 区域1：可见性配置，能够配置一个包的可见性，默认为公开可读。当配置为授权可读时，支持在区域2中添加可读白名单。当包设置为公开可读时，所有用户对包具有下载和查看权限；当包设置为授权可读时，仅添加在可读白名单中的用户具有包的下载权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/TNPjXMjoTCCBIY-jHH_exw/zh-cn_image_0000002821823593.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=407C46E48D5DF9EDFF5A6D4AA137A9BD2C1E63A33A1A4741CF42DC79301C6120 "单击放大")

* 区域2：白名单配置，在白名单中的用户将具有包的下载和查看权限，包的所有者和维护者会自动添加到包的白名单中。点击“新增用户”或“删除”按钮，可以在白名单配置中添加或者删除查看者用户，所有者和维护者用户禁止被删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/erWXOfuVQFa_nR6MS93RIQ/zh-cn_image_0000002793023644.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=54811B754DB33321EE93CEEB03C6E0A9D9EFEAB008FA87C4CDA59EB7AF2AD179 "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载，上传，下架和编辑包tag权限。支持对包所有者进行新增和删除，当包仅剩唯一一个所有者用户时，禁止被删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/u0p9-Mf6RJKPhceFBui5gw/zh-cn_image_0000002821823603.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B2D2C0E62C1F5C5FE402758CD38F19C9F9E7C19FE0540868BFAC88281AA1C56 "单击放大")

### 上下架

点击“管理ohpm仓库三方包”按钮，进入仓库管理详情面板，展示所有已上传至ohpm-repo的三方包信息。上下架包含上传三方包、批量上传三方包、单个包下架、批量包下架和搜索三方包功能。

ohpm-repo从6.0.1版本开始，支持批量上传三方包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/Eu3Y4bujS6-kakPKabQAiQ/zh-cn_image_0000002792863690.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=87DFB23237D4C835B303A38BB0D0A28D361CE3BC49FC7C7092C410C9C9579284 "单击放大")

* 区域1：上传三方包，点击“上传三方包”按钮，选择本地的三方包文件，将其上传至仓库中，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/lAUJqhAsRUaKT5t4bFo53w/zh-cn_image_0000002792863704.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C89B87F3A79A2CC808C717EB6CB31A83FB627B782DE232289B8632B075619BE "单击放大")
* 区域2：批量上传三方包，点击“批量上传三方包”按钮，选择本地的.zip文件，将其上传至仓库中，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/vWdyj-I9R0Kh9dDoqVZAZg/zh-cn_image_0000002793023656.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=090CAAEF61A2F6D3C3F261D5E0AA73D49439F3CCE0C45A46BF07B2A87332E376 "单击放大")
* 区域3：下架，点击指定包右边的“下架”按钮，进行单个包下架操作，输入下架原因即可完成包的下架，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/TtpT2goBTyGp4Lh_IpyxvA/zh-cn_image_0000002821743627.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C05BA0045E81DFE4A8B74EB4F398386F40D6961B6D6708BA99E73FCE53A6F7E8 "单击放大")
* 区域4：批量下架，勾选包左边的待选框，点击“批量下架”按钮，能够批量下架已勾选的包，可以通过改变页面底部每页包含的数据值，批量下架更多的包。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/sidJkREhQ--XEZKeF0JEnA/zh-cn_image_0000002793023690.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=88B5FF2014748E4478FA4C1CF2F3D3AF8E057D06C941C844A6B602D75B3D34DF "单击放大")
* 区域5：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选。支持通过Name、Version、Publisher、Author和PublishTime字段筛选包数据。例如筛选出Name带有数字3，版本号大于等于2.0.0，发布人为accessToken1的包，数据筛选效果如下图所示：

  - Name：支持对包名进行模糊搜索。

  - Version：支持输入最小版本号和最大版本号，进行版本号区间搜索。

  - Publisher：支持对包发布者名称进行模糊搜索。

  - Author：支持对包作者名称进行模糊搜索。

  - PublishTime：支持对包发布时间进行区间搜索。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/7m3nO-UKQr-cUprTW4a92A/zh-cn_image_0000002793023648.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=F72C36F17565FAB2FADEBB246748EDF71B11E7C00B2D3FFF40211E8EF4B118A8 "单击放大")

### 编辑仓库

**ohpm-repo 6.0.0及以上版本**

从ohpm-repo 6.0.0版本开始，发布策略设置发生变化，支持分别设置标准版本发布策略和先行版本发布策略。标准版本（如1.0.0）和先行版本（如1.0.0-snapshot快照）的定义具体请参考[版本号格式](ide-ohpm-version-rules.md#section1340910343311)。

点击指定仓库的“编辑”图标按钮，进入仓库信息编辑界面，可以修改仓库的Name 、Uplink、可读策略、授权可读白名单、可写策略，授权可写白名单、标准版本发布策略、先行版本发布策略和描述信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/1PwaDO86QuybsatxuR7M6A/zh-cn_image_0000002821823617.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=70ECFDB4A2CA5C6C051ABE04E1433E128270A18959653003007BF61138594783 "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/w-Qbfp5SQHqNJLD0NlFpIg/zh-cn_image_0000002793023682.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B250ADE6D7037D1D2C21FD30C48C18408C6499950E82FEEA3C78ED7BEB1032D "单击放大")

* Name：仓库的名称。当仓库发过包或者已添加授权可读白名单或可写白名单时，禁止修改仓库名。
* Uplink：配置代理仓库地址。其中Uplink为下拉框选择，选项为仓库管理页面的[uplinks](ide-ohpm-depot-management.md#zh-cn_topic_0000001792256181_uplinks)面板配置的Uplink仓库。
* 可读策略： 分为公开可读和授权可读。当一个仓库被设置为授权可读时，将出现授权可读名单配置项，系统管理员默认具有仓库读和写权限。当仓库设置为公开可读时，所有用户对仓库具有读权限，能够访问仓库中包的信息和下载包；当设置为授权可读时，仅授权可读白名单中用户拥有仓库的读权限。当仓库可读策略设置为授权可读时，可写策略默认选择授权可写，不可修改。
* 授权可读名单：当可读策略选择授权可读时，将出现授权可读名单配置项，能够逐个添加仓库可读用户。授权可读白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 可写策略：分为公开可写和授权可写。当一个仓库被设置为授权可写时，将出现授权可写名单配置项，仅在可写名单中的用户具有仓库的写权限，具有写权限默认具有读权限，系统管理员默认具有仓库读写权限。当仓库设置为公开可写时，所有用户对仓库具有写权限，能够对仓库中的包进行下载，上传，下架和编辑tag操作；当设置为授权可写时，仅授权可写白名单中用户拥有仓库的写权限。
* 授权可写名单：当可写策略选择授权可写时，将出现授权可写名单配置项，能够逐个添加仓库可写用户。授权可写白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示“该三方库已存在此版本”，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。

### 删除仓库

点击“删除”图标按钮将删除当前选中的仓库。当仓库下存在上架包时禁止删除仓库，当仅剩最后一个仓库时禁止删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/mAfRUvPfTlC-a1aIqydGYA/zh-cn_image_0000002821743591.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=1C438A95A997CFB3A7FA41B213EAF6E05C6133185C759D11F01C06545D4E92DA "单击放大")

### 新增仓库

**ohpm-repo 6.0.0及以上版本**

点击“+”图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，标准版本（如1.0.0）发布策略默认为禁止同版本覆盖，先行版本（如1.0.0-snapshot快照）发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/xRxbN_qpTOCj6NoJtiWvhA/zh-cn_image_0000002792863708.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=03EFAF2C7BAE81C2E3416C67380EA03DF474D9767174BA8F323A4094CE4ABE14 "单击放大")

**ohpm-repo 6.0.0以下版本**

点击“+”图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/MPNTXhC-Q5KNXEblmDd-RA/zh-cn_image_0000002821823585.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=F72546D0D2FE0BAB84879CD5B287B2A922CB612B193CA1AF409E31B6E7B95390 "单击放大")

## uplinks

uplinks功能可以让当前仓库获取配置的uplink仓库的所有包，若从某个已配置uplink的仓库下载当前仓库中不存在的三方包时，则会通过uplink仓库下载该包，如果访问uplink仓库需要代理，请配置好所需代理信息，uplink页面如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/X6gXGR5eTBW8qp2h0gVShw/zh-cn_image_0000002792863724.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=C15FE3F81BD219D5396256B0FF2FBB461815552762EE3D9F32FB51756EFAEE65 "单击放大")

1. 点击新增按钮，可以创建新的uplink仓库。一旦完成新增uplink仓库的设置，必须前往仓库管理 > 管理仓库 > 编辑页面进行应用，这样该功能才会生效，且ohpm-repo只允许同时配置一个uplink仓库。uplink仓库地址不建议配置为其他ohpm-repo的地址，避免出现仓库A配置uplink为仓库B，仓库B配置uplink为仓库A，导致循环查找问题。

   ohpm-repo从6.0.1版本开始，新增uplink证书校验开关（默认开启）。开启状态下，系统将验证HTTPS协议uplink地址的服务器证书，请提前在config.yaml的uplink\_ca\_files中配置可信CA证书，详见[配置文件](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_uplink)，关闭开关则跳过证书校验。

   页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/ihlBA5eoSUaFbUf4X-mbpA/zh-cn_image_0000002821743611.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C2D9211E5E2C5390FD25472A2BB728316D4624AE5B2F3676E7E195C91092F18 "单击放大")
2. 点击编辑，可以修改已配置的uplink仓库信息，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/gjDhkBldSRK2dvX7JMx1cQ/zh-cn_image_0000002821823607.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=0ECD428FECCE016383D0603CCF3AD83AE792EFCFA1B18C3D9FBC457CB02868BE "单击放大")
3. 点击删除，可以删除配置的uplink仓库，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/FCT_FO9ATF-T5CF3fZdwdw/zh-cn_image_0000002792863678.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=28804CF1D7F90778E3BD350AF5EFB05C7E24B16A1090D61A75D12AECB51EC689 "单击放大")
4. 由于搭建的ohpm-repo私仓可能需要通过代理来访问已配置的uplink仓库，因此ohpm-repo提供了代理功能。点击配置代理，可以添加代理信息，页面效果如下图所示：

   **说明** 

   HttpProxy、HttpsProxy和uplinks仓库地址有关，与搭建的代理服务器协议无关。若uplinks仓库地址是http协议，则选择HttpProxy配置代理；若uplinks仓库地址是https协议，则选择HttpsProxy配置代理。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/kqSP-JVgTCOtNh1OpBQlzw/zh-cn_image_0000002821823589.png?HW-CC-KV=V1&HW-CC-Date=20261217T232724Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EBF2E3E1050959CDDBB70656D568FFCA90E975A1A559BFCA658AFAA8AE94673 "单击放大")
