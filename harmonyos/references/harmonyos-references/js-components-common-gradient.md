---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-common-gradient
title: 渐变样式
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Full） > 组件通用信息 > 渐变样式
category: harmonyos-references
scraped_at: 2026-12-27T07:30:47+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:b15891d67d12d91559d29d54f7139ebb124ac286ea7864567b49ee163f15a06e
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c9/v3/WUL_y24uQX6IYCqxTJg6iw/zh-cn_image_0000002815580446.png?HW-CC-KV=V1&HW-CC-Date=20261226T233047Z&HW-CC-Expire=31536000000&HW-CC-Sign=68689B34D8C73D61D7963B274D82C26503EDC8A8BA528DB0616CE63843E18E51)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255,0,0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/wSygntUxSBqWWt27EHF1mg/zh-cn_image_0000002843860187.png?HW-CC-KV=V1&HW-CC-Date=20261226T233047Z&HW-CC-Expire=31536000000&HW-CC-Sign=84BBF395ED4856C000D7956C27CF2FC239C97DFDDAE1F85E08F43D3E4D7FCB2E)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255,0,0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/FkVKioVFRuGk4YgMiERtAA/zh-cn_image_0000002843780207.png?HW-CC-KV=V1&HW-CC-Date=20261226T233047Z&HW-CC-Expire=31536000000&HW-CC-Sign=427258E5A75348480ADC33F84C9519A6BD4F88E33A880E28EEDD6A605B1D6117)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30px（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30px,rgba(0, 0, 255, .5) 60px);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/oTrIyGf5QwCL4KZn_RTvnQ/zh-cn_image_0000002815740418.png?HW-CC-KV=V1&HW-CC-Date=20261226T233047Z&HW-CC-Expire=31536000000&HW-CC-Sign=A80FF65A9207F162CD8113FF7ABC8BD2B6177394A0DCC18A4B4B5914B8529D0C)
