---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/local-app-install
title: 本地安装应用开发指导（PC/2in1）
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 本地安装应用开发指导（PC/2in1）
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:31+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:f8b39f0025111891d37aa409f89d04aa0ea0b33d942d72db0e5074d55005a41a
---

本地安装指应用不通过应用市场上架分发，而是由开发者或分发方在本地直接提供APP安装包，通过本地安装方式将应用安装到设备上。

从API版本26.0.1开始，系统支持用户在本地安装应用，本文将说明如何开发与使用支持本地安装的应用。

## 开发本地安装应用

### 创建APP

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > APPID”，进入“APPID”页面，点击“创建”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/atI_RNA9RRqHybxCpyIH1Q/zh-cn_image_0000002843776833.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=C96130B5E38E6A710C6ABA6213206FC70E322E728401F5BD9FB9EC2F84B68241)

### 申请Developer ID证书和Profile

本地安装应用的签名配置，需申请Developer ID证书和Profile，详细流程可参考[申请证书和Profile文件](../doccenter-deveco-studio/ide-hmos-publish-app.md#section178461193713)。

**申请证书：**

1.参照[生成密钥和证书请求文件](../doccenter-atomic-service/configuring-signature.md#生成密钥和证书请求文件)准备好证书请求文件。

2.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

3.在左侧导航栏选择“ID、证书和Profile > 证书”，进入“证书”页面，点击“新增证书”，证书类型必须选择DeveloperID证书：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/rIozIIl5T7OXmNQ_K9pLGQ/zh-cn_image_0000002815737044.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=470C44D8AE9AAC8FAB89086C92E3F30AFBB3BF668458F229CA59E9BBA6773F0B)

证书申请成功后，“证书”页面展示证书名称等信息。点击“下载”，将生成的证书保存至本地，供后续调试签名使用。

**申请Profile：**

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > Profile”，进入“Profile”页面，点击“添加”，Profile类型必须选择Developer ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/puvc8EniSUq6V0gnJE-aEw/zh-cn_image_0000002815577074.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=F5B39714639C57F02229F76A106EF2CCFF137B47C620C9A9B31C08734956B58E)

Profile创建成功后，“Profile”页面展示Profile名称等信息。点击“下载”，将创建的Profile保存至本地，供后续调试签名使用。

### 签名配置

本地安装应用需要配置签名后才能安装，打开应用工程的签名配置，将之前步骤中申请的和签名相关的文件在签名配置中按照下图进行配置：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f6/v3/HIad3rBHTYaDNOoJmva0fw/zh-cn_image_0000002843856817.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=6448655D370A4ED7BC7045B81794A9F73FD8D5586599E9136C356678C9C5D28A)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/nPJRKSeeSe6UuplFt8qp6Q/zh-cn_image_0000002843776835.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9AC1741083C9DD8E0DA00884DA850F145ACBE28D1857311E9BD324A1C7384B2)
2. 编译完成后，会在工程目录中生成对应的APP安装包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/xzkDXmldRMCxwxdtl3lCrA/zh-cn_image_0000002815737046.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=D895DB0939FC73959CB208E900852C8C9ADDCAB4D985095AD4711B62277C083A)

## 分发本地安装应用

本地安装应用的签名证书由开发者持有，不依赖应用市场的上架分发体系。因此，HarmonyOS允许开发者**自行选择分发渠道**，将签名后的APP安装包通过任意途径分发给用户。

系统侧的分发约束如下：

1、**安装包必须携带有效签名证书** — 系统在安装时会验证该软件是否来自已知的开发者且未被修改。

2、**用户需授权安装来源** — 首次安装非应用市场来源的应用时，用户需在**设置 > 隐私和安全 > 高级**，打开**允许来自非应用市场的应用**开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/1Pd5fKV9T_eQ9uy3ykNgSA/zh-cn_image_0000002815577076.png?HW-CC-KV=V1&HW-CC-Date=20261226T232731Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF356133AF119A97E9C52C85A159A3DB96595CCC0FF057221B27E1E21FBE3AEA)

除上述约束外，开发者可自由决定分发方式、分发范围和目标受众。
