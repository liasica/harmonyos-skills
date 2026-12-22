---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/location-kit-faq-0004
title: 地理围栏功能使用与开通常见问题
breadcrumb: FAQ > 应用服务开发 > 位置服务（Location Kit） > 常见问题 > 地理围栏功能使用与开通常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:03+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:6c1d3de80b0a75b29c3715ac5eef38c51841ab596f15724bd2a0bdfa5b10ad58
---

**Q：什么是地理围栏，端侧围栏和云侧围栏的区别是什么？**

**A：**[地理围栏说明可参考官网简介](../harmonyos-guides/geofence-intro.md)。

端侧围栏：

仅支持构建圆形围栏，并且依赖GNSS芯片的地理围栏功能，仅在室外开阔区域才能准确识别用户进出围栏事件。

应用场景举例：开发者可以使用地理围栏技术，在企业周围创建一个区域围栏，当用户进入这个区域，在移动设备上进行有针对性的提醒。端侧围栏比较适合于开发者要使用自己的个性化围栏场景。

云侧围栏：

云端围栏是指开发者直接使用云侧公共围栏，当用户进入这个区域，在移动设备上进行有针对性的提醒。

应用场景举例：云侧围栏当前无法直接在HarmonyOS 开发者中心开通，需要通过邮件申请开通。云端围栏在云侧注册围栏，围栏数据是公共围栏，比如商圈、景点等，云侧围栏比较适合于开发者要使用公共围栏的场景。

**Q：如何使用地理围栏功能，实现用户位置到达某个范围时触发相关操作？**

**A：**具体开发指南如下：

* 端侧围栏：[端侧GNSS围栏开发指导](../harmonyos-guides/geofence-guidelines.md)。GNSS地理围栏功能依赖GNSS定位芯片（仅部分型号支持），如果设备无此芯片或使用的芯片型号不支持该功能，则返回错误码801（Capability not supported）。APP可以在入参[GnssGeofenceRequest](../harmonyos-references/js-apis-geolocationmanager.md#gnssgeofencerequest12)中传入回调函数用于接收地理围栏事件；也可以传入通知对象[NotificationRequest](../harmonyos-references/js-apis-notification.md#notificationrequest)，在系统识别到地理围栏事件发生时会弹出APP创建的通知，用户可通过点击通知的方式拉起应用。示例代码参考官网API[添加一个GNSS地理围栏](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanageraddgnssgeofence12)。
* 云侧围栏：[云端围栏开发指导](../harmonyos-guides/fenceextensionability.md)。
* 地理围栏所使用的接口详细说明参见：[Location Kit](../harmonyos-references/js-apis-geolocationmanager.md)。

**Q：使用地理围栏功能时，是否要求应用必须处于在线状态或后台运行？**

**A：**应用运行状态要求：

在HarmonyOS系统中使用地理围栏功能，并不强制要求应用处于前台运行。当应用完成地理围栏区域划定及监听事件配置后，即便应用切换至后台运行（甚至应用不在线状态），地理围栏功能仍可持续生效。系统将基于定位服务持续监测设备位置，依据预设规则触发对应事件。

**Q：该功能的使用是否涉及收费项目？**

**A：**费用相关说明：

HarmonyOS系统的地理围栏功能属于系统标准位置服务功能，集成于系统开放的API中。正常使用该功能不会产生额外费用，开发者可基于系统提供的开发能力，在合规范围内进行功能开发与应用部署。

**Q：地理围栏功能支持海外吗？**

**A：**支持范围说明：

地理围栏所使用的接口[Location Kit](../harmonyos-references/js-apis-geolocationmanager.md)中有说明该模块能力仅支持WGS-84坐标系，WGS-84是一个全球通用的国际标准大地坐标系，用于GPS全球定位系统，也是国际上最为广泛使用的真实原始坐标系，因此它也用于表示全球各地的地理位置，包括海外地区。

**Q：地理围栏的ID如何维护管理？**

**A：**地理围栏的ID如何维护管理？

* 地理围栏的ID由系统服务统一进行管理，创建围栏的应用不对围栏ID进行管理。当系统首次创建围栏的时候ID会从1开始计数，ID具有全局唯一性。
* 当发生手机重启、位置服务重启的情形下，围栏会被清除，ID发生重置。

**Q：使用geoLocationManager.on('gnssFenceStatusChange')地理围栏监听，如何识别是进入围栏还是退出围栏？**

**A：**[geoLocationManager.on('gnssFenceStatusChange')](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerongnssfencestatuschange)创建的地理围栏，触发围栏进出事件时会调用对应的getWantAgent()拉起Ability，可以在Ability页面的onCreate()中，通过want.parameters?.["transition"]返回的值来判断[围栏事件类型](../harmonyos-references/js-apis-geolocationmanager.md#geofencetransitionevent12)。

**Q：按照开发文档要求，给locationkit@huawei.com发送邮件申请开通云端地理围栏服务，但一直未得到反馈，如何处理？**

**A：**可以直接使用端侧地理围栏，无需额外申请权限。对于历史文化景点等位置固定且介绍内容可预先内置的场景，不需要云端动态下发。用户到达景点时，系统直接弹出包含历史文化介绍的通知即可完成信息展示，整个流程不需要网络请求和云端参与。端侧GNSS围栏开发指导请参考[端侧GNSS围栏开发指导](../harmonyos-guides/geofence-guidelines.md)。

**Q：围栏后台唤醒能力的申请条件是什么？**

**A：**围栏后台唤醒能力属于位置敏感且受控开放的系统能力，开通条件要求较严格，主要面向具备明确位置触发刚需、一定用户规模及稳定运营能力的核心场景。可参考审核意见评估应用是否符合开放范围。

**Q：是否可以不上架测试验证围栏后台唤醒能力？**

**A：**申请权限成功后，应用调试阶段即可使用该能力。若无需开通围栏后台唤醒能力，也可使用地理围栏基础能力触发围栏进出事件：应用在线时可以调用回调函数实现逻辑处理，应用不在线时可以发送进出围栏通知，点击通知实现相关逻辑处理。具体操作指导见[端侧GNSS围栏开发指导](../harmonyos-guides/geofence-guidelines.md)。

**Q：使用geoLocationManager.on('gnssFenceStatusChange')监听地理围栏时围栏反复触发，是否需要应用侧做防抖处理？**

**A：**需要应用侧做防抖处理。[geoLocationManager.on('gnssFenceStatusChange')](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerongnssfencestatuschange)接口通过transition参数区分GEOFENCE\_TRANSITION\_ENTER(进入围栏)和GEOFENCE\_TRANSITION\_EXIT(退出围栏)，逐事件上报，没有内置"连续N点确认""滞回半径""冷却时间"等机制，防抖责任在应用侧。在GNSS弱场环境(如建筑遮挡、多径反射)下，定位点会来回漂移，导致反复跨越围栏边界触发事件。建议采用以下三层防抖策略：

* 停留确认(时间窗去抖)：收到"进入"事件后不立即触发业务逻辑，启动确认窗口(建议30s~2min，按业务节奏调整)；窗口内又收到"离开"则取消计时；窗口结束仍未离开才判定为真实进入。
* 双半径滞回：进入判定用小半径R1，离开判定用大半径R2(如R1=100m、R2=200m)，定位点在R1~R2之间抖动时不触发新事件。
* 提醒冷却时间：同一围栏的提醒设最小间隔(如30分钟)，配合事件幂等去重。围栏半径小于100米属于过小(低于GNSS漂移范围)，建议在此基础上加大，并可将围栏中心往目标区域内侧偏移，让边界落在滞回安全区内。

**Q：Beacon围栏后台唤醒功能申请成功后如何使用？**

**A：**申请成功后，使用[geoLocationManager.on('gnssFenceStatusChange')](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerongnssfencestatuschange)接口添加围栏，调用时需传入requestInfo（围栏信息）和wantAgentObj（WantAgent对象），即geoLocationManager.on('gnssFenceStatusChange', requestInfo, wantAgentObj)。地理围栏使用GPS信号监听，室内无GPS信号，建议添加围栏后在室外进行围栏边界进出测试。

对于Beacon围栏，使用[geoLocationManager.addBeaconFence](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanageraddbeaconfence20)接口（从API version 20开始支持）添加围栏。Beacon围栏通过蓝牙Beacon广播实现虚拟围栏功能，当设备扫描到匹配的Beacon广播时视为进入围栏，持续一段时间扫描不到时视为离开围栏。系统通过[FenceExtensionAbility](../harmonyos-references/js-apis-app-ability-fenceextensionability.md)的[onFenceStatusChange](../harmonyos-references/js-apis-app-ability-fenceextensionability.md#onfencestatuschange)回调将事件交付给应用，即使应用进程未在前台运行也能收到。围栏场景不需要应用自己持续扫描蓝牙，由系统在底层进行低功耗扫描。

前置条件：

* 接口版本：addBeaconFence、removeBeaconFence、isBeaconFenceSupported均从API version 20开始提供。
* 权限：需要申请ohos.permission.APPROXIMATELY\_LOCATION权限，设备蓝牙开关必须处于打开状态，否则添加围栏会失败（错误码3501600）。
* 能力检查：调用[isBeaconFenceSupported](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerisbeaconfencesupported20)确认当前设备支持Beacon围栏。
* 后台唤醒：若希望应用退后台甚至进程被杀后仍能被围栏事件唤醒，需要在HarmonyOS 开发者中心的"项目设置 > 开放能力管理"中，为定位服务申请"围栏后台唤醒"开放能力。

  实现步骤如下：

  第一步，创建FenceExtensionAbility用于接收进入/离开事件并发通知：

  ```ts
  import { FenceExtensionAbility, geoLocationManager } from '@kit.LocationKit';
  import { wantAgent, Want } from '@kit.AbilityKit';
  import { notificationManager } from '@kit.NotificationKit';

  export default class MyFenceExtensionAbility extends FenceExtensionAbility {
    async onFenceStatusChange(transition: geoLocationManager.GeofenceTransition,
      additions: Record<string, string>): Promise<void> {
      super.onFenceStatusChange(transition, additions);
      // transition中包含围栏事件信息，可据此判断是进入还是离开
      console.info(`onFenceStatusChange: ${JSON.stringify(transition)}`);
      // 构造点击通知后拉起应用入口的WantAgent
      let wantAgentInfo: wantAgent.WantAgentInfo = {
        wants: [
          {
            bundleName: 'com.example.myapp',
            abilityName: 'EntryAbility'
          } as Want
        ],
        actionType: wantAgent.OperationType.START_ABILITY,
        requestCode: 100
      };
      let wantAgentObj = await wantAgent.getWantAgent(wantAgentInfo);
      let notificationRequest: notificationManager.NotificationRequest = {
        id: 1,
        content: {
          notificationContentType: notificationManager.ContentType.NOTIFICATION_CONTENT_BASIC_TEXT,
          normal: {
            title: '围栏提醒',
            text: `围栏事件: ${JSON.stringify(transition)}`
          }
        },
        notificationSlotType: notificationManager.SlotType.CONTENT_INFORMATION,
        wantAgent: wantAgentObj
      };
      // 发布通知，用户点击通知可回到应用
      notificationManager.publish(notificationRequest);
    }

    onDestroy(): void {
      super.onDestroy();
      console.info('MyFenceExtensionAbility onDestroy');
    }
  }
  ```

  在module.json5中注册该扩展组件，type必须为fence：

  ```json
  {
    "module": {
      "extensionAbilities": [
        {
          "name": "MyFenceExtensionAbility",
          "srcEntry": "./ets/fenceextensionability/MyFenceExtensionAbility.ets",
          "description": "$string:fence_desc",
          "type": "fence",
          "exported": false
        }
      ]
    }
  }
  ```

  第二步，在页面中添加Beacon围栏：

  ```ts
  import { geoLocationManager } from '@kit.LocationKit';
  import { BusinessError } from '@kit.BasicServicesKit';

  @Entry
  @Component
  struct BeaconFencePage {
    private fenceId: number = -1;

    build() {
      Column() {
        Button('添加Beacon围栏')
          .onClick(() => {
            this.addBeaconFence();
          })
        Button('删除Beacon围栏')
          .margin({ top: 12 })
          .onClick(() => {
            this.removeBeaconFence();
          })
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }

    addBeaconFence(): void {
      // 先检查设备是否支持Beacon围栏
      if (!geoLocationManager.isBeaconFenceSupported()) {
        console.error('当前设备不支持Beacon围栏');
        return;
      }
      // 构造Beacon围栏信息：通过厂商ID和厂商广播数据匹配目标Beacon
      let manufactureData: geoLocationManager.BeaconManufactureData = {
        manufactureId: 0x00E0,
        manufactureData: new ArrayBuffer(0),
        manufactureDataMask: new ArrayBuffer(0)
      };
      let beaconFence: geoLocationManager.BeaconFence = {
        identifier: 'my_beacon_fence_001',
        beaconFenceInfoType: geoLocationManager.BeaconFenceInfoType.MANUFACTURE_DATA,
        manufactureData: manufactureData
      };
      let request: geoLocationManager.BeaconFenceRequest = {
        beacon: beaconFence,
        fenceExtensionAbilityName: 'MyFenceExtensionAbility'
      };
      try {
        geoLocationManager.addBeaconFence(request).then((id: number) => {
          this.fenceId = id;
          console.info(`addBeaconFence success, fenceId: ${id}`);
        }).catch((err: BusinessError) => {
          console.error(`addBeaconFence failed, code: ${err.code}, message: ${err.message}`);
        });
      } catch (error) {
        let err = error as BusinessError;
        console.error(`addBeaconFence throw, code: ${err.code}, message: ${err.message}`);
      }
    }

    removeBeaconFence(): void {
      try {
        geoLocationManager.removeBeaconFence().then(() => {
          console.info('removeBeaconFence success');
        }).catch((err: BusinessError) => {
          console.error(`removeBeaconFence failed, code: ${err.code}, message: ${err.message}`);
        });
      } catch (error) {
        let err = error as BusinessError;
        console.error(`removeBeaconFence throw, code: ${err.code}, message: ${err.message}`);
      }
    }
  }
  ```

其中manufactureData和manufactureDataMask为ArrayBuffer，需按Beacon广播协议填充，掩码用于指定广播数据中哪些字节参与匹配。[removeBeaconFence](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerremovebeaconfence20)不传参数时删除当前应用添加的全部Beacon围栏。围栏回调中只做轻量处理（记录事件、发通知），不要在回调里做耗时操作。Beacon围栏依赖系统底层扫描，受蓝牙广播环境影响可能出现事件抖动，业务侧可结合时间做简单防抖。

**Q：地理围栏功能依赖真实位置变化，开发和测试过程不够便捷，如何便捷地测试地理围栏的进入、离开、停留等触发场景？**

**A：**从26.0.0版本开始，新增[位置模拟](../harmonyOS-guides/ide-mock-location.md)能力，支持Manual和Replay两种模式，可配合GPX文件模拟位置变化来测试地理围栏的ENTER（进入）、EXIT（离开）、DWELL（停留）等触发场景，无需实地移动。操作步骤如下：

* 确保DevEco Studio版本≥26.0.0，通过USB或Wi-Fi连接真机（系统API 26.0.0+），或使用模拟器。
* 使用[geoLocationManager.addGnssGeofence()](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanageraddgnssgeofence12)创建地理围栏，记录围栏中心坐标和半径。
* 根据围栏中心和半径，计算围栏内部点和外部点的经纬度。
* 打开位置模拟窗口（菜单栏View>Tool Windows>Device File Browser>位置模拟按钮）。
* 使用Manual模式设置围栏内部点坐标，触发ENTER事件；保持位置不动一段时间，触发DWELL事件；切换为围栏外部点坐标，触发EXIT事件。
* 或使用Replay模式导入GPX文件，构造"外部→内部→停留→外部"的轨迹，设置时间间隔后点击Apply，一次性覆盖全部触发场景。
* 如需取消位置模拟，将Virtual location去勾选，即可恢复使用设备的真实地理位置。模拟器也提供GPS位置模拟能力，支持手动设置经纬度、导入GPX文件轨迹模拟等，具体参考[模拟器扩展能力](../harmonyos-guides/ide-emulator-more-features.md#section81566471211)。

**Q：Beacon围栏添加和删除时常见的错误码有哪些？**

**A：**Beacon围栏添加和删除时常见的错误码如下：

* 3501600：蓝牙开关未打开导致添加失败，需引导用户开启蓝牙。
* 3501601：Beacon围栏总数超过上限，需先删除多余围栏。
* 3501602：删除时传入的围栏信息不正确。
* 3501603：系统中已存在相同的围栏请求（重复添加），需先删除旧围栏再添加。
