---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-troubleshooting-0014
title: Pura X设备人脸识别黑屏
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 故障排查 > Pura X设备人脸识别黑屏
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a760c5ff249f81a060ae900b132f922438b0dcc42da6554cae020c2ff8480aed
---

## 问题现象

PuraX设备内屏人脸识别时，出现黑屏。

## 定位过程

* 查看代码中相机转换时使用的相机类型是否是CAMERA\_POSITION\_FRONT。
* 查看应用是否引用了低版本三方SDK。

## 分析结论

若代码中相机转换时使用的相机类型不是CAMERA\_POSITION\_FRONT，则为相机选择错误导致的黑屏。若代码中引用了低版本三方SDK，排查低版本三方SDK是否存在兼容性问题导致黑屏，可以考虑升级三方SDK版本。

## 修改建议

* 在代码中修改人脸识别时调用的相机为CAMERA\_POSITION\_FRONT。
* 升级三方SDK版本。
