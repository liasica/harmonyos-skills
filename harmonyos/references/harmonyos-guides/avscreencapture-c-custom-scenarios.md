---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/avscreencapture-c-custom-scenarios
title: AVScreenCapture录屏自定义场景
breadcrumb: 指南 > 媒体 > Media Kit（媒体服务） > 媒体开发指导(C/C++) > 录制 > 使用AVScreenCapture录屏取码流(C/C++) > AVScreenCapture录屏自定义场景
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:54+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:2aae88041b0599922046463a18e4a6705797d19d98823abb4a06be1f464b3f07
---

AVScreenCapture支持应用完成场景化的自定义配置，具体配置可参考下述指导。

## 设置录屏策略

### 蜂窝通话设置

从API version 20开始支持蜂窝通话设置。

使用[OH\_AVScreenCapture\_StrategyForKeepCaptureDuringCall](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforkeepcaptureduringcall)设置蜂窝通话时是否保持录屏。

```
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForKeepCaptureDuringCall(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

### 设置B帧编码

从API version 20开始支持设置B帧编码。

使用[OH\_AVScreenCapture\_StrategyForBFramesEncoding](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforbframesencoding)设置是否使用B帧编码，用于减小录制文件的大小。

```
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForBFramesEncoding(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

### 设置屏幕捕获Picker

从API version 20开始，支持在PC/2in1设备上设置屏幕捕获Picker。

从API version 23开始，支持在Phone/Tablet设备上设置屏幕捕获Picker。

使用[OH\_AVScreenCapture\_StrategyForPickerPopUp](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforpickerpopup)设置是否弹出屏幕捕获Picker。

```
// 创建CaptureStrategy对象。
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();

// 设置是否弹出屏幕捕获Picker。
// 设置为true，代表录屏启动后统一弹出Picker。
OH_AVScreenCapture_StrategyForPickerPopUp(strategy, true);

// 设置CaptureStrategy到AVScreenCapture实例。
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);

// 释放CaptureStrategy对象。
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

**说明** 

从API版本26.0.1开始，当录屏模式设置为[OH\_CaptureMode](../harmonyos-references/capi-native-avscreen-capture-base-h.md#oh_capturemode).OH\_CAPTURE\_VIRTUAL\_EXTENDED\_SCREEN时，无论OH\_AVScreenCapture\_StrategyForPickerPopUp设置为任何值，都不会弹出Picker。

## 设置旋转适配

从API version 20开始支持设置旋转适配。

使用[OH\_AVScreenCapture\_StrategyForCanvasFollowRotation](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforcanvasfollowrotation)，可设置录屏时是否自动跟随屏幕旋转。

调用此接口完成设置后，无需再调用[OH\_AVScreenCapture\_ResizeCanvas](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_resizecanvas)手动修改分辨率。

```
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
// 设为true，表示跟随屏幕旋转，并在横竖屏旋转后，自动调换虚拟屏尺寸，确保输出画面及时跟随旋转。
OH_AVScreenCapture_StrategyForCanvasFollowRotation(strategy, true);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

## 设置麦克风开关

使用[OH\_AVScreenCapture\_SetMicrophoneEnabled](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_setmicrophoneenabled)，可设置在录屏过程中是否开启麦克风，默认麦克风开关为开启状态。

**说明** 

使用麦克风录制，需要：

* 配置麦克风权限ohos.permission.MICROPHONE，配置方式请参见[向用户申请权限](request-user-authorization.md)。
* 申请长时任务，申请方式请参见[申请长时任务](continuous-task.md)。

```
bool isMic = true;
OH_AVScreenCapture_SetMicrophoneEnabled(g_avCapture, isMic);
```

## 隐私设置

从API version 20开始，支持使用[OH\_AVScreenCapture\_StrategyForPrivacyMaskMode](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_strategyforprivacymaskmode)设置录屏隐私窗口屏蔽模式。

```
// value值设为0，表示全屏屏蔽模式。value值设为1，表示窗口屏蔽模式。默认为全屏屏蔽模式。开发者可根据实际需求选择合适取值。
int value = PRIVACY_MASK_MODE_FULL_SCREEN;
OH_AVScreenCapture_CaptureStrategy* strategy = OH_AVScreenCapture_CreateCaptureStrategy();
OH_AVScreenCapture_StrategyForPrivacyMaskMode(strategy, value);
OH_AVScreenCapture_SetCaptureStrategy(capture, strategy);
OH_AVScreenCapture_ReleaseCaptureStrategy(strategy);
```

在API version 12时，支持使用[OH\_AVScreenCapture\_SkipPrivacyMode](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_skipprivacymode)设置录屏时的豁免隐私窗口。目前设置豁免隐私窗口需要传入所有隐私子窗口和主窗口ID，传空数组取消豁免隐私窗口。

```
std::vector<int> windowIdsSkipPrivacy = {};
OH_AVScreenCapture_SkipPrivacyMode(capture, windowIdsSkipPrivacy.empty() ? nullptr : &windowIdsSkipPrivacy[0],
    static_cast<int32_t>(windowIdsSkipPrivacy.size()));
```

## 设置捕获区域

从API version 20开始支持设置捕获区域。

可以根据需要设置区域坐标和大小，使用[OH\_AVScreenCapture\_SetCaptureArea](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_setcapturearea)设置想要捕获的区域，如下方创建了一个从（0，0）为起点的宽100px，高100px的矩形区域。此接口在录屏开始前后都可以设置。

```
OH_Rect* region = new OH_Rect;
region->x = 0;
region->y = 0;
region->width = CAPTURE_REGION_SIZE;
region->height = CAPTURE_REGION_SIZE;
uint64_t regionDisplayId = 0; // 传入矩形区域所在的屏幕ID。
OH_AVScreenCapture_SetCaptureArea(capture, regionDisplayId, region);
delete region;
region = nullptr;
```

## 设置捕获光标

从API version 15开始支持设置捕获光标。

使用[OH\_AVScreenCapture\_ShowCursor](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_showcursor)设置光标显示开关，开始录屏前后均可调用。

```
OH_AVScreenCapture_ShowCursor(g_avCapture, false);
```

## 设置最大帧率

从API version 14开始支持设置最大帧率。

使用[OH\_AVScreenCapture\_SetMaxVideoFrameRate](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_setmaxvideoframerate)设置录屏时的最大帧率，需在录屏启动后被调用。

```
OH_AVScreenCapture_SetMaxVideoFrameRate(g_avCapture, CAPTURE_VIDEO_FRAME_RATE);
```

## 设置屏幕分辨率

使用[OH\_AVScreenCapture\_ResizeCanvas](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_resizecanvas)调整录屏分辨率，需在启动后调用。分辨率有范围限制，视频的宽度和高度最大值不能超过[OH\_AVCapability\_GetVideoWidthRange](../harmonyos-references/capi-native-avcapability-h.md#oh_avcapability_getvideowidthrange)和[OH\_AVCapability\_GetVideoHeightRange](../harmonyos-references/capi-native-avcapability-h.md#oh_avcapability_getvideoheightrange)接口中定义的范围。

```
OH_AVScreenCapture_ResizeCanvas(g_avCapture, CANVAS_RESIZE_WIDTH, CANVAS_RESIZE_HEIGHT);
```

## 设置录屏内容过滤声音和窗口

选择录屏时要过滤的声音和窗口。

使用[OH\_AVScreenCapture\_ContentFilter\_AddAudioContent()](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_contentfilter_addaudiocontent)设置可过滤的声音，包含系统音和应用自身声音。

使用[OH\_AVScreenCapture\_ContentFilter\_AddWindowContent()](../harmonyos-references/capi-native-avscreen-capture-h.md#oh_avscreencapture_contentfilter_addwindowcontent)设置可过滤的窗口，通过窗口ID来指定。

* **过滤本应用窗口**：通过[getWindowProperties()](../harmonyos-references/arkts-apis-window-window.md#getwindowproperties9)拿到窗口ID；在组件内也可用this.getUIContext().getWindowId()获取当前窗口ID。
* **过滤其他应用窗口**：通过[getVisibleWindowInfo()](../harmonyos-references/arkts-apis-window-f.md#windowgetvisiblewindowinfo18)可以获取其他前台窗口ID。

```
OH_AVScreenCapture_ContentFilter *contentFilter = OH_AVScreenCapture_CreateContentFilter();
// 添加过滤通知音。
OH_AVScreenCapture_ContentFilter_AddAudioContent(contentFilter, OH_SCREEN_CAPTURE_NOTIFICATION_AUDIO);
// 如果需要排除指定窗口，先填充窗口ID数组。
std::vector<int> windowIdsExclude = {};
OH_AVScreenCapture_ContentFilter_AddWindowContent(contentFilter, windowIdsExclude.empty() ?
    nullptr : &windowIdsExclude[0], static_cast<int32_t>(windowIdsExclude.size()));

OH_AVScreenCapture_ExcludeContent(capture, contentFilter);
OH_AVScreenCapture_ReleaseContentFilter(contentFilter);
contentFilter = nullptr;
```

## 更多资源

* API参考：详细的API描述请见[native\_avscreen\_capture.h](../harmonyos-references/capi-native-avscreen-capture-h.md)。
* 示例工程：该示例调用了媒体AVScreenCapture组件提供的接口能力，提供屏幕捕获的功能，详情见[录屏示例工程](https://gitcode.com/openharmony/applications_app_samples/tree/master/code/DocsSample/Media/ScreenCapture/ScreenCaptureSample)。
