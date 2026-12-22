---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-faq-0029
title: 应用市场更新检测与版本兼容问题排查
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 常见问题 > 应用市场更新检测与版本兼容问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:352e2619c18ef0c23375f2b8063b12f06cf5b2f9a5cc8b19a42ab6e009c6e413
---

**Q：应用市场有更新且应用没有启动就会更新，这个更新检测是拉还是推，如果是推，推送机制是什么？**

**A：**应用市场会根据设备网络情况、电量等因素，在闲时给开了自动更新的设备进行应用更新。通过任务机制触发拉取更新，并非对所有设备同时主动推送更新。

**Q：如果应用的HarmonyOS NEXT版本上架了，华为应用市场非NEXT的系统下载的还是其他平台的版本吗，只有搭载HarmonyOS NEXT手机才会下载新上架的HarmonyOS NEXT版？**

**A：**华为应用市场会根据设备系统类型自动分发对应版本。HarmonyOS5.0+设备仅能下载HarmonyOS版；HarmonyOS4.3及以下设备默认下载其他平台版（若存在）；若应用仅适配HarmonyOS版，则低版本系统设备会提示不兼容。开发者需通过HarmonyOS 开发者中心分别管理不同版本的分发策略。
