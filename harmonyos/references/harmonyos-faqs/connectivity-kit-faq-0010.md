---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-faq-0010
title: HarmonyOS蓝牙音频模块连接能力与2900099问题排查
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 常见问题 > HarmonyOS蓝牙音频模块连接能力与2900099问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:0ebf0b5f7229ec883dbe0e1dcbbff0acfce18668edd549b109e0346786558402
---

**Q：HarmonyOS是否支持通过蓝牙连接第三方设备音频模块，是否有相关的接口能力？**

**A**：需要确认对端设备是否支持HFP协议，可通过[hfp.createHfpAgProfile](../harmonyos-references/js-apis-bluetooth-hfp.md#hfpcreatehfpagprofile)创建[HandsFreeAudioGatewayProfile](../harmonyos-references/js-apis-bluetooth-hfp.md#handsfreeaudiogatewayprofile)后，连接到对应的profile进行开发。

完整开发示例可参考：[配对与连接设备完整示例](../harmonyos-guides/br-pair-device-development-guide.md#完整示例)。

**Q：参考上述方案进行开发，可以配对成功，但为什么连接的时候提示2900099？**

**A**：蓝牙子系统会在配对过程中查询和保存目标设备支持的所有profile能力。建议判断目标设备的profile能力是否存在A2DP/HFP/HID。
