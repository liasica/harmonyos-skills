---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-depot-management
title: 仓库管理
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 页面功能介绍 > 仓库管理
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:26+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:c375749f0433f4b7e53a3960074eb853217c3f9e2e6339dbe27ca5789aeb39bb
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/Id5Y0b9XTYO5Q-EYvz8l2w/zh-cn_image_0000002821743605.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=E26B7DDA71EDF3BB6107596EFBE9FFD013B808E6AD7F571DFBD0BEFA97AE5EBC "单击放大")

### 管理三方包

管理三方包页面包含权限管理和上下架两部分。

### 权限管理

ohpm-repo从5.3.0版本开始支持配置包级别的访问权限。系统管理员能够对仓库中所有的包进行权限管理，支持配置包的可见性、白名单和管理所有者。支持通过包名模糊检索到需要管理权限的包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/Zba0EnaHRMmwxVsTJtmVQw/zh-cn_image_0000002821823621.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=D71E9DCDDAAF172EE82AAC63263D835CBA868639DB37B0BCFA587B0DFA129D8D "单击放大")

* 区域1：可见性配置，能够配置一个包的可见性，默认为公开可读。当配置为授权可读时，支持在区域2中添加可读白名单。当包设置为公开可读时，所有用户对包具有下载和查看权限；当包设置为授权可读时，仅添加在可读白名单中的用户具有包的下载权限。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/WZa97et3TuaaU6LO5YKlSQ/zh-cn_image_0000002821823593.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3988E6D83BB5CC7BEC8F736F19354267FAE8032507BC5DE2DD483619BFF623F "单击放大")

* 区域2：白名单配置，在白名单中的用户将具有包的下载和查看权限，包的所有者和维护者会自动添加到包的白名单中。点击“新增用户”或“删除”按钮，可以在白名单配置中添加或者删除查看者用户，所有者和维护者用户禁止被删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/_zSn3DFHR26d61nuYexoRQ/zh-cn_image_0000002793023644.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D92899FBE1104B922EF9E155B17AF26A9A2519E2FCB1921FC7D251E8E2F2D1C "单击放大")

* 区域3：管理所有者，包的所有者具有包的下载，上传，下架和编辑包tag权限。支持对包所有者进行新增和删除，当包仅剩唯一一个所有者用户时，禁止被删除。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/Nnz8k9meQhWHEOFPHSO9pA/zh-cn_image_0000002821823603.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D6FF06E1D2D051B210B19445FC45AF6CB85FEAFFE538446F54A23C9A097A6CA "单击放大")

### 上下架

点击“管理ohpm仓库三方包”按钮，进入仓库管理详情面板，展示所有已上传至ohpm-repo的三方包信息。上下架包含上传三方包、批量上传三方包、单个包下架、批量包下架和搜索三方包功能。

ohpm-repo从6.0.1版本开始，支持批量上传三方包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/n2EeuOKpTZiYlm6ry8HKgQ/zh-cn_image_0000002792863690.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E336D02843D47E1E0DBDC1D23D5942FEC39EA8B98CCE22B9430414D32AF4123 "单击放大")

* 区域1：上传三方包，点击“上传三方包”按钮，选择本地的三方包文件，将其上传至仓库中，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/7TBQpzCpRJStYbOWi3RaGA/zh-cn_image_0000002792863704.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D76EA0A0E8F602B7F182E5CF2CD9ED400697E9FEA071EA7947498D912D095CA "单击放大")
* 区域2：批量上传三方包，点击“批量上传三方包”按钮，选择本地的.zip文件，将其上传至仓库中，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/5f-2LrlQTMa7KH10iXMLCw/zh-cn_image_0000002793023656.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4910C2BA1527E3DE29B75A0300485B60701E51C3CE2444737B1E3D513696F66 "单击放大")
* 区域3：下架，点击指定包右边的“下架”按钮，进行单个包下架操作，输入下架原因即可完成包的下架，页面效果如下图所示：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/ZiD7qDY_TiSBpyBcFu6Qjg/zh-cn_image_0000002821743627.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=766CC12AAA24CE8F0BEAA591E6F8A0D8768439041E9B960F3BA7E3B1B6542EEE "单击放大")
* 区域4：批量下架，勾选包左边的待选框，点击“批量下架”按钮，能够批量下架已勾选的包，可以通过改变页面底部每页包含的数据值，批量下架更多的包。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/mqbB5sJyQkCWfXtHXosLkw/zh-cn_image_0000002793023690.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=C3CD2BEDE00A5C4EB26E72AD3129B3C024C1BF1D86145C293EE1ED86BE034A2B "单击放大")
* 区域5：筛选，点击列表标题旁的漏斗图标，可以进行包数据的筛选。支持通过Name、Version、Publisher、Author和PublishTime字段筛选包数据。例如筛选出Name带有数字3，版本号大于等于2.0.0，发布人为accessToken1的包，数据筛选效果如下图所示：

  - Name：支持对包名进行模糊搜索。

  - Version：支持输入最小版本号和最大版本号，进行版本号区间搜索。

  - Publisher：支持对包发布者名称进行模糊搜索。

  - Author：支持对包作者名称进行模糊搜索。

  - PublishTime：支持对包发布时间进行区间搜索。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1/v3/ztDeWq7YQ5CYkr7pFo8KSg/zh-cn_image_0000002793023648.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B20B2876AC9A34C972CE6528741E927E6146E6278DD1A398D0A0EB707E5F8F1 "单击放大")

### 编辑仓库

**ohpm-repo 6.0.0及以上版本**

从ohpm-repo 6.0.0版本开始，发布策略设置发生变化，支持分别设置标准版本发布策略和先行版本发布策略。标准版本（如1.0.0）和先行版本（如1.0.0-snapshot快照）的定义具体请参考[版本号格式](ide-ohpm-version-rules.md#section1340910343311)。

点击指定仓库的“编辑”图标按钮，进入仓库信息编辑界面，可以修改仓库的Name 、Uplink、可读策略、授权可读白名单、可写策略，授权可写白名单、标准版本发布策略、先行版本发布策略和描述信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/gvfArba-QnS6IqEBwxyn1w/zh-cn_image_0000002821823617.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=70AE339C510BC8095145981940E53E3452072D4AA62F250EAE58E74A38312A3B "单击放大")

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/intFo8qxS5G6Wsj3shdZAg/zh-cn_image_0000002793023682.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=B364CDD5480E4AC12182F3D7179291FFDD7A923D6DB1C03B65F542B5832F8590 "单击放大")

* Name：仓库的名称。当仓库发过包或者已添加授权可读白名单或可写白名单时，禁止修改仓库名。
* Uplink：配置代理仓库地址。其中Uplink为下拉框选择，选项为仓库管理页面的[uplinks](ide-ohpm-depot-management.md#zh-cn_topic_0000001792256181_uplinks)面板配置的Uplink仓库。
* 可读策略： 分为公开可读和授权可读。当一个仓库被设置为授权可读时，将出现授权可读名单配置项，系统管理员默认具有仓库读和写权限。当仓库设置为公开可读时，所有用户对仓库具有读权限，能够访问仓库中包的信息和下载包；当设置为授权可读时，仅授权可读白名单中用户拥有仓库的读权限。当仓库可读策略设置为授权可读时，可写策略默认选择授权可写，不可修改。
* 授权可读名单：当可读策略选择授权可读时，将出现授权可读名单配置项，能够逐个添加仓库可读用户。授权可读白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 可写策略：分为公开可写和授权可写。当一个仓库被设置为授权可写时，将出现授权可写名单配置项，仅在可写名单中的用户具有仓库的写权限，具有写权限默认具有读权限，系统管理员默认具有仓库读写权限。当仓库设置为公开可写时，所有用户对仓库具有写权限，能够对仓库中的包进行下载，上传，下架和编辑tag操作；当设置为授权可写时，仅授权可写白名单中用户拥有仓库的写权限。
* 授权可写名单：当可写策略选择授权可写时，将出现授权可写名单配置项，能够逐个添加仓库可写用户。授权可写白名单最多添加200个。支持搜索用户名逐个添加，也支持使用英文逗号分隔用户名批量添加。
* 发布策略：分为禁止同版本覆盖和支持同版本覆盖两种模式。在禁止同版本覆盖模式下，若尝试向仓库重复发布同一版本的包，系统会报错提示“该三方库已存在此版本”，确保版本唯一性。在支持同版本覆盖模式下，允许重复发布同版本包，新包将直接覆盖旧包，适用于需要持续更新的场景。用户可通过配置灵活选择适合的发布策略。**覆盖操作不可逆，请谨慎选择**。

### 删除仓库

点击“删除”图标按钮将删除当前选中的仓库。当仓库下存在上架包时禁止删除仓库，当仅剩最后一个仓库时禁止删除。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/o6K3lc20RNK0CgoBjsKQ7Q/zh-cn_image_0000002821743591.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=58577713ADF1C83C607AEEB6CB728F4A98ADC8759D7482BBA46D5841E0762214 "单击放大")

### 新增仓库

**ohpm-repo 6.0.0及以上版本**

点击“+”图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，标准版本（如1.0.0）发布策略默认为禁止同版本覆盖，先行版本（如1.0.0-snapshot快照）发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/J9_-g5TsQ92VJsuZUmNyVQ/zh-cn_image_0000002792863708.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=F55DF3E581983FBDA4B36678675754854B862C7C38568433A61BB19375692652 "单击放大")

**ohpm-repo 6.0.0以下版本**

点击“+”图标按钮将新增一个仓库，可以对仓库的Name、Uplink、可读策略、可写策略、发布策略和描述信息进行编辑。可读策略默认为公开可读，可写策略默认为公开可写，发布策略默认为禁止同版本覆盖。最多支持创建20个仓库。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/h2IPkYwcROWgclzRYIr5WA/zh-cn_image_0000002821823585.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6765462F9721F881FA4C86A30B6CBA505B49C5AC3DC6642AA3E5526060A651 "单击放大")

## uplinks

uplinks功能可以让当前仓库获取配置的uplink仓库的所有包，若从某个已配置uplink的仓库下载当前仓库中不存在的三方包时，则会通过uplink仓库下载该包，如果访问uplink仓库需要代理，请配置好所需代理信息，uplink页面如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6a/v3/Ne2WB5oXQbOTfvP5Zw_75g/zh-cn_image_0000002792863724.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=D080310409E478A308A2F9AA512F1CC550B33A9D2CD6DBBB437ABEF2FB6011ED "单击放大")

1. 点击新增按钮，可以创建新的uplink仓库。一旦完成新增uplink仓库的设置，必须前往仓库管理 > 管理仓库 > 编辑页面进行应用，这样该功能才会生效，且ohpm-repo只允许同时配置一个uplink仓库。uplink仓库地址不建议配置为其他ohpm-repo的地址，避免出现仓库A配置uplink为仓库B，仓库B配置uplink为仓库A，导致循环查找问题。

   ohpm-repo从6.0.1版本开始，新增uplink证书校验开关（默认开启）。开启状态下，系统将验证HTTPS协议uplink地址的服务器证书，请提前在config.yaml的uplink\_ca\_files中配置可信CA证书，详见[配置文件](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_uplink)，关闭开关则跳过证书校验。

   页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/7WA7AQ7qT4iPAV2Y6yS5uw/zh-cn_image_0000002821743611.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC33963B49FBA8A5808BA0B410FCB2E628A137E63B45C4D2C96219B4C07E624B "单击放大")
2. 点击编辑，可以修改已配置的uplink仓库信息，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/idsMbFL7QmK-g4VYX-q3Uw/zh-cn_image_0000002821823607.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFC9B1A19354618E6150308D9CA0668B0E7346DF14C64EE8A83C7FAC7EBEB52E "单击放大")
3. 点击删除，可以删除配置的uplink仓库，页面效果如下图所示：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/sBX6nUx5QYC6lNdg0pf7XA/zh-cn_image_0000002792863678.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FA79E75E1423ABC1E8E07734310036B3B6425CA63F1835C92746D5898B96AFF "单击放大")
4. 由于搭建的ohpm-repo私仓可能需要通过代理来访问已配置的uplink仓库，因此ohpm-repo提供了代理功能。点击配置代理，可以添加代理信息，页面效果如下图所示：

   **说明** 

   HttpProxy、HttpsProxy和uplinks仓库地址有关，与搭建的代理服务器协议无关。若uplinks仓库地址是http协议，则选择HttpProxy配置代理；若uplinks仓库地址是https协议，则选择HttpsProxy配置代理。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/dOXwUZOFQFSocpoU6HDbzA/zh-cn_image_0000002821823589.png?HW-CC-KV=V1&HW-CC-Date=20261230T011626Z&HW-CC-Expire=31536000000&HW-CC-Sign=7039CB408E64E7CCD6EDC0BE750664122A1564FB36E1070C1A04925486C6C0E8 "单击放大")
