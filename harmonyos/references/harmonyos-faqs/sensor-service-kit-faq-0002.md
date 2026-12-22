---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/sensor-service-kit-faq-0002
title: 设备传感器列表获取与心率支持常见问题
breadcrumb: FAQ > 系统开发 > 硬件 > 传感器（Sensor Service） > 常见问题 > 设备传感器列表获取与心率支持常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:43+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:48dbd6bdb076c902fc894a6aa0d65ddfd378e200ec051a78004f13630587108b
---

**Q：设备中内置了大量传感器，在使用传感器功能时，需要先获取传感器列表，然后判断设备是否具有所需的传感器，有哪些方式可以获取到设备的传感器列表？**

**A**：通过系统API接口[sensor.getSensorListSync](../harmonyos-references/js-apis-sensor.md#sensorgetsensorlistsync12)获取。

通过hdc命令获取。

1. 通过cmd进入命令窗口，或通过IDE进入Terminal命令窗口。
2. 执行hdc shell。
3. 执行hidumper -s 3601 -a -l命令。

**Q：GT系列、Fit系列是否支持心率读取？**

**A**：GT系列、Fit系列为Lite Wearable设备，两款手表支持心率读取，参考文档：[Sensor.subscribeHeartRate](../harmonyos-references/js-apis-system-sensor.md#sensorsubscribeheartrate)，需要申请权限：ohos.permission.READ\_HEALTH\_DATA。
