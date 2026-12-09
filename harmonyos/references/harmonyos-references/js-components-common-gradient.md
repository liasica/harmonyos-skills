---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-common-gradient
title: 渐变样式
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Full） > 组件通用信息 > 渐变样式
category: harmonyos-references
scraped_at: 2026-12-09T12:40:50+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:d4bf0c168066dbb05b58e4c32579671af20fafbb44204503207e4ab98b5e4b60
---

**说明** 

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

组件普遍支持在style或css中设置可以平滑过渡两个或多个指定的颜色。

开发框架支持线性渐变（linear-gradient）和重复线性渐变（repeating-linear-gradient）两种渐变效果。

## 线性渐变/重复线性渐变

使用渐变样式，需要定义过渡方向和过渡颜色。

### 过渡方向

通过direction或者angle指定过渡方向。

* direction：指定方向进行渐变。
* angle：指定角度进行渐变。

```js
// xxx.js
background: linear-gradient(direction/angle, color, color, ...);
background: repeating-linear-gradient(direction/angle, color, color, ...);
```

### 过渡颜色

支持以下四种方式：#ff0000、#ffff0000、rgb(255, 0, 0)、rgba(255, 0, 0, 1)，需要指定至少两种颜色。

**参数：**

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| direction | to <side-or-corner> <side-or-corner> = [left | right] | [top | bottom] | to bottom (由上到下渐变) | 否 | 指定过渡方向，如：to left (从右向左渐变) ；或者  to bottom right (从左上角到右下角)。 |
| angle | <deg> | 180deg | 否 | 指定过渡方向，以元素几何中心为坐标原点，水平方向为X轴，angle指定了渐变线与Y轴的夹角（顺时针方向）。 |
| color | <color> [<length>|<percentage>] | - | 是 | 定义使用渐变样式区域内颜色的渐变效果。 |

**示例：**

1. 默认渐变方向为从上向下渐变。

   ```css
   #gradient {
     height: 300px;
     width: 600px;
     /* 从顶部开始向底部由红色向绿色渐变 */
     background: linear-gradient(red, #00ff00);
   }
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/jVQM0a_0TPKS8slW-SWgeA/zh-cn_image_0000002829749377.png?HW-CC-KV=V1&HW-CC-Date=20261209T044050Z&HW-CC-Expire=31536000000&HW-CC-Sign=72872DFE2B1A7058A89041925FEE8A93CB6E4CB6BA35708D350BFE29EBC18330)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255,0,0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/40hN9WT-TdqYqa6HC9O5ZA/zh-cn_image_0000002801309526.png?HW-CC-KV=V1&HW-CC-Date=20261209T044050Z&HW-CC-Expire=31536000000&HW-CC-Sign=407CDBCEA6B1A1FE35E4A1B0D369747FCAB693170F986A28B35CB913D02D93E5)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255,0,0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/UsWV3aJrT5eonwjiM3imHg/zh-cn_image_0000002801149580.png?HW-CC-KV=V1&HW-CC-Date=20261209T044050Z&HW-CC-Expire=31536000000&HW-CC-Sign=C367BDBA892E6302D7E940AA106C11F9C5A1F09550F98BCC0106447B503B2F76)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30px（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30px,rgba(0, 0, 255, .5) 60px);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e0/v3/_ocQ2faTS-GzbUMa-yakpA/zh-cn_image_0000002829709435.png?HW-CC-KV=V1&HW-CC-Date=20261209T044050Z&HW-CC-Expire=31536000000&HW-CC-Sign=B32952F3193323B8D4FB6E91A850E864B961D11748F8EFCE2EB7F75051FFBEDF)
