---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-faq-0011
title: 无网Wi-Fi弹窗断连与外网访问问题排查
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 常见问题 > 无网Wi-Fi弹窗断连与外网访问问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:8424d5b969d4b5da7941510758bf05c612398759e075e39986ff105868510e8a
---

**Q：使用[connectToCandidateConfig](../harmonyos-references/js-apis-wifimanager.md#wifimanagerconnecttocandidateconfig)接口连接外设热点时，如果外设热点无法访问外部网络（如ap配网时），此时会提示"当前WLAN不可上网，是否继续使用此WLAN"弹窗。如果点击不使用，则有一定的概率出现指令下发失败现象，请问如何屏蔽此场景下的弹窗？另外，当应用直连设备并通过设备Wi-Fi连接时，该Wi-Fi无法连接外网，用户选择继续使用后，应用无法连接外网导致不能使用，是否有切换网络的API或解决方案？**

**A：**此类弹窗属于系统弹窗，不支持应用屏蔽。由于弹窗中的操作不影响用户Wi-Fi网络的实际连接，只会决定其网络连接是默认走蜂窝网络，还是Wi-Fi网络。因此，并不会对用户的使用有影响。

另外，对于连接不可上网Wi-Fi后应用无法访问外网的问题，请升级到7.0(26.0.0)版本，该版本支持连接不可上网Wi-Fi时，允许应用拉起访问网络。

**Q：手动连接无网Wi-Fi，不会弹出"当前WLAN不可上网，是否继续使用此WLAN"弹窗。**

**A：**该弹框只在首次连接弹出，不会重复弹出。只有将Wi-Fi删除后重新连接，该弹框才会再次弹出。

**Q：连接无网Wi-Fi，系统一段时间后会自动断开，并且重新连接一个可以访问外网的Wi-Fi。**

**A：**从API13开始，连接无网Wi-Fi后，系统将保持连接当前Wi-Fi，不再会自动断开当前Wi-Fi，重新连接其他可用Wi-Fi。

**Q：调用[connectToCandidateConfigWithUserAction](../harmonyos-references/js-apis-wifimanager.md#wifimanagerconnecttocandidateconfigwithuseraction20)方法时报错Property 'connectToCandidateConfigWithUserAction' does not exist on type 'typeof wifiManager'原因。**

**A：**[connectToCandidateConfigWithUserAction](../harmonyos-references/js-apis-wifimanager.md#wifimanagerconnecttocandidateconfigwithuseraction20)方法是在API20才开始支持的，低于API20无法使用该方法。

**Q：是否有类似其他平台ConnectivityManager.requestNetwork的切换网络API？**

**A：**可以通过register接口来拉起蜂窝网络，<https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V13/js-apis-net-connection-V13#register>

拉起来后，可以通过：

1、setAppNet，使得整个app都走蜂窝网络

2、bind socket，将具体的socket绑定到蜂窝网卡上

<https://developer.huawei.com/consumer/cn/doc/harmonyos-references-V13/js-apis-net-connection-V13#bindsocket9>
