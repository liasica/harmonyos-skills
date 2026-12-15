---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/local-app-install
title: 本地安装应用开发指导（PC/2in1）
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 本地安装应用开发指导（PC/2in1）
category: harmonyos-guides
scraped_at: 2026-12-15T22:56:46+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:be800a4c68523d3a8413cd748a8f933a1e9326f74217628d4b419e690e0418b9
---

本地安装指应用不通过应用市场上架分发，而是由开发者或分发方在本地直接提供APP安装包，通过本地安装方式将应用安装到设备上。

从API版本26.0.1开始，系统支持用户在本地安装应用，本文将说明如何开发与使用支持本地安装的应用。

## 开发本地安装应用

### 创建APP

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > APPID”，进入“APPID”页面，点击“创建”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/MKRXGM6CQEii8zpCtNI8sA/zh-cn_image_0000002834384159.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7C3976490D3FDEB888699F936862B926625901B88C2DE4F31EE06AE16BD721C)

### 申请Developer ID证书和Profile

本地安装应用的签名配置，需申请Developer ID证书和Profile，详细流程可参考[申请证书和Profile文件](../doccenter-deveco-studio/ide-hmos-publish-app.md#section178461193713)。

**申请证书：**

1.参照[生成密钥和证书请求文件](../doccenter-atomic-service/configuring-signature.md#生成密钥和证书请求文件)准备好证书请求文件。

2.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

3.在左侧导航栏选择“ID、证书和Profile > 证书”，进入“证书”页面，点击“新增证书”，证书类型必须选择DeveloperID证书：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/8_mJb-pSTROsUjylfEMdVA/zh-cn_image_0000002805984468.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA4070E1E4AB1B62FB84543E2F8A0C118D11AFBC89223638BC0B5ABB8AD1279A)

证书申请成功后，“证书”页面展示证书名称等信息。点击“下载”，将生成的证书保存至本地，供后续调试签名使用。

**申请Profile：**

1.登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/)，选择“开发者管理”。

2.在左侧导航栏选择“ID、证书和Profile > Profile”，进入“Profile”页面，点击“添加”，Profile类型必须选择Developer ID。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/OkrHHTzyQxebEVS2lMwADQ/zh-cn_image_0000002834464155.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7E808996BB227FE06D034D835A022929D516E5FCC8F1F99A911E457FA83FB03)

Profile创建成功后，“Profile”页面展示Profile名称等信息。点击“下载”，将创建的Profile保存至本地，供后续调试签名使用。

### 签名配置

本地安装应用需要配置签名后才能安装，打开应用工程的签名配置，将之前步骤中申请的和签名相关的文件在签名配置中按照下图进行配置：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/08/v3/zRg-K-vaToOjx7BDi3iSOA/zh-cn_image_0000002806144402.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=53DDBA58ACD6E4E68BA1F7D545B801B9E5BC1D01A9812356980D95A7C852D60F)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9c/v3/OpEZV_vJSA2W7KQtzuEEmQ/zh-cn_image_0000002834384161.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD33DB2B325FD650B3D6D792D08F569146F2D16FF572EAB8F5C23ECBA6133E82)
2. 编译完成后，会在工程目录中生成对应的APP安装包产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/_Vpt2zaUTOG2toKdU0jPww/zh-cn_image_0000002805984470.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=D221E10CE3B4C35349866C25E7763FA87AAE29BB3394465263FF70BC2517FBC6)

## 分发本地安装应用

本地安装应用的签名证书由开发者持有，不依赖应用市场的上架分发体系。因此，HarmonyOS允许开发者**自行选择分发渠道**，将签名后的APP安装包通过任意途径分发给用户。

系统侧的分发约束如下：

1、**安装包必须携带有效签名证书** — 系统在安装时会验证该软件是否来自已知的开发者且未被修改。

2、**用户需授权安装来源** — 首次安装非应用市场来源的应用时，用户需在**设置 > 隐私和安全 > 高级**，打开**允许来自非应用市场的应用**开关。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/uGQbzIBYS0-auVbP2QyIZA/zh-cn_image_0000002834464157.png?HW-CC-KV=V1&HW-CC-Date=20261215T145646Z&HW-CC-Expire=31536000000&HW-CC-Sign=47D9CC8F3CC215D30833E11E08CB238528766E5AC3B1CC89860544D653963576)

除上述约束外，开发者可自由决定分发方式、分发范围和目标受众。
