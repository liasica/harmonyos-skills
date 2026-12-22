---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/location-kit-troubleshooting-0004
title: 获取当前海拔高度信息失败
breadcrumb: FAQ > 应用服务开发 > 位置服务（Location Kit） > 故障排查 > 获取当前海拔高度信息失败
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:02+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:68498efefdb7e49b2fd3f0ac7387e624bf3fabd45c8ebbeb21333b174b4f62cc
---

## 问题现象

打开应用进入相关海拔信息显示的页面，无法获取相应的海拔高度信息（或者海拔高度信息与实际高度不符）。

使用持续定位API获取定位点时，在室内环境下获取的海拔高度值为0，altitudeAccuracy也返回0。

## 定位过程

打开应用进入海拔高度信息页面，分析海拔信息来源。主要分为位置服务、传感器服务和地图服务。

1. 海拔信息来源由位置服务提供，查看位置请求参数相关设置是否正确，主要查看[LocationRequestPriority](../harmonyos-references/js-apis-geolocationmanager.md#locationrequestpriority)优先级信息是否设置正确，也可以根据[位置服务错误码](../harmonyos-references/errorcode-geolocationmanager.md)分析。

   **说明** 

   请求参数中[LocationRequestPriority](../harmonyos-references/js-apis-geolocationmanager.md#locationrequestpriority)优先级信息设置：ACCURACY任何时候都能获取海拔高度，FIRST\_FIX在室外环境能够获取海拔信息，LOW\_POWER无法获取海拔信息。主要原因是部分场地GPS信号弱，优先级信息可以合理的协调多种定位技术。
2. 海拔信息来源由传感器服务提供，主要根据[传感器错误码](../harmonyos-references/errorcode-sensor.md)分析得出结论，同时查看getGeomagneticInfo和getDeviceAltitude接口API是否设置正确。
3. 海拔信息来源由地图服务提供，检查通过[setAltitude](../doccenter-references/api/map-map-marker.md#setaltitude)正确设置海拔信息。

## 分析结论

* 场景一：

  应用的海拔信息由位置服务提供。由于室内没有GPS信号，同时请求参数中[LocationRequestPriority](../harmonyos-references/js-apis-geolocationmanager.md#locationrequestpriority)优先级信息等设置不对，导致获取海拔信息失败。室内环境下建筑物遮挡GNSS卫星信号，系统自动回退到网络定位（基站/WLAN/蓝牙），而网络定位仅支持二维定位（经纬度），无法计算海拔高度，因此altitude返回0。其中altitude为0、altitudeAccuracy为0是"本条位置不含高度信息"的标志值，并非真实高度为0，代码中应过滤此类数据。
* 场景二：

  应用的海拔信息由传感器服务提供：

  1. 错误码14500102：设备不支持导致获取海拔信息失败，当调用GetSingleSensor接口时，若设备不支持该传感器，会报此错误码。
  2. 错误码14500101：传感器服务异常导致获取海拔信息失败，当调用Sensor模块on、once、off接口时，若hdi服务异常，会报此错误码。

* 场景三：应用的海拔信息由地图服务提供。由于未正确调用setAltitude设置Marker点的海拔信息，导致后续通过getAltitude获取海拔信息失败。

## 修改建议

* 场景一：[LocationRequestPriority](../harmonyos-references/js-apis-geolocationmanager.md#locationrequestpriority)设置为ACCURACY任何时候都能获取海拔高度，FIRST\_FIX在室外环境能够获取海拔信息，LOW\_POWER无法获取海拔信息。根据实际业务需求，动态调整优先级设置，以平衡准确性、速度和功耗，在无法获取海拔信息时（如室内），提供友好的提示，帮助用户理解当前情况。

  在室内等GNSS信号不可用的场景下，可通过设备内置气压传感器估算海拔高度。在geoLocationManager.on('locationChange')回调中，通过[LocationSourceType](../harmonyos-references/js-apis-geolocationmanager.md#locationsourcetype12)判断当前定位来源类型：值为1（GNSS）时altitude可靠，直接使用；值为2（NETWORK）或3（INDOOR）时altitude不可靠，使用气压传感器估算海拔。调用[sensor.on(SensorId.BAROMETER)](../harmonyos-references/js-apis-sensor.md#sensoronsensoridbarometer9)监听气压传感器数据，使用国际标准大气压公式计算海拔：altitude = 44330×(1 - (pressure / 1013.25) ^ (1/5.255))，其中pressure为传感器返回的当前大气压（hPa），1013.25为标准海平面气压。

  ```ts
  import { geoLocationManager } from '@kit.LocationKit';
  import { sensor } from '@kit.SensorServiceKit';

  let currentAltitude: number = 0;
  let isGnssAvailable: boolean = false;

  // 监听气压传感器，估算海拔
  sensor.on(sensor.SensorId.BAROMETER, (data: sensor.BarometerResponse) => {
    // 标准海平面气压
    const STANDARD_PRESSURE = 1013.25;
    const barometerAltitude = 44330 * (1 - Math.pow(data.pressure / STANDARD_PRESSURE, 1 / 5.255));
    if (!isGnssAvailable) {
      currentAltitude = barometerAltitude;
      console.info(`气压估算海拔: ${currentAltitude.toFixed(1)} m`);
    }
  });

  // locationRequest为位置请求参数，需根据业务需求配置
  geoLocationManager.on('locationChange', locationRequest, (location: geoLocationManager.Location) => {
    if (location.locationSourceType === 1) {
      // GNSS定位，altitude可靠
      isGnssAvailable = true;
      currentAltitude = location.altitude;
      console.info(`GNSS海拔: ${currentAltitude} m`);
    } else {
      // 网络定位/室内定位，altitude为0不可靠，使用气压传感器估算
      isGnssAvailable = false;
      console.info('非GNSS定位，altitude不可靠，已切换为气压传感器估算');
    }
  });
  ```

  在回调中校验高度精度，丢弃无高度信息和低精度的数据。以altitudeAccuracy收敛到10米以内作为高度可用判据，收敛前业务上可先展示"高度获取中"状态。

  ```ts
  import { geoLocationManager } from '@kit.LocationKit';

  // request为位置请求参数，需根据业务需求配置
  geoLocationManager.on('locationChange', request, (location: geoLocationManager.Location) => {
    // altitudeAccuracy为0表示本条位置不含高度信息（网络/缓存定位），直接丢弃
    if (location.altitudeAccuracy <= 0 || location.altitudeAccuracy > 20) {
      console.info(`高度精度不足(${location.altitudeAccuracy})，丢弃`);
      return;
    }
    // altitudeAccuracy收敛到10米内后高度才可用
    console.info(`可用高度: ${location.altitude}, 精度: ${location.altitudeAccuracy}`);
  });
  ```

  修复订阅泄漏：将回调保存为成员变量，获取到首个有效结果后调用[geoLocationManager.off](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerofflocationchange)取消订阅，重复点击前先取消旧订阅。

  ```ts
  import { geoLocationManager } from '@kit.LocationKit';

  class LocationManager {
    private cacheLocationCallback = (location: geoLocationManager.Location): void => {
      if (location.altitudeAccuracy <= 0 || location.altitudeAccuracy > 20) {
        return;
      }
      if (location.altitudeAccuracy <= 10) {
        // 获取到首个有效高度后取消订阅
        geoLocationManager.off('locationChange', this.cacheLocationCallback);
      }
    };

    getPreLocationPosition(): void {
      // 先取消旧订阅，避免多次点击叠加回调
      try {
        geoLocationManager.off('locationChange', this.cacheLocationCallback);
      } catch (err) {
        // ...
      }
      let request: geoLocationManager.ContinuousLocationRequest = {
        'interval': 5,
        'locationScenario': geoLocationManager.UserActivityScenario.NAVIGATION
      };
      geoLocationManager.on('locationChange', request, this.cacheLocationCallback);
    }
  }
  ```

  针对室内高度波动，可对高度序列做滑动中值滤波，并在室外开阔地带验证收敛后的高度值。如业务需要室内楼层级的定位精度，可评估申请"室内高精度定位"开放能力（约10~20米精度并支持楼层识别）。
* 场景二：
  1. 增加合理提示，或者在无法通过传感器获取海拔信息时，尽量提供替代方案，例如使用[Location Kit（位置服务）](../harmonyos-guides/location-kit-intro.md)获取。
  2. 增设定时重试操作，如间隔1s或者按照指数增长间隔重试。连续重试3次不可用则停止尝试，期间可优先尝试获取器件列表方式进一步获取设备可用性。
* 场景三：

  在调用getAltitude获取Marker点的海拔信息前，确保已通过setAltitude传入正确的海拔值。
