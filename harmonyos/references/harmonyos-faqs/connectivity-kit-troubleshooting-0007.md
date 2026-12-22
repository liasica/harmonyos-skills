---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-troubleshooting-0007
title: 蓝牙/星闪MTU协商与修改故障排查
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 故障排查 > 蓝牙/星闪MTU协商与修改故障排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:f0d22273abaa822fcd45060cce17ffb25d6f695e6479bc5f5fcf10b716c0291e
---

## 蓝牙/星闪协商MTU失败

### 问题现象

在蓝牙/星闪功能开发过程中，协商MTU时，有时会出现[2900099](../harmonyos-references/errorcode-bluetoothmanager.md#section2900099-操作失败)/[1009700099](../harmonyos-references/errorcode-nearlink.md#section1009700099)错误的问题，该如何解决？

### 定位过程

* 排查在协商MTU前，蓝牙/星闪client端同server端是否断开了连接。
* 检查协商的MTU参数范围是否合理。

### 分析结论

* 结论一：setBLEMtuSize/requestMtuSize接口调用时机不对，需要在蓝牙/星闪client端和server端连接成功后，才能调用setBLEMtuSize/requestMtuSize接口协商MTU参数。
* 结论二：协商的MTU参数设置不在取值范围内。

### 修改建议

协商MTU前，需保证client端同server端处于连接的状态，且协商的MTU参数需要设置在取值范围内。蓝牙/星闪端代码参考如下：

```ts
import { ble, constant } from '@kit.ConnectivityKit';
import { ssap } from '@kit.NearLinkKit';

@Entry
@Component
struct BleAndSsapSetMtu {
  @State gattClient: ble.GattClientDevice | undefined = undefined;
  @State ssapClient: ssap.Client | undefined = undefined;

  // 设置ble端mtu
  setBleMtu() {
    // 创建client端实例，bleMac为server端虚拟mac地址，需要提前获取
    this.gattClient = ble.createGattClientDevice('bleMac');
    // 订阅ble蓝牙连接状态监听事件
    this.onBLEConnectionStateChange();
    // 订阅MTU协商结果监听事件
    this.BLEMtuChange();
    // 连接server端ble蓝牙
    this.gattClient.connect();
  }

  onBLEConnectionStateChange() {
    this.gattClient?.on('BLEConnectionStateChange', (state: ble.BLEConnectionChangeState) => {
      // state.state返回结果为2时，表示client端同server端成功建立了连接。
      if (state.state === constant.ProfileConnectionState.STATE_CONNECTED) {
        // 调用setBLEMtuSize接口，同server端协商MTU，参数取值范围23~517。
        this.gattClient?.setBLEMtuSize(128);
      }
    });
  }

  BLEMtuChange() {
    this.gattClient?.on('BLEMtuChange', (mtu: number) => {
      // MTU协商结果监听回调，回调触发，表示协商成功。
      console.info(`BLEMtuChange, mtu: ${mtu}`);
    });
  }

  // 设置星闪端mtu
  setSsapMtu() {
    // 创建client端实例，ssapMac为server端虚拟mac地址，需要提前获取
    this.ssapClient = ssap.createClient('ssapMac');
    // 订阅星闪连接状态监听事件
    this.onConnectionStateChange();
    // 订阅MTU协商结果监听事件
    this.ssapMtuChange();
    // 连接server端星闪
    this.ssapClient.connect();
  }

  onConnectionStateChange() {
    this.ssapClient?.on('connectionStateChange', (state: ssap.ConnectionChangeState) => {
      // state.state返回结果为1时，表示client端同server端成功建立了连接。
      if (state.state === 1) {
        // 调用requestMtuSize接口，同server端协商MTU，参数取值范围22~512，默认值为256字节。
        this.ssapClient?.requestMtuSize(128);
      }
    });
  }

  ssapMtuChange() {
    this.ssapClient?.on('mtuChange', (mtu: number) => {
      // MTU协商结果监听回调，回调触发，表示协商成功。
      console.info(`mtuChange, mtu:  ${mtu}`);
    });
  }

  build() {
    Column() {
      Button('连接ble蓝牙，并协商MTU').onClick(() => {
        // 连接ble蓝牙，并协商MTU
        this.setBleMtu();
      }).margin(15);

      Button('连接星闪，并协商MTU').onClick(() => {
        // 连接星闪，并协商MTU
        this.setSsapMtu();
      });
    }
    .height('100%')
    .width('100%')
    .justifyContent(FlexAlign.SpaceAround);
  }
}
```

## 星闪SSAP单方面修改MTU不生效

### 问题现象

星闪SSAP协议中，单方面修改MTU值不生效，数据发送时每次只能发送248字节，如何解除MTU限制？

### 定位过程

* 排查是否仅在server端单方面修改了MTU值，而client端未调用requestMtuSize接口发起协商。
* 检查requestMtuSize的取值是否在22~512范围内，超出范围无法协商成功。

### 分析结论

* 结论一：MTU协议规定由client端发起协商，单方面修改server端MTU配置不会生效。
* 结论二：未调用requestMtuSize接口时，MTU默认值为256字节，扣除协议头约8字节后，有效载荷约248字节，这正是单次只能发送248字节的原因。
* 结论三：requestMtuSize取值范围为22~512，设置超出该范围的值无法协商成功。

### 修改建议

在client端连接成功后调用requestMtuSize接口发起MTU协商，最大可设512。server端也需订阅mtuChange事件接受协商结果。协商成功后，单次最大可发送约504字节有效数据（协商值512扣除协议头约8字节）。如需传输更大数据，应用层需自行实现分包发送和组包接收逻辑。具体代码实现参考星闪MTU协商部分。
