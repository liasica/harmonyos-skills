---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/local-app-install
title: 本地安装应用开发指导（PC/2in1）
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 本地安装应用开发指导（PC/2in1）
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:16+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:f4c47416fe87f8042dc529694ba983615f1d719bf4250fe11fd786a9a00c7863
---

本地安装指应用不通过应用市场上架分发，而是由开发者或分发方在本地直接提供APP安装包，通过本地安装方式将应用安装到设备上。

从API版本26.0.1开始，系统支持用户在本地安装应用，本文将说明如何开发与使用支持本地安装的应用。

## 开发本地安装应用

### 创建APP

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > APPID”，进入“APPID”页面，点击“创建”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/HZt7__XEQEuISh3pcdnFGg/zh-cn_image_0000002829745987.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E8E8326C165BBB04BC112314404F14937B387E05B22637CF6F06A7237A00367)

### 申请Developer ID证书和Profile

本地安装应用的签名配置，需申请Developer ID证书和Profile，详细流程可参考[申请证书和Profile文件](../doccenter-deveco-studio/ide-hmos-publish-app.md#section178461193713)。

**申请证书：**

1.参照[生成密钥和证书请求文件](../doccenter-atomic-service/configuring-signature.md#生成密钥和证书请求文件)准备好证书请求文件。

2.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

3.在左侧导航栏选择“ID、证书和Profile > 证书”，进入“证书”页面，点击“新增证书”，证书类型必须选择DeveloperID证书：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/f0r-c0tJSC-NeRHhSlIrEg/zh-cn_image_0000002801306132.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BAF5472CB405E483197EB9747F71CC6B1210C840FF3307B3B2B56FA0B4B26CD)

证书申请成功后，“证书”页面展示证书名称等信息。点击“下载”，将生成的证书保存至本地，供后续调试签名使用。

**申请Profile：**

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > Profile”，进入“Profile”页面，点击“添加”，Profile类型必须选择Developer ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/di82Ok0XSVeha4VN0oZscg/zh-cn_image_0000002801146186.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=544825BD34B563C5CBB4446F6C2F3BD44524436580446E3D8E126A891A750E7D)

Profile创建成功后，“Profile”页面展示Profile名称等信息。点击“下载”，将创建的Profile保存至本地，供后续调试签名使用。

### 签名配置

本地安装应用需要配置签名后才能安装，打开应用工程的签名配置，将之前步骤中申请的和签名相关的文件在签名配置中按照下图进行配置：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/igQ0cbKtRYSWYgtAcI4mBw/zh-cn_image_0000002829706045.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7456B4655EC3B5AC24F06DBA28F850ADCEA8B19F256A0668417033A5FE6AE4A)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/CCWa5tb2TgK224koPgtLWA/zh-cn_image_0000002829745989.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=245343D0254ACE0AF489ECE074AD80F594D6DE7142E3422D348D3FB6D4EDB6B4)
2. 编译完成后，会在工程目录中生成对应的APP安装包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/j5R5WnCtQgSOeQ4HVvoD2Q/zh-cn_image_0000002801306134.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=9B5FAF13E962F1D66D4FC3A19DFDD54C56E76D12A87383A28C9C600E2FC29103)

## 分发本地安装应用

本地安装应用的签名证书由开发者持有，不依赖应用市场的上架分发体系。因此，HarmonyOS允许开发者**自行选择分发渠道**，将签名后的APP安装包通过任意途径分发给用户。

系统侧的分发约束如下：

1、**安装包必须携带有效签名证书** — 系统在安装时会验证该软件是否来自已知的开发者且未被修改。

2、**用户需授权安装来源** — 首次安装非应用市场来源的应用时，用户需在**设置 > 隐私和安全 > 高级**，打开**允许来自非应用市场的应用**开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/11s8UJnzQh2Y3rb7cgmTiA/zh-cn_image_0000002801146188.png?HW-CC-KV=V1&HW-CC-Date=20261209T043716Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D8EA28620083E097A0AC588BCC86AACA77098E5B9D056CE60F8952C566316C5)

除上述约束外，开发者可自由决定分发方式、分发范围和目标受众。
