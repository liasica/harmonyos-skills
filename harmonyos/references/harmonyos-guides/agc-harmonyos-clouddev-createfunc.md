---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-createfunc
title: 创建并配置函数
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云函数 > 创建并配置函数
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:36+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:b4f6de191dc4d2c9406b48266759885676a50aa5cbb74b413703d5bce1cb6b7d
---

您可直接在DevEco Studio创建函数、为函数配置调用的触发器等。

## 创建函数

1. 右击“cloudfunctions”目录，选择“New > Cloud Function”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/4_rhtPIeS0u5r8BN4Iv5rQ/zh-cn_image_0000002383015060.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=9FACBD87A6E6663AC8DCEA39EC2AE183A13D646B0CAB2391C3BFD4CF4DCCD0E7)
2. 在“Select the Cloud Function Type”栏选择“Cloud Function”，输入云函数名称（如“my-cloud-function”），点击“OK”。

   函数名称长度2-63个字符，仅支持小写英文字母、数字、中划线（-），首字符必须为小写字母，结尾不能为中划线（-）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/19/v3/X9XVzmH4TAS61tjCIBLb1Q/zh-cn_image_0000002214858969.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB9BD1D286DCF75976D6727C1CF0F5D549D20590E3E48D28D3939BDBE061C57D)

   “cloudfunctions”目录下生成新建的“my-cloud-function”函数目录，目录下主要包含如下文件：

   * 函数配置文件“function-config.json”
   * 函数入口文件“myCloudFunction.ts”
   * 依赖配置文件“package.json”

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/TDeOOog4ReWV7VWVHn72fQ/zh-cn_image_0000002179338652.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D6366B605C23222400FDD21EBCD66E0E1369953311079B2B12695D1DEAA7F19)

## 配置函数

函数创建完毕后，您可在配置文件“function-config.json”的“triggers”下配置触发器，通过触发器暴露的触发条件来实现函数调用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/G54fcJM8RT62cBa_O6Jsbw/zh-cn_image_0000002296067548.png?HW-CC-KV=V1&HW-CC-Date=20261223T001536Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E5EE0F8D434925D6A836503BBD7A1A892D868B961D02ED0DE473BD1B3E49293)

**说明** 

* “functionType”表示函数类型，值为创建时自动生成。“0”表示云函数，“1”表示云对象。

* 如您需在函数部署完成后更新触发器，请先删除之前的触发器配置，再添加新的触发器配置，否则您的更新将不生效。

* HTTP触发器

  “function-config.json”文件中已为您自动完成HTTP触发器配置。配置了HTTP触发器的函数被部署到云端后，您的应用即可通过Cloud Foundation Kit调用函数。关于如何使用HTTP触发器调用函数，请参见[调用函数](cloudfoundation-call-function.md)。

  ```screen
  {
    "type": "http",
    "properties": {
      "enableUrlDecode": true,
      "authFlag": "true",
      "authAlgor": "HDA-SYSTEM",
      "authType": "apigw-client"
    }
  }
  ```

  + type：触发器类型，配置为“http”。
  + properties：触发器属性，属性参数如下表所示。

    | 参数 | 说明 |
    | --- | --- |
    | enableUrlDecode | 通过HTTP触发器触发函数时，对于contentType为“application/x-www-form-urlencoded”的触发请求，是否使用URLDecoder对请求body进行解码再转发到函数中。  - true：启用。 - false：不启用。 |
    | authFlag | 是否鉴权，仅支持取值为 true。 |
    | authAlgor | 鉴权算法，默认为HDA-SYSTEM。 |
    | authType | HTTP触发器的认证类型。  - apigw-client：端侧网关认证，适用于来自APP客户端侧（即本地应用或者项目）的函数调用。 - cloudgw-client：云侧网关认证，适用于来自APP服务器侧（即云函数）的函数调用。 |

* CLOUDDB触发器

  您需在“function-config.json”文件中手动为函数配置CLOUDDB触发器。配置CLOUDDB完成后，当云数据库发生插入或者更新数据、删除数据、清空数据等变更操作时将触发云函数。

  ```screen
  {
    "type": "clouddb",
    "properties": {
      "eventSourceId": "9***-test-user",
      "eventType": "onUpsert",
      "enabled": "true"
    }
  }
  ```

  + type：触发器类型，配置为“clouddb”。
  + properties：触发器属性，属性参数如下表所示。

    | 参数 | 说明 |
    | --- | --- |
    | eventSourceId | CLOUDDB触发器的数据源。  格式为：项目ID-CloudDB存储区名称-CloudDB对象类型名称，例如**“**99034201568569469-StorageArea-student**”**。  - CloudDB存储区名称以字母开头，可选范围为[0-9A-Za-z]，不带下划线，长度为1~20个字符。 - CloudDB对象类型名称以字母开头，可选范围为[0-9A-Za-z\_]，不允许以sqlite\_开头，不允许以下划线结尾，长度为1~30个字符。 |
    | eventType | 触发器支持的事件类型。  - onUpsert：数据表插入或更新数据。 - onDelete：数据表删除数据。 - onDeleteAll：数据表清空。 - onWrite：数据插入或更新事件、数据删除事件、数据表清空事件。 |
    | enabled | 标识触发器的状态。默认为启用（true），可设置。 |
