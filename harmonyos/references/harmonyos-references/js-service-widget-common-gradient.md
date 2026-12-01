---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-service-widget-common-gradient
title: 渐变样式
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > JS服务卡片UI组件 > 组件通用信息 > 渐变样式
category: harmonyos-references
scraped_at: 2026-12-01T17:23:05+08:00
doc_updated_at: 2026-08-29
content_hash: sha256:6dface3b3eaf99b48018517d22218da3349e3f1e6db768cd963c9391c18f7ad6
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/e06BTqEGSvq0YW1EFy5RiA/zh-cn_image_0000002798154352.png?HW-CC-KV=V1&HW-CC-Date=20261201T092305Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B7E34B7C8064341A1B9D2C694F502E73D213E803FF9699CD93459FFE2311FF3)
2. 45度夹角渐变。

   ```css
   /* 45度夹角，从红色渐变到绿色 */
   background: linear-gradient(45deg, rgb(255, 0, 0),rgb(0, 255, 0));
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/57XbThXMRQacQkl97ko8Cw/zh-cn_image_0000002797994422.png?HW-CC-KV=V1&HW-CC-Date=20261201T092305Z&HW-CC-Expire=31536000000&HW-CC-Sign=BA11EBE4DFBCA92E7720D332747DF3C14A8B7E45A60722DB2375D2076086242E)
3. 设置方向从左向右渐变。

   ```css
   /* 从左向右渐变，在距离左边90px和距离左边360px (600*0.6) 之间270px宽度形成渐变 */
   background: linear-gradient(to right, rgb(255, 0, 0) 90px, rgb(0, 255, 0) 60%);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/g2Z_LSwbRcGBhROlsiDPzQ/zh-cn_image_0000002826634293.png?HW-CC-KV=V1&HW-CC-Date=20261201T092305Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DE91E036E594D419DE8FFD126E7EEDEED25A72A64C2154585A2702A1B3F7646)
4. 重复渐变。

   ```css
   /* 从左向右重复渐变，重复渐变区域30vp（60-30）透明度0.5 */
   background: repeating-linear-gradient(to right, rgba(255, 255, 0, 1) 30vp,rgba(0, 0, 255, .5) 60vp);
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/iOKezz7ITm6xHB5w5Is1uw/zh-cn_image_0000002826514353.png?HW-CC-KV=V1&HW-CC-Date=20261201T092305Z&HW-CC-Expire=31536000000&HW-CC-Sign=02E7B20289BA7F09120091EFE4E293405B4063130680C8CF7D3A78883E0BB4CA)
