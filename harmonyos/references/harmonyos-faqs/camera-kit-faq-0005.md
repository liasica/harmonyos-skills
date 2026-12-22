---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/camera-kit-faq-0005
title: 相机对焦设置与对焦异常排查常见问题
breadcrumb: FAQ > 媒体开发 > 拍照和图片 > 相机开发（Camera） > 常见问题 > 相机对焦设置与对焦异常排查常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:43+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:1ef792a493682283dadfb0959ecd9fcb1bbd1e2f7dfd7a129ea53c2ccd313438
---

**Q：如何在拍照时设置对焦模式？**

**A：**以自动对焦模式为例，可以使用以下方式设置对焦模式为自动对焦：

1. 在设置对焦模式前，需要先调用[isFocusModeSupported](../harmonyos-references/arkts-apis-camera-focusquery.md#isfocusmodesupported11)检查设备是否支持指定的焦距模式，需要在Session调用[commitConfig](../harmonyos-references/arkts-apis-camera-session.md#commitconfig11)完成配流之后调用。
2. 调用[setFocusMode](../harmonyos-references/arkts-apis-camera-focus.md#setfocusmode11)设置对焦模式为camera.FocusMode.FOCUS\_MODE\_AUTO，支持调用[setFocusPoint](../harmonyos-references/arkts-apis-camera-focus.md#setfocuspoint11)设置对焦点，根据对焦点执行一次自动对焦。具体对焦模式可参考下表：

| 名称 | 值 | 说明 | 适用场景 |
| --- | --- | --- | --- |
| FOCUS\_MODE\_MANUAL | 0 | 手动对焦。通过手动修改相机焦距来改变对焦位置，不支持对焦点设置。 | 当相机和拍摄主体距离，已经近到超过了镜头的最近对焦距离，或在弱光环境下，需要使用手动对焦。 |
| FOCUS\_MODE\_CONTINUOUS\_AUTO | 1 | 连续自动对焦。不支持对焦点设置。 | 适合用于拍摄移动的主体或者在拍摄过程中需要不断调整焦距的情况。画面会根据预览的内容自动调整，切换焦距或者画面预览都不会模糊。 |
| FOCUS\_MODE\_AUTO | 2 | 自动对焦。支持对焦点设置，可以使用[setFocusPoint](../harmonyos-references/arkts-apis-camera-focus.md#setfocuspoint11)设置对焦点，根据对焦点执行一次自动对焦。 | 系统默认能力，大多数情况下可以成功对焦，适合绝大部分场景。 |
| FOCUS\_MODE\_LOCKED | 3 | 对焦锁定。不支持对焦点设置。 | 完成自动对焦后，固定对焦距离，不需要相机再自行改变焦点时使用。 |

在相机应用开发过程中，可以随时监听相机聚焦的状态变化，通过注册[focusStateChange](../harmonyos-references/arkts-apis-camera-securesession.md#onfocusstatechange12)的回调函数获取监听结果，仅当对焦模式为自动对焦模式，且相机对焦状态发生改变时触发该事件，具体代码可参考[对焦-状态监听](../harmonyos-guides/camera-focus.md#状态监听)。

**Q：在进行拍照时，相机对焦发生改变，焦距突然变化。**

**A：**相机框架默认自动对焦能力，可以使用以下方式设置对焦模式为手动对焦：在[commitConfig](../harmonyos-references/arkts-apis-camera-session.md#commitconfig11)之后执行[photoSession.setFocusMode(camera.FocusMode.FOCUS\_MODE\_MANUAL)](../harmonyos-references/arkts-apis-camera-focus.md#setfocusmode11)。

**Q：自定义相机进入相机页面时，页面没有聚焦或对焦不明显，拍照会模糊，如何解决？**

**A：**可以将模式设置为this.session.setFocusMode(camera.FocusMode.FOCUS\_MODE\_AUTO)，每次点击后用[setFocusPoint](../harmonyos-references/arkts-apis-camera-focus.md#setfocuspoint11)对焦点进行设置可以实现。

**Q：相机设置连续自动对焦模式后和没设置有什么区别？**

**A：**设置连续自动对焦后画面会根据预览的内容自动调整，在切换焦距或者画面时都不会模糊。

**Q：使用USB UVC摄像头时，调用setFocusMode报错{3401} Camera not support Focus mode且错误日志刷屏，如何处理？**

**A：**USB UVC摄像头的对焦能力取决于硬件本身，许多USB摄像头为定焦镜头，不支持自动对焦。在调用[setFocusMode](../harmonyos-references/arkts-apis-camera-focus.md#setfocusmode11)之前，必须先通过[isFocusModeSupported](../harmonyos-references/arkts-apis-camera-focusquery.md#isfocusmodesupported11)检测当前设备是否支持目标对焦模式，返回false时跳过设置。同时，不应在预览帧回调、定时轮询等高频路径中重复调用setFocusMode，可通过缓存检测结果避免对不支持的模式反复调用，从根本上消除错误日志刷屏。
