---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-input-1
title: 大写字母键无效
breadcrumb: FAQ > 系统开发 > 基础功能 > 多模输入（Input） > 大写字母键无效
category: harmonyos-faqs
scraped_at: 2026-12-26T07:54:44+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:cd01b240bf9b680df2504b812a130bc4b031c7b68444a325f08a3320a621f820
---

## 问题现象

按下外接键盘CapsLock键，输入字母不是大写而是小写。

## 背景知识

* [多设备交互](../doccenter-multi-device/bpta-multi-interaction.md)：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e1/v3/c2AVMaF0QoWUxhCbxKXnfQ/zh-cn_image_0000002628614390.png?HW-CC-KV=V1&HW-CC-Date=20261225T235443Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE79803D0901EFE0B67C2806D4EEFBDF03C39064368F8CC393F7A73A2CD280E8 "单击放大")

  + [inputDevice.setFunctionKeyEnabled](../harmonyos-references/js-apis-inputdevice.md#inputdevicesetfunctionkeyenabled15)：设置功能键（如：CapsLock键）使能状态。使用Promise异步回调。

## 问题定位

根据Hilog日志定位，查看日志关键字CapsLockState，日志CapsLockState为false，判断应用未使能CapsLock键。

```shell
A000FF/i.hmos.inputmethod:inputMethod/HMKeyboard_HardwareInputManager: onInputStart. check result currentCapsLockState: false, this.subType?.id: InputEnLowerService
```

## 分析结论

应用未使能CapsLock键。

## 修改建议

参考以下代码使能CapsLock键：

```ts
import { inputDevice } from '@kit.InputKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct SetKeyEnabled {
  aboutToAppear() {
    try {
      inputDevice.setFunctionKeyEnabled(inputDevice.FunctionKey.CAPS_LOCK, true).then(() => {
        console.info(`Set capslock state success`);
      }).catch((error: BusinessError) => {
        console.error(`Set capslock state failed`, error);
      });
    } catch (error) {
      console.error(`Set capslock enable error`);
    }
  }

  build() {
    Row() {
      TextInput()
    }
    .height('100%')
    .width('100%')
    .padding(16);
  }
}
```
