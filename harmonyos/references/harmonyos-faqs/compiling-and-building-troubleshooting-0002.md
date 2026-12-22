---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/compiling-and-building-troubleshooting-0002
title: HAR构建打包与多环境问题排查与解决
breadcrumb: FAQ > DevEco Studio > 编译构建 > 故障排查 > HAR构建打包与多环境问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:64e32263246aabe0136b64b64091faa2e9c285db87a0357944afc085891ebd6b
---

## 严格模式OHMUrl配置报错

### 问题现象

定义strictMode严格模式后，将useNormalizedOHMUrl设置为true，调用系统方法时会抛出异常。

```json
"buildOption": {
  "strictMode": {
      "useNormalizedOHMUrl": true
  }
}
```

报错信息如下：

```shell
startLivenessDetectCall init
09-07 16:09:30.577 64714-64714 C01201/com.hotm...EventHandler com.hotma...iness.hm I ~EventHandler enter 35_74526985950083
09-07 16:09:30.577 64714-64714 C03900/com.hot...siness.hm/Ace com.hotma...iness.hm I [page_router_manager.cpp(1201)-(100000:100000:scope)] Page router manager is loading page[2]: @bundle:com.huawei.hmsapp.hiai.hsp/interactivelivenessHsp/ets/pages/InteractivelivenessAbilityPage.
09-07 16:09:30.577 64714-64714 C03F00/com.hot...m/ArkCompiler com.hotma...iness.hm I [ecmascript] Get Pkg Name failed
09-07 16:09:30.578 64714-64714 C03F00/com.hot...m/ArkCompiler com.hotma...iness.hm E [ecmascript] Cannot execute ark file '@bundle:com.huawei.hmsapp.hiai.hsp/interactivelivenessHsp/ets/pages/InteractivelivenessAbilityPage.abc' with entry '_GLOBAL::func_main_0'
09-07 16:09:30.578 64714-64714 C03900/com.hot...siness.hm/Ace com.hotma...iness.hm W [jsi_declarative_engine.cpp(1692)-(100000:100000:scope)] page not found! bundleName: com.huawei.hmsapp.hiai.hsp, moduleName: interactivelivenessHsp, url: pages/InteractivelivenessAbilityPage
```

### 定位过程

1. 查看工程里所有的OHMUrl格式需统一。
2. 验证导入文件名大小写及路径配置是否正确。
3. 检查导入三方库名称是否一致。

### 分析结论

在配置文件build-profile.json5中，设置strictMode字段，并将useNormalizedOHMUrl配置为true，主要目的是为了避免因URL处理方式不一致而导致的编译错误或运行时问题，确保应用的稳定性和安全性。

### 修改建议

1. 启用[严格模式](../harmonyos-guides/ide-hvigor-build-profile-app.md#section13181758123312)。
2. 确保导入文件的大小写与路径完全匹配。
3. 检查并调整导入文件的路径和大小写格式，以确保其符合严格模式的要求。

## HAR依赖包未打包问题

### 问题现象

SDK项目中对功能做模块化拆分，如library、har1、har2，library依赖了har1和har2，点击Make Module 'library'发现har1和har2并没有打包进library.har中。

### 定位过程

1. 检查har1、har2模块module.json5文件中的type字段是否为har类型。
2. 检查library模块oh-package.json5文件dependencies字段中是否已添加对har1、har2模块编译产物的依赖。

### 分析结论

模块依赖配置错误，library模块未正确引用har1、har2。

### 修改建议

1. 确认har1、har2模块module.json5文件中的type字段为har类型。
2. 编译构建har1、har2，得到编译产物har1.har和har2.har。在library模块中新建文件夹libs（或其他名称），将编译产物har1.har和har2.har拷贝到libs文件夹中，在library模块中添加依赖指向模块内的两个har文件，编译构建library模块，此时har1和har2会被打包进library.har，可以供其他项目使用。

* 开发工程结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/cCn2UyrTQK-tweuvR_WB5w/zh-cn_image_0000002825487299.png?HW-CC-KV=V1&HW-CC-Date=20261222T021013Z&HW-CC-Expire=31536000000&HW-CC-Sign=3058CF34C5C72A8AFCF8184EBE758E337DDE5D2D62BEF8210F3850E77C4A4751 "单击放大")

* library模块的oh-package.json5：

  在devDependencies中额外加入"har1": "./libs/har1.har"和"har2": "./libs/har2.har"。
* 编译工程结构：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1e/v3/LbcHEBe5QmCe6oJmEYF8aw/zh-cn_image_0000002825487307.png?HW-CC-KV=V1&HW-CC-Date=20261222T021013Z&HW-CC-Expire=31536000000&HW-CC-Sign=34E8737432CFF519BD55B5502386215761B69231686521F8CA902149DD6A88DA "单击放大")

发布HAR包到[ohpm](https://ohpm.openharmony.cn/#/cn/home)仓库，ohpm添加仓库，在oh-package.json5文件中配置依赖的har包，可以直接从仓库中下载安装。发布HAR包[参考指导](../harmonyos-guides/ide-har-publish.md)。

## Linux环境restool无法执行

### 问题现象

系统错误问题导致的编译构建报错，具体表现包括但不限于以下几种场景：

linux环境下使用Command Line Tools打包失败，报错信息提示：xxx/command-line-tools/sdk/default/openharmony/toolchains/restool：cannot execute binary file。

### 定位过程

报错提示restool无法执行，考虑检查文件架构（如x86\_64/arm64）是否与当前系统匹配，执行命令file xxx/command-line-tools/.../restool确认文件架构为x86\_64，而当前系统是基于arm64的。

### 分析结论

文件架构（x86\_64）与当前系统（arm64）不匹配。

### 修改建议

当前底层编译框架不支持Linux arm版本构建，目前暂无支持计划。如需在HarmonyOS PC（MateBook Pro）上开发应用，可使用DevEco Studio，参考[DevEco Studio预览版](https://developer.huawei.com/consumer/cn/activity/developerbeta/deveco-studio-preview)。如在openEuler上搭建编译环境，建议到openEuler社区咨询。

## macOS执行cmake报错-86

### 问题现象

编译构建时报错：Command failed with Unknown system error -86: /xxx/harmony/devecostudio/sdk/M1SDK/openharmony/10/native/build-tools/cmake/bin/cmake -H/xxx/SampleApp/entry/src/main/cpp -B/xxx/entry/.cxx/default/default/arm64-v8a -DOHOS\_ARCH=arm64-v8a -DCMAKE\_LIBRARY\_OUTPUT\_DIRECTORY=/xxx/entry/build/default/intermediates/cmake/default/obj/arm64-v8a -DCMAKE\_BUILD\_TYPE=Debug -DOHOS\_SDK\_NATIVE=/xxx/sdk/M1SDK/openharmony/10/native -DCMAKE\_SYSTEM\_NAME=OHOS -DCMAKE\_OHOS\_ARCH\_ABI=arm64-v8a -DCMAKE\_EXPORT\_COMPILE\_COMMANDS=ON -DCMAKE\_TOOLCHAIN\_FILE=/xxx/sdk/M1SDK/hmscore/4.0.0/native/build/cmake/hmos.toolchain.cmake -GNinja -DCMAKE\_MAKE\_PROGRAM=/xxx/sdk/M1SDK/openharmony/10/native/build-tools/cmake/bin/ninja --no-warn-unused-cli -DHMOS\_SDK\_NATIVE=/xxx/sdk/M1SDK/hmscore/4.0.0/native

### 定位过程

在macOS系统中，当尝试执行一个二进制可执行文件，但该文件的CPU架构与当前电脑的CPU架构不兼容，并且系统没有安装相应的转译器时，macOS内核会拒绝执行，抛出错误。在Node.js的底层，这个错误码被映射为了-86。M1芯片的Mac默认只能执行arm64指令。当它遇到x86\_64架构的cmake时，系统无法识别这些指令，直接阻断了运行，导致捕获到了系统级的-86错误，构建失败。

### 分析结论

Rosetta是macOS系统内置的一个指令集动态转译器，安装Rosetta后，当系统再次尝试运行x86\_64的cmake时，Rosetta会在后台默默地将x86\_64的CPU指令“实时翻译”成M系列芯片能懂的arm64指令。

### 修改建议

通过命令softwareupdate --install rosetta安装Rosetta。

## Docker签名读Java端口失败

### 问题现象

在jenkins的Docker镜像中使用命令打包：hvigorw --mode module -p product=default -p module=RongIMLib@default -p buildMode=release assembleHar --analyze=normal --parallel --incremental --daemon。可以正常打非签名包，但打签名包报错：Remote sign har failed. read java daemon port failed。

### 定位过程

read java daemon port failed说明尝试通过本地端口与Java通信发送签名指令，但是读取端口失败。在干净的Docker镜像中，通常默认不带JDK。在打包签名包时需要调用Java，因此打包失败。

### 分析结论

Docker镜像里面没有安装JDK。

### 修改建议

在Docker镜像里面安装JDK。

## 编译内存不足报页面文件太小

### 问题现象

编译构建时报错：OpenJDK 64-Bit Server VM warning: INFO: os::commit\_memory(0x0000000604800000, 532676608, 0) failed; error='页面文件太小，无法完成操作。'(DOS error/errno=1455)。

### 定位过程

os::commit\_memory(0x0000000604800000, 532676608, 0) failed说明向操作系统申请一块约500MB的内存时，操作系统拒绝分配。

### 分析结论

电脑可用内存不足，导致编译构建失败。

### 修改建议

关闭一些程序释放内存，或者在DevEco Studio菜单栏的Help -> Change Memory Settings下设置分配更多内存。

## CI环境hvigorw命令找不到

### 问题现象

CI环境（如GitLab CI）构建时报错hvigorw: command not found，本地DevEco Studio构建正常。

### 定位过程

CI环境PATH未包含command-line-tools的bin目录，导致hvigorw命令不可用。本地DevEco Studio会自动配置相关环境变量，CI环境需要手动配置。

### 分析结论

CI环境PATH未包含command-line-tools的bin目录。

### 修改建议

在CI配置中添加command-line-tools的bin目录到PATH：

```yaml
# .gitlab-ci.yml
variables:
  CMDLINE_TOOLS: "/opt/command-line-tools"
before_script:
  - export PATH=${CMDLINE_TOOLS}/command-line-tools/bin:$PATH
  - export DEVECO_SDK_HOME=${CMDLINE_TOOLS}/sdk
  - hvigorw -v
```

使用command-line-tools自带的hvigorw会自动设置SDK路径；若使用DevEco Studio内的hvigorw.js，则必须手动设置DEVECO\_SDK\_HOME环境变量。

## CI环境构建签名包报错

### 问题现象

CI环境构建签名包时报错SIGNATURE\_ERROR，可能出现parseAlgParameters failed、generate SignerBlock failed或ENOENT: no such file or directory等错误信息，本地DevEco Studio构建正常。

### 定位过程

CI环境JDK版本与本地DevEco Studio预置JDK不一致，或签名配置中使用了相对路径导致CI环境找不到签名文件。本地DevEco Studio使用预置JDK并自动管理签名配置，CI环境需要显式配置。

### 分析结论

CI环境JDK版本不匹配或签名配置路径不正确。

### 修改建议

强制使用DevEco预置JDK，并在build-profile.json5中使用绝对路径配置签名文件，敏感凭据（如密码）建议通过CI/CD环境变量注入，避免明文存储：

```shell
export JAVA_HOME=/opt/command-line-tools/openjdk
```

```json
"signingConfigs": [{
  "name": "release",
  "type": "HarmonyOS",
  "material": {
    "storeFile": "/ci/certs/release.p12",
    "storePassword": "${STORE_PASSWORD}",
    "keyAlias": "releaseKey",
    "keyPassword": "${KEY_PASSWORD}",
    "signAlg": "SHA256withECDSA",
    "profile": "/ci/certs/release.p7b",
    "certpath": "/ci/certs/release.cer"
  }
}]
```

本地开发可以使用IDE自动签名，CI环境必须显式配置签名文件路径。

## Release包NAPI符号找不到

### 问题现象

Release包安装到真机后启动崩溃，崩溃栈显示某个NAPI模块的导出符号（如napi\_register\_module\_v1）找不到，本地Debug模式运行正常。

### 定位过程

Release模式默认strip掉.so符号表，导致NAPI模块的导出符号被剥离。可通过以下命令检查构建产物中.so是否保留NAPI必需的导出符号：

```shell
llvm-nm --defined-only libmymodule.so | grep napi_register
```

### 分析结论

Release模式默认strip掉.so符号表，导致NAPI模块的napi\_register\_module\_v1等导出符号被剥离；或CMake编译参数差异导致ABI不兼容。

### 修改建议

在build-profile.json5中关闭strip以保留符号表：

```json
{
  "buildOptionSet": [{
    "name": "release",
    "nativeLib": {
      "debugSymbol": {
        "strip": false
      }
    }
  }]
}
```

关闭strip后包体可能稍大，但可以快速验证问题是否解决。

## DEVECO\_SDK\_HOME配置错误

### 问题现象

构建时报错，日志中出现Invalid value.\*DEVECO\_SDK\_HOME关键字。该问题在本地DevEco Studio或CI环境构建时均可能出现。

### 定位过程

DEVECO\_SDK\_HOME环境变量指向了OpenHarmony SDK、路径无效或未配置。

### 分析结论

DEVECO\_SDK\_HOME环境变量配置错误，未指向正确的HarmonyOS SDK路径。

### 修改建议

设置正确的DEVECO\_SDK\_HOME路径，确保指向HarmonyOS SDK而非OpenHarmony SDK：

```shell
export DEVECO_SDK_HOME="/path/to/HarmonyOS/Sdk"
```

## Hvigor守护进程启动失败

### 问题现象

构建时报错，日志中出现Create hvigor server failed、daemon is closed或Unsupported modelVersion等关键字。该问题在本地DevEco Studio预览或CI环境构建时均可能出现。

### 定位过程

Hvigor守护进程或缓存异常导致构建失败。可执行hvigorw.bat --status（Windows）或hvigorw --status（macOS/Linux）获取底层报错信息，若出现daemon failed to listen on the port及No available port was found in the specified range，说明daemon的固定端口范围（默认45000-45099）内无可用端口，daemon无法启动监听。

### 分析结论

Hvigor守护进程或缓存损坏，或daemon固定端口范围（默认45000-45099）内端口被占用或系统限制导致端口无法绑定，守护进程无法启动。

### 修改建议

清理Hvigor缓存并禁用守护进程：

```shell
rm -rf .hvigor
hvigorw clean
hvigorw assembleHap --no-daemon
```

CI环境建议禁用daemon以避免守护进程相关问题。

若清理缓存后仍报端口相关错误，可修改daemon端口范围。在DevEco Studio安装目录下的tools/hvigor/hvigor/src/base/daemon/const/daemon-const.js文件中，将默认端口范围45000-45099修改为其他可用范围（如55000-55099），修改后重新构建即可。

## ohpm依赖安装失败

### 问题现象

CI环境构建时ohpm依赖安装失败，日志中出现ohpm ERROR: Install failed、NOTFOUND或fetching meta info timeout等关键字。

### 定位过程

网络不通、私仓配置错误或缓存损坏导致ohpm依赖安装失败。

### 分析结论

ohpm依赖安装失败，原因包括网络不通、私仓配置错误或缓存损坏。

### 修改建议

清理ohpm缓存并重新安装：

```shell
rm -rf oh_modules oh-package-lock.json5
ohpm install
```

若使用内网私仓，需检查.ohpmrc文件中的仓库配置是否正确。

## ScriptKind不匹配构建报错

### 问题现象

CI环境构建时报错，日志中出现Script kind should match provided ScriptKind或Cannot read properties of undefined等关键字。

### 定位过程

hvigorfile.ts中system字段与module.json5的type不匹配，或Hvigor版本与插件版本不兼容。

### 分析结论

Hvigor版本或插件不匹配。

### 修改建议

检查hvigorfile.ts中system字段是否与module.json5的type匹配（entry/feature对应hapTasks，shared对应hspTasks，har对应harTasks），清理缓存并重新安装依赖：

```shell
rm -rf .hvigor node_modules
ohpm install
```

## SDK管理模式改变报错

### 问题现象

真机运行时报错：hvigor ERROR: Cause: The SDK management mode has changed.。

### 定位过程

DevEco Studio的设置页面中仅配置了OpenHarmony SDK，未配置HarmonyOS SDK，导致应用构建时无法识别到HarmonyOS SDK，SDK管理模式不匹配从而报错。

### 分析结论

IDE设置页面缺少HarmonyOS SDK配置，仅有OpenHarmony SDK，SDK管理模式不匹配导致构建报错。

### 修改建议

卸载并重新安装DevEco Studio，重新安装后在设置页面中确保正确配置HarmonyOS SDK。

## 如何解决编译构建时间过长问题

### 问题现象

应用的代码涉及多个common模块和feature模块，clean之后，编译构建需要耗时半小时左右，编译构建时间过长。

场景示例：HAP+20个HSP混合打包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/vSCx0VGHTxuul6NEU-UtwA/zh-cn_image_0000002825491067.png?HW-CC-KV=V1&HW-CC-Date=20261222T021013Z&HW-CC-Expire=31536000000&HW-CC-Sign=67B074B35E6682AF9493487FBACEFD83772C36F5354B3A2508EFD6068792D1F9 "单击放大")

### 定位过程

分析代码，发现应用使用了过多的HSP包。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/sDcuX3YITz-mw9xC3SLU3A/zh-cn_image_0000002797131092.png?HW-CC-KV=V1&HW-CC-Date=20261222T021013Z&HW-CC-Expire=31536000000&HW-CC-Sign=6186942E4BA5CF2B2210A68100CF62B4D8E722B6AAF0B510962C65E4444C9C3A "单击放大")

### 分析结论

应用使用了大量的HSP，在编译构建过程中，应用会将依赖的HSP都安装一遍，会增加编译构建的耗时。

### 修改建议

建议将当前系统架构中大量使用的HSP升级改造为HAR，可有效提升内存收益和性能收益。对于单窗口应用的APP工程而言，其仅包含一个Entry类型的HAP，那么划分的模块如果没有按需加载的需求，则建议业务组件和公共组件采用HAR的打包方式，最终构建应用HAP包时，这些被依赖的HAR，最终都会被编译进HAP包中。

设计成HAR包有如下好处：

1. 全部编译进HAP，无额外的HSP，节省HSP的安装和加载成本。
2. HAR在编译进HAP时，可以利用ArkTS的语言特性和编译器功能，做类型推断和编译优化。
