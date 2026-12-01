---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/window-config-m
title: 窗口元数据配置
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口元数据配置
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:26+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:7847152aee92f23244898e4236dcf9c35fe72db279cc7854c39c5f28f10292a6
---

## metadata标签

该标签标识HAP的自定义元信息，标签值为数组类型，包含name、value、resource三个子标签。

**表1** metadata标签说明

| 属性名称 | 含义 | 数据类型 | 是否可缺省 |
| --- | --- | --- | --- |
| name | 标识数据项的名称，取值为长度不超过255字节的字符串。 | 字符串 | 该标签可缺省，缺省值为空。 |
| value | 标识数据项的值，取值为长度不超过255字节的字符串。 | 字符串 | 该标签可缺省，缺省值为空。 |
| resource | 标识了用户自定义数据，取值为长度不超过255字节的字符串，内容为该数据的资源索引，例如配置成$profile:shortcuts\_config，表示指向了/resources/base/profile/shortcuts\_config.json配置文件。 | 字符串 | 该标签可缺省，缺省值为空。 |

下面给出几种metadata标签的使用场景及示例，开发者也可以根据实际需求自定义设置。

1. 使用metadata标签配置主窗口的默认大小和位置（单位为vp）。其中name取值及对应含义如下：

   * name取值为"ohos.ability.window.height"表示主窗口的默认高度，value表示高度大小。
   * name取值为"ohos.ability.window.width"表示主窗口的默认宽度，value表示宽度大小。
   * name取值为"ohos.ability.window.left"表示主窗口默认左边的位置。value表示配置格式，取值：对齐方式 +/- 偏移量。对齐方式包括"center"、"left"和"right"，默认值为"left"；当偏移量为0时可以省略。
   * name取值为"ohos.ability.window.top"表示主窗口顶部的位置。value表示配置格式，取值：对齐方式 +/- 偏移量。对齐方式包括"center"、"top"和"bottom"，默认值为"top"。如果对齐方式和偏移量同时省略，则按照系统默认的层叠规格处理。
2. 使用metadata标签配置[removeStartingWindow](../harmonyos-references/arkts-apis-window-windowstage.md#removestartingwindow14)接口的启用状态。配置项为：name取值"enable.remove.starting.window"，value取值"true"或"false"。"true"表示启用，"false"表示不启用。未配置时，默认为"false"。
3. 使用metadata标签配置主窗口启动时是否以最大化状态显示。配置项为：name为"ohos.ability.window.isMaximize"，value取值为"true"或"false"，取值为"true"表示最大化启动、取值为"false"表示不以最大化状态启动，未配置时默认为"false"。主窗口最大化显示配置存在如下约束与限制：

   * 该配置项仅在PC/2in1设备上生效。
   * 若使用[startOptions](../harmonyos-references/js-apis-app-ability-startoptions.md)的supportWindowModes属性，需要配置FULL\_SCREEN选项，此时使用metadata标签配置主窗口最大化启动生效，否则不生效。
   * 若使用[module.json5](module-configuration-file.md#abilities标签)的supportWindowMode属性，需要配置"fullscreen"选项，此时使用metadata标签配置主窗口最大化启动生效，否则不生效。
   * 主窗口显示设置优先级排序为：全屏显示 > 使用[startOptions](../harmonyos-references/js-apis-app-ability-startoptions.md)接口指定大小和位置 > 使用[setWindowRectAutoSave()](../harmonyos-references/arkts-apis-window-windowstage.md#setwindowrectautosave14)方法开启窗口尺寸记忆 > 使用metadata标签配置最大化 > 使用metadata标签配置大小和位置。全屏显示配置方法包括如下三种：
     1. 使用[startOptions](../harmonyos-references/js-apis-app-ability-startoptions.md)的windowMode属性并将其配置为WINDOW\_MODE\_FULLSCREEN。
     2. 使用[startOptions](../harmonyos-references/js-apis-app-ability-startoptions.md)的supportWindowModes属性，且只配置FULL\_SCREEN选项。
     3. 使用[module.json5](module-configuration-file.md#abilities标签)的supportWindowMode属性，且只配置"fullscreen"选项。
4. 使用metadata配置[自由窗口](window-terminology.md#freeform-window自由窗口)下的可支持窗口模式。配置项为：name为"ohos.ability.window.supportWindowModeInFreeMultiWindow"，value取值为："fullscreen"（表示全屏模式）、"split"（表示分屏模式）、"floating"（表示自由悬浮窗口模式）。value取值为字符串，可以配置多种模式，每个模式之间用逗号分隔开，不区分顺序，不添加空格，例如："fullscreen,split"。仅在支持并处于[自由窗口](window-terminology.md#freeform-window自由窗口)状态的设备上生效；在支持但不处于[自由窗口](window-terminology.md#freeform-window自由窗口)状态的设备及不支持[自由窗口](window-terminology.md#freeform-window自由窗口)状态的设备上配置不生效也不报错。

   自由多窗下的可支持窗口模式可以采用多种方法进行配置，配置优先级为：通过[SetSupportedWindowModes](../harmonyos-references/arkts-apis-window-windowstage.md#setsupportedwindowmodes15)接口配置 > 通过StartAbility配置[StartOptions](../harmonyos-references/js-apis-app-ability-startoptions.md#startoptions)中的SupportWindowMode > 使用metadata配置 > 配置module.json5中[abilities](module-configuration-file.md#abilities标签)标签下的SupportWindowMode属性。

   非自由多窗模式下只能通过配置module.json5中abilities标签下的SupportWindowMode属性配置窗口支持模式，其他配置方式均不生效。
5. 针对搭载HarmonyOS 7.0.0.111及以上版本的设备，新增支持使用metadata配置性能自适应的[简易启动页](launch-page-config.md#配置简易启动页)图标显示开关。配置项为：name取值"enable.optional.starting.window"，value取值"true"或"false"。"true"表示启用，"false"表示不启用。未配置时，默认为"false"。当配置为"true"且应用启动时，如果当前设备性能强，不会显示简易启动页图标，如果当前设备性能弱，则会显示简易启动页图标，避免长时间白屏。

```json5
{
  "module": {
    "abilities": [{
      "metadata": [{
        "name": "ability_metadata",
        "value": "a test demo for ability",
        "resource": "$profile:config_file"
      },
      {
        "name": "ability_metadata_2",
        "value": "a string test",
        "resource": "$profile:config_file"
      },
      {
        "name": "ohos.ability.window.height",
        "value": "987"
      },
      {
        "name": "ohos.ability.window.width",
        "value": "1300"
      },
      {
        "name": "ohos.ability.window.left",
        "value": "right-50"
      },
      {
        "name": "ohos.ability.window.top",
        "value": "center+50"
      },
      {
        "name": "ohos.ability.window.isMaximize",
        "value": "true"
      },
      {
        "name": "enable.remove.starting.window",
        "value": "true"
      },
      {
        "name": "enable.optional.starting.window",
        "value": "true"
      },
      {
        "name": "ohos.ability.window.supportWindowModeInFreeMultiWindow",
        "value": "fullscreen,split,floating",
      }],
    }],

    "extensionAbilities": [{
      "metadata": [{
        "name": "extensionAbility_metadata",
        "value": "a test for extensionAbility",
        "resource": "$profile:config_file"
      },
      {
        "name": "extensionAbility_metadata_2",
        "value": "a string test",
        "resource": "$profile:config_file"
      }],
    }]
  }
}
```
