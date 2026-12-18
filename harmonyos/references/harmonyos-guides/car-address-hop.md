---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/car-address-hop
title: 地址流转至车机
breadcrumb: 指南 > 系统 > 硬件 > Car Kit（车服务） > 实现车机导航流转 > 地址流转至车机
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:56+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:564517e93e7fa1f81bb76b959e86aba4bd29be4a19ba617440360b89dcbd068d
---

将手机应用的地址文本流转至车机指定地图应用的能力。

## 场景介绍

碰一碰地址流转：用户在手机地址文本页面与车机中控屏指定区域碰一碰后，将手机上的地址数据流转至车机的地图应用，发起地址搜索。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/lekr5KNiQ1OrkTYmP5De8g/zh-cn_image_0000002810524344.png?HW-CC-KV=V1&HW-CC-Date=20261218T232756Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1AB7C5B4EA82261BCB362D0B8BB563BC1989C57A50748F9EB01F29966EE37DA)

## 接口说明

| 接口名 | 描述 |
| --- | --- |
| [accessibilityTextHint](../harmonyos-references/ts-universal-attributes-accessibility.md#accessibilitytexthint12)(value: string): T | 设置辅助功能文本提示。 |

### 参数value说明

value是一个Json格式的字符串，具体属性说明如下：

| 属性 | 描述 |
| --- | --- |
| type | 文本类型，必须是“**location**”。 |
| groupId | 地址编组ID，用于多个Text文本分组，同一组的地址文本流转到车机后会自动拼接到一起。 |
| index | 地址索引，用来标识同一组地址文本的顺序。同一组的地址文本流转到车机后会按照index由小到大拼接成一个完整地址。  例如：'XXX街道' + 'XXX商场' = 'XXX街道XXX商场' |

给手机地址文本（Text）设置accessibilityTextHint属性后即可使用地址流转能力。

## 开发步骤

1. 能力配置。

   碰一碰地址流转场景下，metadata的name取值为carHopCapability，value取值应为**carHopAddress**，具体配置请参考[配置能力](car-preparations.md#配置能力)。示例代码如下所示：

   ```typescript
   "metadata": [
     {
       "name": "carHopCapability",
       "value": "carHopAddress"
     }
   ]
   ```
2. 定义accessibilityTextHint的value值。

   ```typescript
   const hintContentValue = JSON.stringify({
     type: 'location', // 类型，必须是 'location'
     groupId: 1, // 分组id
     index: 2 // 索引
   });
   ```
3. 给地址文本设置accessibilityTextHint属性。

   ```typescript
   Text('xxx一路')
     .fontSize(20)
     .fontWeight(FontWeight.Bold)
     .accessibilityTextHint(hintContentValue)

   // 单地址场景
   Text('xxx二路')
     .accessibilityTextHint(JSON.stringify({ type: 'location' }))

   // 多地址场景
   Text('xxx商场')
     .accessibilityTextHint(JSON.stringify({ type: 'location', groupId: 1, index: 1, }))
   Text('xxx街')
     .accessibilityTextHint(JSON.stringify({ type: 'location', groupId: 1, index: 0, }))
   ```
