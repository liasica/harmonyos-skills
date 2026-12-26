---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-prefetch-config
title: 配置预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > 配置预加载
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:54+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:9afede52ecaf6ebef7fafdd739df0928f790174b02a95118edcc234cd1b78694
---

安装预加载、周期性预加载和跳链安装预加载需分别进行配置，且三者均可通过云函数和开发者服务器（即HTTPS请求）两种数据来源方式来实现。

对于不同类型的开发者，支持的数据来源方式有所不同：

* 个人开发者：数据来源默认选择云函数，且仅支持通过云函数来实现预加载。需要开通云函数服务并创建函数才可以配置。
* 非个人开发者：数据来源支持云函数和开发者服务器两种。可根据实际需要进行选择。

下文介绍如何配置两种数据来源方式的预加载实现。

## 数据来源为云函数

### 前提条件

* 已[开通预加载服务](cloudfoundation-enable-prefetch.md)。
* 已[创建函数](cloudfoundation-create-and-config-function.md)。

### 绑定云函数

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中选择需要配置预加载的HarmonyOS应用/元服务。
3. 在左侧导航栏选择“开放能力配置 > 预加载”，进入预加载页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/vRVXc8CzRI6_XwbmjwpkOQ/zh-cn_image_0000002815578968.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=85F0A13DE77A3814019C914958B31F4271B7B9D45B97733982EC8B27D9C8245F)
4. 根据实际需要，在“周期性预加载”、“安装预加载”或者“跳链安装预加载”区域，“数据来源”选择“云函数”，然后点击“函数名称”后的“修改”。

   **说明** 

   * 跳链安装预加载仅支持在HarmonyOS应用中调用。
   * 由于跳链安装预加载功能需要使用App Linking Kit提供的延迟链接能力，因此在配置跳链安装预加载之前，请务必先完成延迟链接的开发。具体请参见[通过延迟链接跳转至应用详情页](applinking-deferredlink.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/GyzxOWTySe6tmOsCkg71PA/zh-cn_image_0000002843858711.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=31EB6E348135F4C77520D8DB71AD44708B75FCB6B1EA60A41460F78B6E04D76A)
5. 以“周期性预加载”为例，在“函数名称”下拉框选择实现周期性预加载的函数名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/QqIK0uL6TlKqptm2bTWJKg/zh-cn_image_0000002843778731.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=4061CB9EB58475E3009E134A8ED80A26D206852CAA7B467597F83FCB0A515B2E)
6. 点击“保存”完成周期性预加载配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/51ogW6jvRg6UG1dTsRMe2A/zh-cn_image_0000002815738940.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=2DE68C1BA5C927681940105712D6EF7C214F6D733508F7A9A133ADF084299094)
7. 若配置“安装预加载”或“跳链安装预加载”，重复步骤4-6即可。
8. （可选）若后续需要修改绑定的云函数，只需点击“函数名称”后的“修改”进行更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/3jTyTULtQL2oatyr9L2dtA/zh-cn_image_0000002815578970.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFFCFA6488B4C80E87AB9520B0F85E43073F8D3C24D52B911C4279C531E51466)

## 数据来源为开发者服务器

### 前提条件

已[开通预加载服务](cloudfoundation-enable-prefetch.md)。

### 配置服务器地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中选择需要配置预加载的HarmonyOS应用/元服务。
3. 在左侧导航栏选择“开放能力配置 > 预加载”，进入预加载页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/VZLES7D8QTiPrGxqYTCubg/zh-cn_image_0000002815578968.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C9763EC01D2A47C21925C741C374BC9C1B82B26CFC86D573B18721B649F6C00)
4. 根据实际需要，在“周期性预加载”、“安装预加载”或者“跳链安装预加载”区域，“数据来源”选择“开发者服务器”。

   **说明** 

   * 跳链安装预加载仅支持在HarmonyOS应用中调用。
   * 由于跳链安装预加载功能需要使用App Linking Kit提供的延迟链接能力，因此在配置跳链安装预加载之前，请务必先完成延迟链接的开发。具体请参见[通过延迟链接跳转至应用详情页](applinking-deferredlink.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/X5PTfYocSOqr4z7A8g9Nzg/zh-cn_image_0000002843858713.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B027752ACBDAA4F73F3740A474357F7D645818CB8CA0BF7538C76CEE3CFD2B6)
5. 点击“下载地址”后的“修改”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/0dSp1TUyRS2c0ldCqT__tQ/zh-cn_image_0000002843778733.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=46CDA86ADC52D07610F0B763D5E694CE72A2CFEDD6E802C592732A05062AE597)
6. 以“周期性预加载”为例，“下载地址”以“https://”开头，输入框中输入服务器地址，配置完成后点击“保存”。

   需要注意以下几点：

   * 仅支持填写一个服务器地址，需包含预加载资源接口路径，如图中示例：prefetchData。
   * 域名：须填写完整的域名。例如www.example.com，不可写为example.com。
   * IP地址：须填写准确的IP地址，确保没有输入错误。
   * 端口号：如果要指定端口号，可在服务器地址后面以冒号分隔，例如https://www.example.com:443。HTTPS协议的默认端口号（443）可以省略。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/Aa9joF5MSj2x92ysHWfm-Q/zh-cn_image_0000002815738942.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0C62000E980320287C501EA87F06ED92DFE528721911FE9C8793DCB8A722197)

   后续HarmonyOS 开发者中心会周期性地向该处配置的开发者服务器（即下载地址）发起一个HTTP GET请求，其中包含的query参数请参考[开发者服务器接口规范](cloudfoundation-prefetch-cloud-interdev.md#开发者服务器接口规范)，获取到数据后会将整个HTTP body缓存在本地。

   **说明** 

   * 开发者服务器接口返回的数据内容需仅包含文本、图片、视频、音频等供页面展示的静态资源，不支持包含代码、脚本等动态数据。
   * 开发者服务器接口返回的数据类型为其自定义格式的JSON或字符串数据，大小需限定在3MB以内。
7. 若配置“安装预加载”，重复步骤4-6即可。
8. （可选）若后续需要修改下载地址，只需点击“下载地址”后的“修改”进行更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/YkiCt9jSRqaH5qHfzv6NkA/zh-cn_image_0000002815578972.png?HW-CC-KV=V1&HW-CC-Date=20261226T232853Z&HW-CC-Expire=31536000000&HW-CC-Sign=9300C121F0A6B445B2F90B9D6EF91F9FEA5536690F85C5CD700CDCD390C8528D)
