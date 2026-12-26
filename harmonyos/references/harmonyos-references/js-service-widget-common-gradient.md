---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-service-widget-common-gradient
title: 渐变样式
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > JS服务卡片UI组件 > 组件通用信息 > 渐变样式
category: harmonyos-references
scraped_at: 2026-12-27T07:30:52+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:8843b87bac3438d6311a39d3eeea7a45082bbe2c2e4e960426911a2a058946ba
---

组件普遍支持在style或css中设置渐变样式，可以平稳过渡两个或多个指定的颜色。

**说明** 

从API version 8开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

开发框架支持线性渐变 (linear-gradient)和重复线性渐变 (repeating-linear-gradient)两种渐变效果。

## 线性渐变/重复线性渐变

使用渐变样式，需要定义过渡方向和过渡颜色。

### 过渡方向

通过direction或者angle指定过渡方向。

* direction：进行方向渐变。
* angle：进行角度渐变。

```css
background: linear-gradient(direction/angle, color, color, ...);
background: repeating-linear-gradient(direction/angle, color, color, ...);
```

### 过渡颜色

支持以下四种方式：#ff0000、#ffff0000、rgb(255, 0, 0)、rgba(255, 0, 0, 1)，需要指定至少两种颜色。

**参数：**

| 名称 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| direction | to <side-or-corner> <side-or-corner> = [left | right] || [top | bottom] | to bottom (由上到下渐变) | 否 | 指定过渡方向，如：to left (从右向左渐变) ，或者to bottom right (从左上角到右下角)。 |
| angle | <deg> | 180deg | 否 | 指定过渡方向，以元素几何中心为坐标原点，水平方向为X轴，angle指定了渐变线与Y轴的夹角(顺时针方向)。 |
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/vvB9w9ylSEaFF1H5sk9jVQ/zh-cn_image_0000002843860435.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=E84114A1F2D4AFDA18DBE073E53A622DE8B65AD03F538962C6F5B25E9A9BCB0E)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255, 0, 0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/Baby6vMhSkSuwmgMT0TZ4Q/zh-cn_image_0000002843780455.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BA9DE1AB86D04C0CAC4D5D7C826EC7D4EBA5EB22BCBA946BAB92B69783CAB8B)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255, 0, 0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/sNftybvfSwqiuEWSqqtvtg/zh-cn_image_0000002815740666.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=42530F394840321DCEDC5303042D1D599E86BE2A5CB1ECD6F4EBDB50DB80F023)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30vp（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30vp,rgba(0, 0, 255, .5) 60vp);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/QNr06fLIRBaibXtZZZELSA/zh-cn_image_0000002815580696.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=968F5E6B600489E1202091379A87AF5011C6932A81F22AAB0D5F72E0ADE25365)
