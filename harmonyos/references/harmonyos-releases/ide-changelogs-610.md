---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-releases/ide-changelogs-610
title: 变更说明
breadcrumb: 版本说明 > 更多版本 > 6.1.0(23) > DevEco Studio > 变更说明
category: harmonyos-releases
scraped_at: 2026-12-01T17:17:59+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:8c398db5b1c1fa7839a7acefb15bb830b870c0370cc9441f1181b3f22be85e8b
---

## DevEco Studio 6.1.0 Release引入的变更

### 编辑器新版本暂不支持C API兼容性告警的Quick Fix功能

从DevEco Studio 6.1.0 Release（6.1.0.850）版本开始，DevEco Studio编辑器不再支持Quick Fix自动快速修复C API兼容性告警。

**变更影响**

如用户编写如下代码：

工程级build-profile.json5配置为："compatibleSdkVersion": "5.1.1(19)",

同时，用户使用API 20的接口。

```screen
#include <ohaudio/native_audio_stream_manager.h>

void test()
{
    OH_AudioStreamManager_IsFastPlaybackSupported(nullptr, nullptr, AUDIOSTREAM_USAGE_UNKNOWN);
}
```

此时，老版本存在C API兼容性告警和使用APIAVAILABLE的Quick Fix能力。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/WGsCx3jxT1WJ6slIMyveyg/zh-cn_image_0000002603735633.png?HW-CC-KV=V1&HW-CC-Date=20261201T091759Z&HW-CC-Expire=31536000000&HW-CC-Sign=2BD560415C91C47939417CFED631B1672CE52BCEA6103C817D4F377BD801A794)

新版本保留C API告警，去掉自动修改代码的Quick Fix功能，并新增指导文档跳转链接。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/Kb0u3nq5SVyaU8ljbQI1OQ/zh-cn_image_0000002603737439.png?HW-CC-KV=V1&HW-CC-Date=20261201T091759Z&HW-CC-Expire=31536000000&HW-CC-Sign=B5FAD126A3F1F3DFB41C1DB98905BD932907C2F3827474329CCCDC67D00C2297)

**适配指导**

参考[CAPI兼容性保护高阶用法](c-api-compatibility-warning.md)手动进行告警修复。

### Hvigor新版本修改为不支持自动传递compatibleSdkVersion参数给编译器

从DevEco Studio 6.1.0 Release（6.1.0.850）版本开始，DevEco Studio不自动将compatibleSdkVersion参数以"arguments": "-DOHOS\_COMPATIBLE\_SDK\_VERSION=x.x.x"形式传递给Cmake编译器，默认不开启弱引用功能 。

**变更影响**

**注意** 

在DevEco Studio版本：6.1.0.830（API 23 Release）上使用了C API兼容性保护，如果在高版本需要继续使用，必须参考[CAPI兼容性保护高阶用法](c-api-compatibility-warning.md)的步骤重新配置。

**适配指导**

参考[CAPI兼容性保护高阶用法](c-api-compatibility-warning.md)步骤重新配置。
