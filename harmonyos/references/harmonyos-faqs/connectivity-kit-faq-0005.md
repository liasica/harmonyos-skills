---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-faq-0005
title: 代码实现Wi-Fi热点与搜索连接重连常见问题
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 常见问题 > 代码实现Wi-Fi热点与搜索连接重连常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:bb22642bf82d7094bdb3bbac396507c52993f9f1ca3ce1bf9cb76c2a02609cb3
---

**Q：如何在代码中设置并开启自定义名称和密码的Wi-Fi热点？**

**A**：除系统应用外，其他应用不支持通过代码开启自定义名称和密码的Wi-Fi热点，可在应用中跳转至系统设置页来开启热点，参考示例：

```ts
import { common, Want } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  build() {
    Column() {
      Button('Go to Settings')
        .margin({ top: 300 })
        .onClick(() => {
          let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
          let want: Want = {
            bundleName: 'com.huawei.hmos.settings',
            abilityName: 'com.huawei.hmos.settings.MainAbility',
            uri: 'hotspot_data_settings',
            parameters: {
              // 传对应应用的包名
              pushParams: 'com.example.myapplication'
            }
          };
          context.startAbility(want);
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

**Q：如何通过代码搜索到Wi-Fi列表，连接上指定的Wi-Fi？**

**A**：可以使用接口[wifiManager.getCandidateConfigs](../harmonyos-references/js-apis-wifimanager.md#wifimanagergetcandidateconfigs)获取候选网络配置，再使用接口[wifiManager.connectToCandidateConfig](../harmonyos-references/js-apis-wifimanager.md#wifimanagerconnecttocandidateconfig)连接到自己添加的候选网络即可。

**Q：调用wifiManager.connectToCandidateConfig接口后，会出现一个系统弹框提示用户是否连接候选WLAN，如何监听用户点了连接还是取消。**

**A**：API20提供最新的API接口[wifiManager.connectToCandidateConfigWithUserAction](../harmonyos-references/js-apis-wifimanager.md#wifimanagerconnecttocandidateconfigwithuseraction20)，应用使用该接口连接到自己添加的候选网络时，会提示用户是否信任并建立连接，并使用Promise异步回调用户响应结果。

权限说明：应用需要在“src/main/module.json5”的requestPermissions层级中添加允许应用配置Wi-Fi设备权限[ohos.permission.SET\_WIFI\_INFO](../harmonyos-guides/permissions-for-all.md#ohospermissionset_wifi_info)。

**Q：在自动化测试场景下（如固件升级/回退压力测试），每次设备重启后重新连接Wi-Fi时都会弹出系统确认弹框，是否可以避免弹框实现全自动化连接？**

**A**：wifiManager.connectToCandidateConfig接口规格上每次连接都会弹出系统确认弹框，这是系统安全机制设计，无法通过接口参数跳过。建议在自动化测试中使用UI自动化工具模拟用户点击弹框按钮，以实现全自动化流程。
