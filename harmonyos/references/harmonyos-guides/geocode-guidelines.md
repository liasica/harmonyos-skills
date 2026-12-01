---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/geocode-guidelines
title: 正地理编码与逆地理编码开发指导
breadcrumb: 指南 > 应用服务 > Location Kit（位置服务） > 正地理编码与逆地理编码开发指导
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:40+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:918477cf41ecd2912b85e0fdd14b8b3bc422a7645109d1430ba2bb2e8e300a21
---

## 场景概述

使用经纬度坐标描述一个位置，非常准确，但是并不直观，面向用户表达并不友好。系统向开发者提供了以下两种转化能力。

* 正地理编码：将地理编码转化为具体经纬度坐标。
* 逆地理编码：将具体的经纬度坐标转化为地理编码。

其中地理编码包含多个属性来描述位置信息，包括国家、行政区划、街道、门牌号、地址描述等等，这样的信息更便于用户理解。

## 接口说明

进行经纬度坐标和地理编码的相互转化，所使用的接口说明如下，详细信息参见Location Kit API参考：[@ohos.geoLocationManager (位置服务)](../harmonyos-references/js-apis-geolocationmanager.md)。

| 接口名 | 功能描述 |
| --- | --- |
| [isGeocoderAvailable(): boolean](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagerisgeocoderavailable) | 判断地理编码与逆地理编码服务是否可用。 |
| [getAddressesFromLocation(request: ReverseGeoCodeRequest, callback: AsyncCallback<Array<GeoAddress>>): void](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagergetaddressesfromlocation) | 调用逆地理编码服务，将坐标转换为地理描述，使用callback回调异步返回结果。 |
| [getAddressesFromLocationName(request: GeoCodeRequest, callback: AsyncCallback<Array<GeoAddress>>): void](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagergetaddressesfromlocationname) | 调用地理编码服务，将地理描述转换为具体坐标，使用callback回调异步返回结果。 |

## 开发步骤

**说明** 

正地理编码与逆地理编码功能需要访问后端服务，请确保设备联网，以进行信息获取。

1. 导入geoLocationManager模块，所有与正地理编码和逆地理编码能力相关的功能API，都是通过该模块提供的。

   ```typescript
   import { geoLocationManager } from '@kit.LocationKit';
   ```
2. 定义地理编码参数。

   ```typescript
   let latitude: number = 31.12;
   let longitude: number = 121.11;
   let description: string = '上海市浦东新区张江路';
   ```
3. 查询正地理编码与逆地理编码服务是否可用。

   * 调用isGeocoderAvailable查询正地理编码与逆地理编码服务是否可用，如果服务可用再继续进行步骤3。如果服务不可用，说明该设备不具备地理编码与逆地理编码能力，请勿使用相关接口。

     ```typescript
     try {
       let isAvailable = geoLocationManager.isGeocoderAvailable();
       if (!isAvailable) {
           console.error('current device do not support geocoder');
       }
       // ...
     } catch (err) {
       console.error('errCode:' + err.code + ', message:'  + err.message);
       // ...
     }
     ```
4. 获取转化结果。

   * 调用getAddressesFromLocation，把经纬度坐标转化为与此坐标匹配的[GeoAddress](../harmonyos-references/js-apis-geolocationmanager.md#geoaddress)（地理编码地址信息）列表。

     ```typescript
     let reverseGeocodeRequest: geoLocationManager.ReverseGeoCodeRequest = {'latitude': latitude, 'longitude': longitude, 'maxItems': 1};
     try {
       if (geoLocationManager.isGeocoderAvailable()) {
         geoLocationManager.getAddressesFromLocation(reverseGeocodeRequest, (err,data) => {
           if (err) {
             console.error('getAddressesFromLocation errCode:' + err.code + ', message:'  + err.message);
           } else {
             console.info('getAddressesFromLocation data: ' + JSON.stringify(data));
           }
           // ...
         });
       }
     } catch (err) {
       console.error('errCode:' + err.code + ', message:'  + err.message);
       // ...
     }
     ```
   * 调用getAddressesFromLocationName把地理编码（即位置信息）转化为经纬度坐标。

     ```typescript
     let geocodeRequest: geoLocationManager.GeoCodeRequest = {'description': description, 'maxItems': 1};
     try {
       if (geoLocationManager.isGeocoderAvailable()) {
         geoLocationManager.getAddressesFromLocationName(geocodeRequest, (err, data) => {
           if (err) {
             console.error('getAddressesFromLocationName errCode:' + err.code + ', message:'  + err.message);
           } else {
             console.info('getAddressesFromLocationName data: ' + JSON.stringify(data));
           }
           // ...
         });
       }
     } catch (err) {
         console.error('errCode:' + err.code + ', message:'  + err.message);
         // ...
     }
     ```

     应用可以获得与位置信息相匹配的[GeoAddress](../harmonyos-references/js-apis-geolocationmanager.md#geoaddress)（地理编码地址信息）列表，其中包含对应的坐标数据。

     如果需要查询的位置信息可能出现多地重名的请求，可以设置[GeoCodeRequest](../harmonyos-references/js-apis-geolocationmanager.md#geocoderequest)，通过设置一个经纬度范围，以高效地获取期望的准确结果。
