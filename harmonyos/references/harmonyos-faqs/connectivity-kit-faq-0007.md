---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-faq-0007
title: 蓝牙设备系统界面连接状态显示常见问题
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 常见问题 > 蓝牙设备系统界面连接状态显示常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:687c70369f6c8f0c1fbaac3b83529c72b0c77cde0f72d374761966a8a708cdc1
---

**Q：蓝牙配对后，系统蓝牙界面只显示该设备已配对，如何使系统蓝牙界面已配对的设备显示“已连接”？**

**A：**三方应用在蓝牙配对成功后，需要主动使用[connection.connectAllowedProfiles](../harmonyos-references/js-apis-bluetooth-connection.md#connectionconnectallowedprofiles16-1)接口连接对端设备支持的profile，才能在系统蓝牙界面显示“已连接”。

参考示例如下：

```ts
import { connection } from '@kit.ConnectivityKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct connectAllowedProfiles {
  connectAllowedProfiles() {
    // 发起蓝牙配对请求，此处的mac需要提前获取
    connection.pairDevice('xx.xx.xx.xx', (err: BusinessError) => {
      console.info(`pairDevice, device name err:${err}`);
    });

    // 订阅蓝牙配对状态变化事件
    connection.on('bondStateChange', (data: connection.BondStateParam) => {
      // 蓝牙已配对
      if (data.state === connection.BondState.BOND_STATE_BONDED) {
        // 调用getRemoteProfileUuids接口获取对端蓝牙支持的Profile类型
        connection.getRemoteProfileUuids(data.deviceId,
          (err: BusinessError, dataArray: Array<connection.ProfileUuids>) => {
            console.error(`getRemoteProfileUuids errCode: ${(err as BusinessError).code}, errMessage: ${(err as BusinessError).message}, dataArray: ${dataArray}`);
            // 当dataArray中支持类型包含A2DP、HFP和HID其中的一种，可调用connectAllowedProfiles接口发起连接。
            connection.connectAllowedProfiles(data.deviceId, (err: BusinessError) => {
              if (err) {
                console.error(`connectAllowedProfiles errCode: ${(err as BusinessError).code}, errMessage: ${(err as BusinessError).message}`);
                return;
              }
              console.info('connectAllowedProfiles');
            });
          });
      }
    });
  }

  build() {
    Column() {
      Button('connect Allowed Profiles')
        .onClick(() => {
          // 创建蓝牙配对状态变化监听，发起蓝牙配对，连接蓝牙
          this.connectAllowedProfiles();
        });
    };
  }
}
```

权限说明：需要在module.json5文件中配置允许应用接入蓝牙并使用蓝牙功能权限[ohos.permission.ACCESS\_BLUETOOTH](../harmonyos-guides/permissions-for-all-user.md#ohospermissionaccess_bluetooth)。

**Q：BLE蓝牙断开连接后，如何取消系统蓝牙界面的“已连接”显示？**

**A：**调用[connection.disconnectAllowedProfiles](../harmonyos-references/js-apis-bluetooth-connection.md#connectiondisconnectallowedprofiles)接口断开对端设备支持的profile连接，即可取消系统蓝牙界面的“已连接”显示。该接口从API Version 26开始支持，API Version 26以下版本无系统能力取消系统蓝牙“已连接”显示，无需处理。

**Q：应用中连接蓝牙设备后，系统蓝牙界面已连接设备中不显示该设备，是否为问题？**

**A：**非问题。仅进行BLE连接不会在系统蓝牙界面显示“已连接”。系统蓝牙界面显示“已连接”需要应用主动发起Profile连接（如A2DP、HFP、HID）并连接成功。若手动在系统设置处连接蓝牙设备，会根据设备类型显示连接描述，例如HID类型设备显示“已连接”。
