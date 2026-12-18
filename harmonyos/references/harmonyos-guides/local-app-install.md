---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/local-app-install
title: 本地安装应用开发指导（PC/2in1）
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 本地安装应用开发指导（PC/2in1）
category: harmonyos-guides
scraped_at: 2026-12-19T07:26:55+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:51e969bba4fc1a3c45beffdaca3a2b09f2ab391010c63fc1a107accb302af23c
---

本地安装指应用不通过应用市场上架分发，而是由开发者或分发方在本地直接提供APP安装包，通过本地安装方式将应用安装到设备上。

从API版本26.0.1开始，系统支持用户在本地安装应用，本文将说明如何开发与使用支持本地安装的应用。

## 开发本地安装应用

### 创建APP

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > APPID”，进入“APPID”页面，点击“创建”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/hLPjCoEcQjyjTtyMpdidow/zh-cn_image_0000002838482869.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFACD3F336BAAD055D1452630ECB6D1155D6F9E6EF60DB14801D8C7A90F6B36B)

### 申请Developer ID证书和Profile

本地安装应用的签名配置，需申请Developer ID证书和Profile，详细流程可参考[申请证书和Profile文件](../doccenter-deveco-studio/ide-hmos-publish-app.md#section178461193713)。

**申请证书：**

1.参照[生成密钥和证书请求文件](../doccenter-atomic-service/configuring-signature.md#生成密钥和证书请求文件)准备好证书请求文件。

2.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

3.在左侧导航栏选择“ID、证书和Profile > 证书”，进入“证书”页面，点击“新增证书”，证书类型必须选择DeveloperID证书：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/3PjMiPOzSnCea4GzNXaoyQ/zh-cn_image_0000002810362942.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEDB95422265E5D62DBF0218A4B2761A639493BE4817B5D9C2B11D7E0E27DAE4)

证书申请成功后，“证书”页面展示证书名称等信息。点击“下载”，将生成的证书保存至本地，供后续调试签名使用。

**申请Profile：**

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > Profile”，进入“Profile”页面，点击“添加”，Profile类型必须选择Developer ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cc/v3/cua5N6sPR2aGugWkBrgKVw/zh-cn_image_0000002838522841.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D48EEA29788D990CC9E0B206AEAEA1C1AE6E7529684A6564B1B4D9D5989D6A)

Profile创建成功后，“Profile”页面展示Profile名称等信息。点击“下载”，将创建的Profile保存至本地，供后续调试签名使用。

### 签名配置

本地安装应用需要配置签名后才能安装，打开应用工程的签名配置，将之前步骤中申请的和签名相关的文件在签名配置中按照下图进行配置：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/qiQMEwCiR1ynmURtwoM7SA/zh-cn_image_0000002810522936.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=05547CB38BE5D849A31AAF6DAF3FAF7C554E79865C18B603AC542FDE9916BE30)

### 工程配置

本地安装应用仅支持PC/2in1设备类型，需修改模块级module.json5，配置deviceTypes字段为"2in1"，如下图所示：

```json
"deviceTypes": [
  "2in1"
]
```

本地安装应用的配置与普通应用不同，需修改工程级build-profile.json5，配置installerMode字段为true，如下图所示：

```json
"products": [
  {
    "buildOption": {
      "packOptions": {
        "installerMode": true
      }
    }
  }
]
```

### 编译打包

1. 选择工程目录，通过DevEco Studio菜单栏的构建(Build) > 编译 Hap(s)/App(s) > 编译 APP(s)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/qhQonADlR_Sw6heLU03_Ew/zh-cn_image_0000002838482871.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=98BD5C286127DAFF4AE4FFCE962CC943FF6E1220ED6952C6876879D330479CBC)
2. 编译完成后，会在工程目录中生成对应的APP安装包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/w-efp6D2STGm_W3pq2Gefw/zh-cn_image_0000002810362944.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=CE7A81BE1E238E9976A3DD7B4A9F0770393039615AEA79FAE341153A4F8E5B5A)

## 分发本地安装应用

本地安装应用的签名证书由开发者持有，不依赖应用市场的上架分发体系。因此，HarmonyOS允许开发者**自行选择分发渠道**，将签名后的APP安装包通过任意途径分发给用户。

系统侧的分发约束如下：

1、**安装包必须携带有效签名证书** — 系统在安装时会验证该软件是否来自已知的开发者且未被修改。

2、**用户需授权安装来源** — 首次安装非应用市场来源的应用时，用户需在**设置 > 隐私和安全 > 高级**，打开**允许来自非应用市场的应用**开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/KXyLKRaUS1yLWmDEGgQ2dA/zh-cn_image_0000002838522843.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F7025940AB0E74E86CDA4E3DC85A163E9ECE0CC26E57377019AFE9C248CEF3D)

除上述约束外，开发者可自由决定分发方式、分发范围和目标受众。
