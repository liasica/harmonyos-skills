---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/signature-service-troubleshooting-0001
title: 自动签名报错问题定位
breadcrumb: FAQ > DevEco Studio > 签名服务 > 故障排查 > 自动签名报错问题定位
category: harmonyos-faqs
scraped_at: 2026-12-17T09:27:51+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:25147c7ae23f131b9837f3462e0f8fbd66cd8dbbf7af942a363a13499b3faf37
---

## 签名配置名称超长或含特殊字符

### 问题现象

签名报错提示如下：

```txt
  The signing config name must be less than or equal to 64 characters, and can contain only letters and digits.
```

### 定位过程

检查signingConfigs的name字段是否超过了64个字符，是否存在特殊字符。

### 分析结论

签名配置名称不能超过64个字符的限制，并且字符串内只能包含字母和数字。

### 修改建议

签名配置名称不能超过64个字符的限制，并且字符串内只能包含字母和数字，根据该规则修改build-profile.json文件中signingConfigs的name字段。

## 签名文件使用错误或过期

### 问题现象

签名报错提示如下：

```txt
  > hvigor ERROR: Failed :sdk_sample:default@SignModuleRemoteHsp...
  > hvigor ERROR: Unsupported state or unable to authenticate data
          Detail: signing failed. Reconfigure the signature or clear the c:\XXX\.ohos config folder and perform signing again.
          at D:\XXX\XXX\XXX\build-profile.json5
  > hvigor ERROR: BUILD FAILED in 3 s 527 ms
```

### 定位过程

检查签名所用文件是否正确。

### 分析结论

签名文件使用错误或文件过期，导致自动签名失败。

### 修改建议

项目根目录build-profile.json5里的signingConfigs配置信息全部删除，重新打开Project Structure配置自动签名。

## 自动化签名次数超限

### 问题现象

使用自动化签名功能对HarmonyOS进行签名时，提示“Provision number exceeds limit”信息，报错信息如下：

```txt
   Provision number exceeds limit.please click Help > Contact Support for assistance FAQ
```

### 定位过程

检查自动化签名功能使用次数30天内是否超过3000次。

### 分析结论

HarmonyOS开发者中心平台对自动化签名使用次数有限制，同一个开发者帐号，在最近30天使用自动化签名功能使用次数不能超过3000次。

### 修改建议

* 方案一：建议相同BundleName的应用，如果设备无变化，请使用同一套签名文件信息，不要反复进行重签名操作。
* 方案二：更换其它开发者帐号进行登录，然后进行签名。
* 方案三：HarmonyOS开发者中心平台限制同一个帐号，在近30天使用自动化签名的次数不能超过3000次。因此，可以等待一段时间后，重新使用该帐号进行签名。

## material文件损坏导致签名失败

### 问题现象

签名时在DevEco Studio的build-profile.json5文件中无法生成签名信息或出现如下报错。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/VBt3zRiBSaGARcrHbwbCqQ/zh-cn_image_0000002837980761.png?HW-CC-KV=V1&HW-CC-Date=20261217T012751Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8CDBAB9DB52C497880F3E53EBF516BBD8BB927EAEBF2A6420DA14DE14EE10B0 "单击放大")

### 定位过程

签名文件确认无误的话，可能是material文件损坏导致。

### 分析结论

material文件损坏导致自动签名报错。

### 修改建议

material文件损坏，删除签名文件所在地的material文件后重新签名，若还是不行则删除material文件和签名文件后重新签名，项目根目录build-profile.json5里的signingConfigs中查看.ohos下的config文件存放位置。

## 账号未实名或网络代理问题

### 问题现象

签名报错提示，报错信息如下：

```txt
  Failed to query agreement signing records. The unverified user need to sign the agreement before using automatic signing.
```

### 定位过程

检查开发者账号有无实名，检查是否有外网权限，检查DevEco Studio设置中的HTTP代理是否为自动检测代理设置。

### 分析结论

报错根因是自动签名在生成签名证书时，需要与HarmonyOS开发者中心平台进行数据交换，此时会对登录的账号进行数据校验和处理。当发现账号未实名认证、或者其他请求HarmonyOS开发者中心平台数据失败的情况、以及HTTP代理未正确配置的情况都会导致这个报错。

### 修改建议

* 账号未实名认证：

  如报错所示，当前登录的华为开发者账号需要实名认证才能在HarmonyOS开发者中心平台中创建项目获取签名证书。[实名认证](../app/hdc-verification-introduction-0000002752607793.md)建议使用人脸认证、银行卡认证。
* 网络环境无法下载p7b证书（无外网权限）：

  自动签名就是手动签名的自动化。手动签名在下载p7b证书的步骤，需要用到外网权限，同理自动签名也需要。所以如果在确认账号已实名认证的签名前提下，通过手动在HarmonyOS开发者中心平台上验证是否能够下载p7b来排查是否为外网权限问题。
* DevEco Studio设置中的HTTP代理选择的是自动检测代理设置：

  需设置为无代理模式或手工配置代理模式。

## 本地PC时间与北京时间不一致

### 问题现象

签名报时间戳问题，报错信息如下：

```txt
  The signature does not take effect or has expired. It may be the current system time is inaccurate, please calibrate the system time and sign again.
```

### 定位过程

检查本地pc和北京时间是否一致。

### 分析结论

由于本地pc和服务器时间不一致，导致签名失败。

### 修改建议

出现该报错是由于pc的系统时间与北京时间不一致。请将pc的系统时间与北京时间调整为一致，然后重新签名。步骤如下：

1. 关闭自动签名弹窗；
2. 右键点击电脑右下角时间，选择（调整日期、时间）；

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/o4c5cq8VTZauqpNC7lRXmw/zh-cn_image_0000002837980815.png?HW-CC-KV=V1&HW-CC-Date=20261217T012751Z&HW-CC-Expire=31536000000&HW-CC-Sign=A164FEFCE5E1632E3B3584F6011C9C71FE97B1F3EBD1C4D5EAB6D741E8B2CA56 "单击放大")
3. 点击立即同步；

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/97b_oV8iR06WKMN3JbGtog/zh-cn_image_0000002837900827.png?HW-CC-KV=V1&HW-CC-Date=20261217T012751Z&HW-CC-Expire=31536000000&HW-CC-Sign=280B4E8DA2586D591763D939352994BD01C99E1177601029DEE618220CF3A2B2 "单击放大")
4. 同步完成后会有√。此操作需要电脑联网。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/YbotqnvaTXaPrhoqR7IBpw/zh-cn_image_0000002837980825.png?HW-CC-KV=V1&HW-CC-Date=20261217T012751Z&HW-CC-Expire=31536000000&HW-CC-Sign=A6D230EB2B385E0523ED41967EABCDC3A5D85B2BCC0EE523ECC30CCD2FC81777)
5. 重新自动签名即可。
6. 使用Mac电脑开发时，如果以上方法仍未解决问题，需关闭自动同步时间，手动修改系统时间与北京时间一致，精确到秒。
7. 如果重置时间后仍不能正确签名，有可能是因为VPN把系统时间覆盖了。请检查是否打开或打开过VPN。若有，请重置一下VPN或把VPN的节点设置到国内IP。

## 签名文件或调试证书达到上限

### 问题现象

签名文件达到上限，报错信息如下：

```txt
  The number of certificates has reached the limit. Delete some certificates and try again. Certificate Number Exceeds Limit.
```

### 定位过程

检查工程级build-profile.json5文件中的signingConfigs下的material字段中存放的自动签名文件；检查HarmonyOS开发者中心平台上的调试证书是否达到了数量上限。

### 分析结论

当前存放在.ohos/config文件下的自动签名达到了签名上限；或者是HarmonyOS开发者中心平台上的调试证书数量达到了上限。

### 修改建议

将.ohos下的config文件夹整个删除后，重新签名；若还是报错，就尝试删除一个HarmonyOS开发者中心平台上的调试证书。

## 缺少jdk环境导致无法生成密钥

### 问题现象

自动签名失败，无法生成密钥：Error occurred while generating the key. Unable to generate the key.

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/msYEIr2IQy-kmLkKz5Q28w/zh-cn_image_0000002809740960.png?HW-CC-KV=V1&HW-CC-Date=20261217T012751Z&HW-CC-Expire=31536000000&HW-CC-Sign=584152BFBA9B3B4EEE61B10D7394E3E6AB9E42A0811B69FD33395B890299A009 "单击放大")

### 定位过程

检查本地是否配置jdk环境。

### 分析结论

由于本地缺少jdk环境，导致签名失败。

### 修改建议

在本地安装jdk，配置java环境，即可自动签名。

## signingConfigs与products配置不匹配

### 问题现象

签名报时间戳问题，且已经设置了时间同步，但多个项目中存在某一项目无法自动签名，报错信息如下：

```txt
   The signature does not take effect or has expired. It may be the current system time is inaccurate, please calibrate the system time and sign again.
```

### 定位过程

检查build-profile.json5配置。

### 分析结论

signingConfigs.name与products.signingConfig不匹配。

### 修改建议

signingConfigs.name与products.signingConfig匹配，同时检查文件路径是否含特殊字符或空格。

## 签名工具无法查询到调试设备udid

### 问题现象

签名报错，报错信息如下：

```txt
Unable to create a configuration file due to a missing device. Please ensure the AGC device has a UDID or connect a device. Skip this step if you are installing a HAP on the emulator.
```

### 定位过程

检查IDE是否[识别调试设备](faqs-app-debugging-3.md)、[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/9249519184596237893)是否可以查询到设备信息。

### 分析结论

当前报错代表签名工具无法通过hdc查询到调试设备的udid并且在HarmonyOS开发者中心上无法查询到设备信息，有多种可能会导致IDE[无法获取调试设备的udid](faqs-app-debugging-3.md)。

### 修改建议

1. 执行hdc shell bm get --udid，确认下是否能够正确获取设备udid，若获取不到则重新刷设备镜像或更换设备。
2. 确认[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/index.html#/home/9249519184596237893)存在设备信息。

## 签名材料校验失败文件损坏

### 问题现象

签名材料校验失败，报错信息如下：

```txt
> hvigor ERROR: Failed :entry:default@SignHap... 

> hvigor ERROR: 00303242 Configuration Error

Error Message: Signature material verification failed, as: Unsupported state or unable to authenticate data. At file: xxx
```

### 定位过程

参考错误码：[00303242 签名材料校验失败](../harmonyos-guides/ide-hvigor-errorcode-00303-1.md#section1728115150102)，检查对应文件位置签名材料是否损坏。

### 分析结论

报错签名文件损坏。

### 修改建议

删除build-profile.json5中签名信息，点击File > Project Structure > Project > Signing Configs重新签名。

## 缺失相应版本依赖包无法签名

### 问题现象

签名报错找不到压缩文件，报错信息如下：

```txt
> hvigor ERROR: Failed :MessageCenter:default@SignModuleRemoteHsp...

> hvigor ERROR: Tools execution failed.

xx-xx xx:xx:xx ERROR - hap-sign-tool: error: read zip file failed
```

### 定位过程

配置[hvigor-config.json5文件](../harmonyos-guides/ide-hvigor-set-options.md)，开启[日志debug](../harmonyos-guides/ide-hvigor-set-options.md#section85176471028)和[堆栈stacktrace信息](../harmonyos-guides/ide-hvigor-set-options.md#section76575554217)，获取日志如下：

```txt
> hvigor Finished :EF_WebView:default@PackageSharedHar... after 741 ms

> hvigor DEBUG MessageCenter:Signhos_hap 12-17 14:46:44 INFO  - Start sign-app

> hvigor DEBUG MessageCenter:Signhos_hap 12-17 14:46:45 INFO  - certificate in profile: xxxx

> hvigor DEBUG MessageCenter:Signhos_hap 12-17 14:46:45 INFO  - sign-app failed

> hvigor DEBUG MessageCenter:Signhos_hap ERROR: command = java -jar /Applications/DevEco-Studio.app/Contents/sdk/default/openharmony/toolchains/lib/hap-sign-tool.jar sign-app -mode localSign -keystoreFile xxx.p12 -keystorePwd *** -keyAlias xxx -keyPwd *** -signAlg SHA256withECDSA -profileFile xxx.p7b -appCertFile xxx.cer -inFile /xxx/build/cache/default/integrated_hsp/@xxx+xxx@1.3.6/@xxx
+xxx.hsp -outFile /xxx/build/cache/default/remote_hsp/@xxx+xxx@1.3.6/@xxx+xxx-signed.hsp
```

根据-inFile /xxx/build/cache/default/integrated\_hsp/@xxx+xxx@1.3.6/@xxx +xxx.hsp查看对应文件夹，确认缺失@xxx+xxx@1.3.6，存在@xxx+xxx@1.4.2。

### 分析结论

缺失相应版本的依赖包，无法签名。

### 修改建议

配置工程级oh-package.json5的[overrides](../doccenter-deveco-studio/ide-oh-package-json5.md#section13977152601510)字段，将版本设置为已有版本。

## 编译产物未正确配置signingConfig

### 问题现象

运行安装报错，无签名文件，报错信息如下：

```txt
Install Failed: error: failed to install bundle.
code:9568320
error: no signature file.
```

### 定位过程

参考错误码：[9568320 签名文件不存在](../doccenter-capabilities/bm-tool.md#section9568320-签名文件不存在)，检查工程级build-profile.json5是否正确配置签名。

### 分析结论

工程级build-profile.json5的products字段内，相应编译产物未正确配置signingConfig。

### 修改建议

工程级build-profile.json5中，[products](../harmonyos-guides/ide-hvigor-build-profile-app.md#section45865492619)相应产物添加signingConfig配置，并与[signingConfigs](../harmonyos-guides/ide-hvigor-build-profile-app.md#section153288223224)关联。

## storePassword或keyPassword长度为偶数

### 问题现象

签名报错提示storePassword或keyPassword字段长度为偶数，报错信息如下：

```txt
> hvigor ERROR: Failed :entry:default@SignHap...

> hvigor ERROR: 00303117 Configuration Error

Error Message: The length of the storePassword or keyPassword field in the signature configuration is an even number. At file: xxx
```

### 定位过程

参考错误码：[00303117 签名材料中的storePassword或keyPassword字段的值长度为偶数](../harmonyos-guides/ide-hvigor-errorcode-00303-1.md#section393031612415)，检查build-profile.json5文件中签名配置的storePassword或keyPassword字段值长度是否为偶数。

### 分析结论

签名配置中storePassword或keyPassword字段的值长度为偶数，不符合签名工具要求，导致签名失败。

### 修改建议

清除build-profile.json5文件中的signingConfigs字段，点击File > Project Structure > Project > Signing Configs重新签名。

若自动签名仍报错，可使用[手动签名](../doccenter-deveco-studio/ide-signing-manual.md)方式重新配置签名。

## 命令行批量签名HAP包数量受限

### 问题现象

使用devecocli命令行工具批量签名HAP包时，单次可签名的HAP包数量受限，无法一次性完成大量HAP包的签名。

### 定位过程

检查devecocli signature generate命令的调用次数是否超过HarmonyOS开发者中心自动签名数量限制（30天最多3000次），相同BundleName的HAP是否重复申请签名。

### 分析结论

HarmonyOS开发者中心对自动签名数量存在限制，30天最多3000次。devecocli signature generate命令每次调用均计入该限制次数，批量签名大量HAP包时容易达到上限。

### 修改建议

相同BundleName的HAP只需通过devecocli signature generate命令申请一次签名材料，无需反复生成。申请签名材料后，通过脚本调用hap-sign-tool.jar工具实现批量签名，避免重复消耗自动签名次数。

## HarmonyOS PC上Documents目录写权限被拒导致密钥生成失败

### 问题现象

HarmonyOS PC上DevEco Studio自动签名时无法生成签名文件，报错密钥生成失败。

### 定位过程

分析IDE日志instance.log，日志信息如下：

```txt
[file_util:54] Failed to create the directory:
Os { code: 1, kind: PermissionDenied, message: "Operation not permitted" }
```

自动签名流程需要先在/storage/Users/currentUser/Documents/ohos/config/目录下创建签名材料目录，该操作被系统以EPERM（Operation not permitted）拒绝，导致密钥生成失败。

### 分析结论

HarmonyOS PC上应用沙箱对Documents目录的写权限未授予或被回收，自动签名创建签名材料目录时被系统拒绝，导致密钥生成失败。

### 修改建议

打开HarmonyOS PC的设置＞隐私和安全＞文件和文件夹，配置IDE的可访问路径。

## HBuilderX自动签名报Maximum call stack size exceeded

### 问题现象

Mac电脑上使用HBuilderX进行自动签名配置发布证书时，持续报错，报错信息如下：

```txt
Maximum call stack size exceeded
```

## 问题定位

检查HBuilderX与DevEco Studio的版本组合。该报错在uni-app社区已有反馈，uni-app答复在HBuilderX 4.87版本修复，但根据[开发者社区反馈](https://developer.huawei.com/consumer/cn/forum/topic/0202203811216720039)，4.87版本仍存在该问题。

## 分析结论

HBuilderX的自动签名流程与DevEco Studio的版本冲突不兼容，导致配置发布证书时报Maximum call stack size exceeded。

## 修改建议

HBuilderX 4.x和DevEco Studio 6.0.x的某些版本存在冲突，建议将HBuilderX升级到5.34及以上版本，同时将DevEco Studio升级到最新版本，升级后重新进行自动签名。
