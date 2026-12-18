---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-modules-on-demand-loading
title: 应用按需加载方案
breadcrumb: 最佳实践 > 性能 > 性能场景优化案例 > 资源与存储优化 > 应用按需加载方案
category: best-practices
scraped_at: 2026-12-19T07:35:34+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:34335737c00e02193b4247dc01a124a93a3e476deb85c0a65a1985150387431e
---

## 概述

HarmonyOS应用功能不断迭代增加，导致包体积大小不断增长。从厂商维度看，预装应用越大，留给用户的可用空间就越少，ROM的竞争力会随之下降。同时，系统包的下载和升级时长也会增加，导致用户升级体验变差。在存储涨价的背景下，这一问题尤为明显。从应用维度看，应用越大，用户在下载安装过程中耗费的流量越多，安装等待时间也越长。这会拉低应用的下载转化率，同时影响应用首启和运行时的体验。

在包体积优化方案中，按需加载具有显著效果。对于应用中用户不常用的功能，可考虑通过产品特性按需加载的方式，在用户实际使用时再从应用市场获取安装，从而减少ROM预置及用户初次下载的包大小，有效降低应用包体。

HarmonyOS应用按需加载接入包含拆分按需包[HSP](../doccenter-getting-started/in-app-hsp.md)、代码实现与能力测试三个环节。拆分按需包HSP是实现按需加载功能的前提，HSP作为动态共享包，支持运行时按需加载且不重复拷贝；代码实现环节需完成相应代码开发，实现按需加载HSP功能；能力测试用于验证按需加载功能是否正确，确保功能符合预期。

## 实现步骤

1、拆分按需包HSP，提供3种方案供参考：

（1）将HAR转为HSP：改造成本低，仅需修改配置；

（2）新建HSP作为入口文件：改造难度低；

（3）新建集成态HSP，并在主工程引用：能跨应用加载按需HSP。

每个加载的HSP都需要占用一定的系统资源，过多的HSP包会对应用的性能造成影响。

2、代码实现：使用[产品特性按需分发](../doccenter-capabilities/store-moduleinstall.md)能力实现模块按需下载和安装。

3、能力测试：

（1）本地调试，参考[接入调试功能](../doccenter-capabilities/store-moduleinstall_arkts.md#接入调试功能)：仅支持debug包调试，不需要上架；

（2）上架测试，发起[AppTest邀请测试](../doccenter-submission/agc-help-apptest-invite-test-0000002258071220.md)：需要上架，接近真实场景。

## 拆分按需包HSP

对按需包HSP进行拆分时，根据开发者工程结构的不同，可分为基础包与按需包在同一工程和按需包为集成态HSP两种典型场景。

### 基础包和按需包在同一工程

**场景描述**

应用首次下载的基础包和后续按需下载的HSP包在同一工程中。

```screen
project/        # Main project
├── hap/        # Base package (Entry HAP)
└── hsp1/       # On-demand HSP
```

**开发步骤**

1、拆分按需包HSP，有如下两种方案：

（1）HAR转HSP：将按需加载的模块所在HAR包转换为HSP包，并将此HSP包作为按需加载包，转换方法可参考[HAR转HSP指导](../doccenter-getting-started/har-to-hsp.md)；

（2）新建HSP作为入口文件：新建按需HSP，在入口文件中将需要按需加载的模块导入再导出。

2、按需包使用，需要在基础包的oh-package.json5文件配置dynamicDependencies。

```json
// oh-package.json5
{
  ...
  "dynamicDependencies": {
    // Reference hsp1
    "hsp1": "file:../hsp1"
  }
}
...
```

3、在HAP和HSP中引用相同HAR时，编译会重复打包，可配置deduplicateHar去重，减少包体积，配置项可参考[packOptions](../doccenter-deveco-studio/ide-hvigor-build-profile-app.md#section03812484215)。

### 按需包为集成态HSP

**场景描述**

按需包是单独工程的[集成态HSP](../doccenter-getting-started/integrated-hsp.md)，非基础包所在的主工程，而是通过在主工程中依赖集成态HSP。集成态HSP可以给不同的bundleName的工程集成使用。

```screen
hsp-project/                     # Integrated HSP project
└── hsp1/                        # Integrated HSP module (published as @ohos/hsp1@1.0.0)

project/                         # Main project
└── hap/                         # Base package (Entry HAP)
```

**开发步骤**

1、将集成态HSP构建并[发布HSP共享包](../doccenter-deveco-studio/ide-har-publish.md#section1681626906)；

2、在主工程的oh-package.json5文件配置dynamicDependencies。

```json
// oh-package.json5
{
  ...
  "dynamicDependencies": {
    // Reference hsp1
    "@ohos/hsp1": "1.0.0"
  }
}
```

## 代码开发

### 开发步骤

开发者完成HSP拆分后，需通过代码开发实现按需加载能力，具体的代码开发指导请参考[产品特性按需分发](../doccenter-capabilities/store-moduleinstall.md)。

### 常见场景

1、拆分HSP后需要跨模块使用HSP的资源

可通过[application.createModuleContext](../doccenter-references/api/js-apis-app-ability-application.md#applicationcreatemodulecontext)()方法创建目标HSP模块的上下文，并通过[ResourceManager](../doccenter-references/api/js-apis-resource-manager.md#resourcemanager)调用资源管理接口访问。

2、用户流量场景触发按需下载

流量场景下调用fetchModules()，返回code等于1时，需等待Wi-Fi连接或调用[moduleInstallManager.showCellularDataConfirmation](../doccenter-references/api/store-moduleinstallmanager.md#moduleinstallmanagershowcellulardataconfirmation)()接口弹出流量提醒弹窗，用户确认后下载。

3、短时间多次触发按需下载

同一个包名fetchModules()短时间内调用多次，下载任务会合并为相同的taskId（仅release包），moduleInstallManager.on()只能同时调用一次，重复调用会报错。

4、模块改造为按需加载后，需要切换为动态import

开发者将工程代码中静态import的模块改造为按需加载后，需在模块按需下载并安装完成后，通过[动态加载](../doccenter-capabilities/arkts-dynamic-import.md)方式引用。

## 能力测试

开发者完成按需加载功能的代码开发后，需进行功能调试。本地调试可使用debug包进行测试；功能调试通过后，再通过AppTest上架测试包，开展邀请测试，以验证完整链路。

### 本地调试

开发者进行本地调试可参考[接入调试功能](../doccenter-capabilities/store-moduleinstall_arkts.md#接入调试功能)，调试步骤总结如下：

1、基础包和按需加载包使用同一个调试证书进行打包签名，且版本号一致；

2、安装应用非按需加载的HAP和HSP包，应用安装成功并打开后才会创建所需的沙箱路径；

3、创建应用沙箱下/data/storage/el2/base/cache/moduleinstall/<ModuleName>目录，创建方法可参考[命令行方式访问应用沙箱](../doccenter-deveco-studio/ide-device-file-explorer.md#section48216711204)，将按需加载HSP上传至对应模块目录下，创建的目录和文件必须要有读写权限，如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/E6uCmEUtQ5G9lj45N08GNg/zh-cn_image_0000002811184896.png?HW-CC-KV=V1&HW-CC-Date=20261218T233533Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D80DE1967C8C8631F0C9D7DCCF44B0972B9B21DE7411762F1FB635D47D23D41)

4、触发应用中按需加载HSP相关功能，安装成功后系统会删除/data/storage/el2/base/cache/moduleinstall/<ModuleName>目录下上传的HSP，随后验证按需加载功能是否正常执行。

### 上架测试（邀请测试）

推荐使用AppTest进行邀请测试，可测试下载到安装全流程，请参考[AppTest邀请测试](../doccenter-submission/agc-help-apptest-invite-test-0000002258071220.md)。

## 常见问题

### 按需加载后重启设备，模块是否需要再次执行按需加载

不需要。完成按需模块的下载安装后，无需重新发起按需加载请求，动态引入发生在运行时，即应用运行状态下去查找指定模块。

### 按需加载是否支持断点续传

不支持。诸如设备重启等中断任务的场景，按需加载任务会结束，需要再次发起按需加载请求。

### 按需加载是否支持关联依赖模块下载

支持。例如按需加载模块A时，发现模块A依赖了其他未安装的模块B、C，此时会同时发起模块B、C的下载安装。

### 按需加载包是否需单独上传

不需要。按需加载包作为主应用包（.app）的一部分，构建时一并打包上架应用市场，包括基础包和功能包。应用通过代码调用接口从应用市场拉取，下载完成后通过动态import使用。按需加载包不支持单独更新，上架时基础包与扩展功能包的版本必须一致。
