---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-troubleshooting-0004
title: Map Kit地图无法加载显示
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 故障排查 > Map Kit地图无法加载显示
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:56+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a7f90f6b25c51c10a80744059613f58084eb6829c57b0b266541b527eee9bf76
---

## 地图不显示

### 问题现象

使用Map Kit地图服务时，地图不显示，部分场景为仅显示地图logo和控件。部分场景下AuthService返回110002（指纹校验错误）或Map Kit返回1002600003（应用身份校验失败）、1002600004（应用未开通地图服务权限）等错误码。出现1002600003错误时，应用日志报错“The app does not have map permission.”。

### 定位过程

1. 检查是否是使用了[自动签名](../doccenter-deveco-studio/ide-signing-auto.md)。
2. 检查应用是否未[开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)。
3. 检查是否为先[手动签名](../doccenter-deveco-studio/ide-signing-manual.md)，后开通地图服务。
4. 检查项目module.json5文件中配置的client\_id与HarmonyOS 开发者中心网站应用的Client ID（应用->OAuth 2.0客户端ID->Client ID）是否一致，检查是否配置公钥指纹。（仅HarmonyOS 5.0.2(14)及以前版本需检查）
5. 检查设备网络是否正常。
6. 检查“地图服务”系统程序的联网权限是否被关闭。进入设置>移动网络>流量管理>应用联网，点击右上角四个点选择显示系统程序，找到“地图服务”，查看联网权限是否开启。
7. 若出现110002错误码，检查证书指纹是否添加在当前使用的应用名下。若此前仅在旧应用名下添加指纹，需在当前应用名下重新添加。
8. 若应用日志报错“The app does not have map permission.”（[1002600003 应用身份校验失败](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)），检查配置自动签名时是否重复配置，导致HarmonyOS 开发者中心上的调试证书和本地使用的调试证书不匹配。

### 分析结论

1. DevEco Studio默认使用的自动签名，不支持地图服务，需开通地图服务。
2. 项目虽然使用了手动签名，但应用未开通地图服务。
3. 项目先使用了未开通地图服务的证书和profile进行手动签名，开通地图服务后，未重新生成证书和profile文件，重新手动签名。
4. 如果是HarmonyOS 5.0.2(14)及以前版本，可能存在未正确配置module.json5文件中client\_id和公钥指纹情况。
5. 设备无网络或者网络异常，导致地图初始化超时。
6. “地图服务”系统程序的联网权限被关闭或被关联限制时，地图无法正常加载显示。
7. 出现110002错误码时，证书指纹关联未生效，可能是指纹仅添加在旧应用名下而未在当前应用名下添加。
8. 配置自动签名时重复配置，导致HarmonyOS 开发者中心上的调试证书和本地使用的调试证书不匹配，应用身份校验失败，地图报“The app does not have map permission.”权限错误。

### 修改建议

1. 在HarmonyOS 开发者中心网站[开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)，生成证书和profile文件，进行[手动签名](../doccenter-deveco-studio/ide-signing-manual.md)。从DevEco Studio 6.0.0 Beta5版本开始，支持在DevEco Studio中开通地图服务，开通后可以使用自动签名调试地图，参见[开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)中的方式二。
2. 如果项目前期使用手动签名但未开通地图服务，需在HarmonyOS 开发者中心网站开通地图服务后重新生成证书和profile文件，重新进行[手动签名](../doccenter-deveco-studio/ide-signing-manual.md)。
3. 如果是HarmonyOS 5.0.2(14)及以前版本，需正确配置module.json5文件中client\_id（参见配置Client ID）和配置公钥指纹。开通地图服务后，需等待24小时后生效（HarmonyOS 5.0.2(14)及以前版本）。
4. 保证设备有网络并且网络稳定。
5. 若“地图服务”系统程序的联网权限被关闭，进入设置>移动网络>流量管理>应用联网，点击右上角四个点选择显示系统程序，找到“地图服务”，开启其联网权限。
6. 若出现110002错误码，登录HarmonyOS 开发者中心，进入当前应用的项目设置 > 常规 > 应用信息，确认当前应用名下已添加SHA256指纹。若该指纹此前仅添加在旧应用名下，需在当前应用名下重新添加。若出现1002600004错误码，确认Map Kit已在当前应用名下开通，开通后最多需要等待24小时生效。
7. 若自动签名证书不匹配导致地图报“The app does not have map permission.”权限错误，可通过以下两种方式处理：方案一：将本地已生成的csr签名文件通过HarmonyOS 开发者中心生成新的调试证书，然后通过新的调试证书生成新的公钥指纹。自动签名生成的csr签名文件默认保存在本地用户目录下（路径中包含用户名）。在HarmonyOS 开发者中心上新增证书，选中上述csr文件并生成新的调试证书，然后添加公钥指纹，选中刚才生成的调试证书即可。方案二：将本地配置的自动签名证书和HarmonyOS 开发者中心上的调试证书全部删除，重新生成新的自动签名。将build-profile.json5文件下的signingConfigs参数删除，将config文件夹下所有内容删除，将HarmonyOS 开发者中心上自动签名生成的调试证书删除，然后生成新的自动签名，调试证书会被同步创建，最后用新生成的调试证书生成新的公钥指纹即可。配置完成后，由于鉴权缓存的存在，地图可能仍无法立即显示，此时须清除缓存或将设备系统时间往后调整1天，才能立刻显示地图。

## 地图服务使用报错

### 问题现象

1. 调用地图组件时，使用报错，地图无法显示。
2. 在使用site地点搜索API时，没有返回结果且日志中也没有错误信息。

### 定位过程

1. 检查设备网络状态。
2. 检查是否在HarmonyOS 开发者中心上提前开通了地图服务，并确保在申请Profile文件之前已开启地图服务。开通地图服务后最多需要等待24小时才能生效，可通过临时调整系统时间进行验证。
3. 确认应用是否在真实设备上运行。
4. 是否未更新手动签名中的证书。
5. 是否开启了"useNormalizedOHMUrl": true配置。
6. 是否开启获取定位权限：ohos.permission.LOCATION，ohos.permission.APPROXIMATELY\_LOCATION。
7. 参考[1002600003](../harmonyos-references/errorcode-map.md#section1002600003-应用身份校验失败)完成应用身份校验。

### 分析结论

1. 地图白屏不显示，是因为缺少权限。使用地图服务需要在HarmonyOS 开发者中心后台配置地图服务，且需要手动签名。参考链接：a. [开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)。b. [手动配置签名信息](../doccenter-deveco-studio/ide-signing-manual.md)。
2. 使用site地点搜索服务，此服务使用时也需要开通地图服务，并进行手动签名。步骤可参考分析结论1。

### 修改建议

1. 在HarmonyOS 开发者中心后台[开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)。
2. [手动配置签名信息](../doccenter-deveco-studio/ide-signing-manual.md)。
3. [配置clientID](../harmonyos-guides/health-configuration-client-id.md)。
