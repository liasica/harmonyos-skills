---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/pipwindow-overview
title: 画中画开发概述
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口类型 > 画中画开发指导 > 画中画开发概述
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:23+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:a8fa025c3b6e7cf09f230f55b76c8ca9344fbbf06dc630af16daad2568a76ab7
---

## 场景介绍

应用在视频播放、视频会议、视频通话等场景下，可以使用画中画能力将视频内容以小窗（画中画）模式呈现。切换为小窗（画中画）模式后，用户可以进行其他界面操作，提升使用体验。

画中画的常见使用场景有以下几种：

* 视频播放。
* 视频通话。
* 视频会议。
* 直播。

系统提供以下三种画中画功能的开发方式：

* [使用XComponent实现画中画功能开发](pipwindow-xcomponent.md)：适用于应用通过[Navigation](../harmonyos-references/ts-basic-components-navigation.md)管理页面或Ability单页面情况下使用画中画的场景，这种实现方式无需应用管理页面。
* [使用typeNode实现画中画功能开发](pipwindow-typenode.md)：适用于所有场景，这种实现方式灵活性高，需要应用自行管理页面，推荐通过该方式使用画中画功能。
* [使用NDK接口实现画中画功能开发](pipwindow-native.md)：适用于依赖NDK接口开发的应用，需要应用自行管理页面。

## 约束与限制

* 基于安全考虑，应用处于后台时不允许通过startPiP启动画中画。针对应用返回后台时需要启动画中画的场景，建议使用setAutoStartEnabled(true)实现自动启动。

## 接口说明

以下是画中画功能的常用ArkTS接口，更多接口及使用参考[@ohos.PiPWindow (画中画窗口)](../harmonyos-references/js-apis-pipwindow.md)。

| 接口名 | 描述 |
| --- | --- |
| isPiPEnabled(): boolean | 判断当前系统是否开启画中画功能。 |
| create(config: PiPConfiguration): Promise<PiPController> | 创建画中画控制器。 |
| create(config: PiPConfiguration, contentNode: typeNode.XComponent): Promise<PiPController> | 使用typeNode创建画中画控制器。 |
| startPiP(): Promise<void> | 启动画中画。 |
| stopPiP(): Promise<void> | 停止画中画。 |
| setAutoStartEnabled(enable: boolean): void | 设置是否需要在应用退后台时自动启动画中画，true表示需要自动启动，false表示不需要自动启动。 |
| updateContentSize(width: number, height: number): void | 当媒体源切换时，向画中画控制器更新媒体源尺寸信息。 |
| on(type: 'stateChange', callback: (state: PiPState, reason: string) => void): void | 开启画中画生命周期状态的监听。 |
| off(type: 'stateChange'): void | 关闭画中画生命周期状态的监听。 |
| on(type: 'controlPanelActionEvent', callback: ControlPanelActionEventCallback): void | 开启画中画控制面板控件动作事件的监听。推荐使用on('controlEvent')来开启画中画控制面板控件动作事件的监听。 |
| off(type: 'controlPanelActionEvent'): void | 关闭画中画控制面板控件动作事件的监听。推荐使用off('controlEvent')来关闭画中画控制面板控件动作事件的监听。 |
| updatePiPControlStatus(controlType: PiPControlType, status: PiPControlStatus): void | 更新画中画控制面板控件状态。 |
| setPiPControlEnabled(controlType: PiPControlType, enabled: boolean): void | 设置控制面板控件使能状态。 |
| on(type: 'controlEvent', callback: CallBack<ControlEventParam>): void | 开启画中画控制面板控件动作事件的监听。 |
| off(type: 'controlEvent', callback?: CallBack<ControlEventParam>): void | 关闭画中画控制面板控件动作事件的监听。 |

以下是画中画功能的常用NDK接口，更多接口及使用参考[oh\_window\_pip.h](../harmonyos-references/capi-oh-window-pip-h.md)。

| 接口名 | 描述 |
| --- | --- |
| int32\_t OH\_PictureInPicture\_CreatePipConfig(PictureInPicture\_PipConfig\* pipConfig) | 创建画中画参数配置器。 |
| int32\_t OH\_PictureInPicture\_DestroyPipConfig(PictureInPicture\_PipConfig\* pipConfig) | 销毁画中画参数配置器。 |
| int32\_t OH\_PictureInPicture\_CreatePip(PictureInPicture\_PipConfig pipConfig, uint32\_t\* controllerId) | 创建画中画控制器。 |
| int32\_t OH\_PictureInPicture\_DeletePip(uint32\_t controllerId) | 删除画中画控制器。 |
| int32\_t OH\_PictureInPicture\_StartPip(uint32\_t controllerId) | 启动画中画。 |
| int32\_t OH\_PictureInPicture\_StopPip(uint32\_t controllerId) | 停止画中画。 |
| int32\_t OH\_PictureInPicture\_UpdatePipContentSize(uint32\_t controllerId, uint32\_t width, uint32\_t height) | 当媒体源切换时，向画中画控制器更新媒体源尺寸信息。 |
| int32\_t OH\_PictureInPicture\_UpdatePipControlStatus(uint32\_t controllerId, PictureInPicture\_PipControlType controlType, PictureInPicture\_PipControlStatus status) | 更新画中画控制面板控件状态。 |
| int32\_t OH\_PictureInPicture\_SetPipControlEnabled(uint32\_t controllerId, PictureInPicture\_PipControlType controlType, bool enabled) | 设置画中画控制面板控件使能状态。 |
| int32\_t OH\_PictureInPicture\_RegisterStartPipCallback(uint32\_t controllerId, WebPipStartPipCallback callback) | 开启画中画surface创建完成的监听。 |
| int32\_t OH\_PictureInPicture\_UnregisterStartPipCallback(uint32\_t controllerId, WebPipStartPipCallback callback) | 关闭画中画surface创建完成的监听。 |
| int32\_t OH\_PictureInPicture\_RegisterLifecycleListener(uint32\_t controllerId, WebPipLifeCycleCallback callback) | 开启画中画生命周期状态的监听。 |
| int32\_t OH\_PictureInPicture\_UnregisterLifecycleListener(uint32\_t controllerId, WebPipLifeCycleCallback callback) | 关闭画中画生命周期状态的监听。 |
| int32\_t OH\_PictureInPicture\_RegisterControlEventListener(uint32\_t controllerId, WebPipControlEventCallback callback) | 开启画中画控制面板控件动作事件的监听。 |
| int32\_t OH\_PictureInPicture\_UnregisterControlEventListener(uint32\_t controllerId, WebPipControlEventCallback callback) | 关闭画中画控制面板控件动作事件的监听。 |
| int32\_t OH\_PictureInPicture\_RegisterResizeListener(uint32\_t controllerId, WebPipResizeCallback callback) | 开启画中画窗口尺寸变化事件的监听。 |
| int32\_t OH\_PictureInPicture\_UnregisterResizeListener(uint32\_t controllerId, WebPipResizeCallback callback) | 关闭画中画窗口尺寸变化事件的监听。 |

## 交互方式

画中画窗口在Phone（非自由多窗模式）和Tablet（非自由多窗模式、非电脑模式）设备上，提供以下交互方式，不同设备类型具体交互效果可见[基础方式](../doccenter-ux-design/pip-0000001927422624.md#section2068718562490)：

* 单击画中画窗口：如果画中画控制层未显示，则显示画中画控制层，3秒后自动隐藏控制层；如果当前控制层已显示，则隐藏画中画控制层。
* 双击画中画窗口：放大或缩小画中画窗口。
* 拖动画中画窗口：可以将画中画窗口拖动到屏幕任意位置。如果将画中画窗口拖动到屏幕左右边缘，画中画窗口会自动隐藏；隐藏后在屏幕边缘显示画中画隐藏图标，点击该图标后画中画窗口恢复显示。
* 拖拽缩放画中画窗口：可以拖拽画中画窗口四边以及四个对角缩放画中画窗口大小，窗口尺寸不能超过默认最大尺寸与最小尺寸，当拖拽过程中画中画窗口超过窗口尺寸限制以及超出屏幕尺寸，会触发回弹效果。
* 拖动删除画中画窗口：可以将画中画窗口拖动到底部垃圾桶热区，删除画中画窗口。对于申请长时任务的应用，需要主动监听画中画生命周期STOPPED事件，关闭任务或进程。

画中画控制层提供以下功能：

* 窗口控制：包括“关闭”和“恢复全屏窗口”功能。点按“关闭”按钮后，画中画窗口关闭；点按“恢复全屏窗口”按钮后，将从画中画窗口恢复到应用原始界面。
* 内容控制：内容控制区根据不同场景呈现不同，应用可根据实际场景需要进行设置，各场景控制层示意图如下所示。

## 视觉规格

不同设备类型具体窗口尺寸规格可见画中画[视觉规格](../doccenter-ux-design/pip-0000001927422624.md#section136001042009)。

**图1** 不同场景下画中画控制层的不同呈现

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/_F0X16mDT9mx43kKcmNQiA/zh-cn_image_0000002838483881.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF6D335CDC2AABB4676B12D56E98F341A816DCA22D624E83A0A95AE50BA7DE1E)

## 配置画中画控制层可选控件

在使用[create](../harmonyos-references/js-apis-pipwindow.md#pipwindowcreate)接口创建画中画时，可通过在[PiPConfiguration](../harmonyos-references/js-apis-pipwindow.md#pipconfiguration)中新增[PiPControlGroup](../harmonyos-references/js-apis-pipwindow.md#pipcontrolgroup12)类型的数组配置当前画中画控制层控件。

* 视频播放场景可通过配置[VideoPlayControlGroup](../harmonyos-references/js-apis-pipwindow.md#videoplaycontrolgroup12)来显示可选的控制层控件。

  **图2** 视频播放场景配置控制层可选控件

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/jZXvfXuZTJG8RT5lqLrP9A/zh-cn_image_0000002810363954.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=B56543F1395CED162724C80A82A0B6D6218DD5A37E950EBDB31F6365150A17F2)
* 视频通话场景可通过配置[VideoCallControlGroup](../harmonyos-references/js-apis-pipwindow.md#videocallcontrolgroup12)来显示可选的控制层控件。示意图如下所示。

  **图3** 视频通话场景配置控制层可选控件

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/QvtQjTV5RUKEtmCGcsUhPw/zh-cn_image_0000002838523851.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDDC082E97AA22E8ECFCCF45DFDEBF74FA864398E0D693D941B8A78104A62160)

  若不配置，视频通话模板默认不存在任何按钮，点击画中画窗口即可启动还原（见下图左，未配置任何控件的操作示意图）。下图右为配置控件的操作示意图。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/VDq-el2qSsmDyk_R9ZpG6g/zh-cn_image_0000002810523950.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EA64CC7F544FE7AEF080ABB822BF11CEF0B93E635435661B69EA45B7DD1F0D8) ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ee/v3/5xKHFKZhTjyO-eDG_pUN-w/zh-cn_image_0000002838483883.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=635E6F447AE2666EB55F00A9F9EC067E79505AD7B81B2177DEADB0F30F6C1A26)
* 视频会议场景可通过配置[VideoMeetingControlGroup](../harmonyos-references/js-apis-pipwindow.md#videomeetingcontrolgroup12)来显示可选的控制层控件。示意图如下所示。若不配置，视频会议模板默认不存在任何按钮，点击画中画窗口即可启动还原（与视频通话模板操作示意图一致）。

  **图4** 视频会议场景配置控制层可选控件

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/Z__9kXpUR5yWTmIb6f_MSg/zh-cn_image_0000002810363956.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADAD2562321EFFA89ED9051D2E97D6B89C35C73F807014F2A477CD9CEE47A385)
* 直播场景可通过配置[VideoLiveControlGroup](../harmonyos-references/js-apis-pipwindow.md#videolivecontrolgroup12)来显示可选的控制层控件。示意图如下所示。

  **图5** 直播场景配置控制层可选控件

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/vCta4u59SNWtAHGKkE7hDg/zh-cn_image_0000002838523853.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0561FB89723E3E52573F00A22E6F740F10A8FB76FEC42772FCD8EF9BC109C4A)

## 在画中画内容上方展示自定义UI

在使用[create](../harmonyos-references/js-apis-pipwindow.md#pipwindowcreate)接口创建画中画时，可通过在[PiPConfiguration](../harmonyos-references/js-apis-pipwindow.md#pipconfiguration)中传入customUIController来显示自定义UI。

**说明** 

自定义显示的UI无法响应交互事件。

**图6** 在画中画内容上方显示自定义UI

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/-JMKE9SqQFG0MMqVKK3kgg/zh-cn_image_0000002810523952.png?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACB41F50B042B95E5F22239DC2C584A191C31AAF29EF2FFAFBAE8692DC1A228C)

## 更新画中画控制面板控件状态

应用可以使用updatePiPControlStatus接口更新控制面板控件的功能状态，如将视频播放模板下VIDEO\_PLAY\_PAUSE控件的播放状态更改为暂停状态，见下图。

应用也可以使用setPiPControlEnabled接口设置控制面板控件的使能状态，如将视频播放模板下VIDEO\_PREVIOUS控件从可点击状态变为不可点击状态，见下图。

**图7** 更新控件功能状态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/i4iV7Q6cTkKsK4itqQp0Uw/zh-cn_image_0000002838483885.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE7429968CBAEEFEDDD30177948CE8B84583F38DDE85C109983516219265C6FB)

**图8** 设置控件使能状态

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/R4E_OqTLTo-JBF_iyLRkbg/zh-cn_image_0000002810363958.gif?HW-CC-KV=V1&HW-CC-Date=20261218T232723Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC3FEFDAC3B0F49A675056FD357297F1213476DD14405CD883F181F370BC5440)
