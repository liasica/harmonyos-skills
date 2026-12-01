---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
title: CanvasRenderingContext2D对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Lite） > 画布组件 > CanvasRenderingContext2D对象
category: harmonyos-references
scraped_at: 2026-12-01T17:23:05+08:00
doc_updated_at: 2026-10-21
content_hash: sha256:d130dbfc2f5d8153fc4a7872728aa248d24ca2a438c0267ed5a5b10167ab8a41
---

使用CanvasRenderingContext2D在canvas画布组件上进行绘制，绘制对象可以是矩形、文本。

**说明** 

* 从API版本23开始，预览器已取消JS文件48KB的大小限制。对于API版本22及之前，JS文件大小不能超过48KB。
* 由于轻量级设备的资源受限，canvas能力不适用于需要进行重复绘制图形的场景（如不断旋转的指针、不断变幻位置的图形），大量的绘制指令会导致内存不足问题，不建议使用。如需实现组件的旋转或平移效果，可使用CSS动画，具体请参见[动画样式](js-lite-components-common-animation.md)。

**示例：**

```html
<!-- xxx.hml -->
<div>
    <canvas ref="canvas1" style="width: 200px; height: 150px; background-color: #ffff00;"></canvas>
    <input type="button" style="width: 180px; height: 60px;" value="fillStyle" onclick="handleClick" />
</div>
```

```javascript
// xxx.js
export default {
  handleClick() {
    const el = this.$refs.canvas1;
    const ctx = el.getContext('2d');
    ctx.beginPath();
    ctx.arc(100, 75, 50, 0, 6.28);
    ctx.stroke();
  },
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5a/v3/-SUc7ZNkRDmawiPmKUi2sQ/zh-cn_image_0000002798154344.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=733BFB3F09E30F6AFD33972FED237F1FB7ADDFB1CE55515479A81EB98307E3C8)

## fillRect()

填充一个矩形。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定矩形左上角点的x坐标。 |
| y | number | 指定矩形左上角点的y坐标。 |
| width | number | 指定矩形的宽度。 |
| height | number | 指定矩形的高度。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/RZpfJ9-0RWq1sJIeHL7dVQ/zh-cn_image_0000002797994414.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=86FC4348FBF0843E8C2E13F997DCF12292C083D1A489A1EC32311F9F35F40822)

```javascript
ctx.fillRect(20, 20, 200, 150);
```

## fillStyle

指定绘制的填充色。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| color | <color> | 设置填充区域的颜色。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/45nhu56BRt6CxFGHG0etLA/zh-cn_image_0000002826634285.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=0FC4432BA5E3FDC3BA3563C30AE59CE40253510C4EB70D0322AEC94ECDDF4305)

```javascript
ctx.fillStyle = '#0000ff';
ctx.fillRect(20, 20, 150, 100);
```

## strokeRect()

绘制具有边框的矩形，矩形内部不填充。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定矩形的左上角x坐标。 |
| y | number | 指定矩形的左上角y坐标。 |
| width | number | 指定矩形的宽度。 |
| height | number | 指定矩形的高度。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/4cf9X_i9TiCh14xo5Kf-wQ/zh-cn_image_0000002826514345.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=56453A4C9AC3D125B2C417A324560C88D6C0CEFA74BCDAA37DE9DF8807EA48B0)

```javascript
ctx.strokeRect(30, 30, 200, 150);
```

## fillText()

绘制填充类文本。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| text | string | 需要绘制的文本内容。 |
| x | number | 需要绘制的文本的左下角x坐标。 |
| y | number | 需要绘制的文本的左下角y坐标。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/Fgpo1qLQQ1e6x9QiO-1KgA/zh-cn_image_0000002798154346.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=77A87352AEBF3EEDB8F9AF2082953B583E10F48E1C0CC504B1AEF6F7E4D12886)

```javascript
ctx.font = '35px sans-serif';
ctx.fillText("Hello World!", 20, 60);
```

## lineWidth

指定绘制线条的宽度值。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| lineWidth | number | 设置绘制线条的宽度。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/AHQL6V11R0m_HxkbE3JZHQ/zh-cn_image_0000002797994416.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=27C54D53AE8AC37A6B85AD444AEE87D01285439DCBCD4F405AD2641CF612E6FE)

```javascript
ctx.lineWidth = 5;
ctx.strokeRect(25, 25, 85, 105);
```

## strokeStyle

设置描边的颜色。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| color | <color> | 指定描边使用的颜色 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/EkOOQsisSDm194TRO78jng/zh-cn_image_0000002826634287.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=311BF2B39F34A308A95E0EAC4F09D700BAD8F4AEF5F3D8A60F19C60DD4ADA48C)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/RPaRC7HRTiWhbtopf4OT8Q/zh-cn_image_0000002826514347.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B33B7DD39B1E70A4C00846DA878D4750060C0FDE62CFF05B73CC1CE99A1D74B)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()5+

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/_QfwCVGwToOrA4_4tFRMug/zh-cn_image_0000002798154348.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=852F06781387CBF7FBADBD0F5E1EA325B8F2E04AFAE28B846B744DAC13D404A1)

```javascript
ctx.beginPath();
ctx.lineWidth = 6;
ctx.strokeStyle = '#0000ff';
ctx.moveTo(15, 80);
ctx.lineTo(280, 80);
ctx.stroke();
```

### moveTo()5+

路径从当前点移动到指定点。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定位置的x坐标。 |
| y | number | 指定位置的y坐标。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/Ok4A4sLyTPiyrDfpnNp7zQ/zh-cn_image_0000002797994418.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D7A91C1E7EB178A3137E0E82B2952B91427240FB492CC10FB8F90E5092F3168)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### lineTo()5+

从当前点到指定点进行路径连接。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| x | number | 指定位置的x坐标。 |
| y | number | 指定位置的y坐标。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/8NBCmrRQSuyaOQ3QT9WELQ/zh-cn_image_0000002826634289.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=37FD43657C85DA05A34649FEC9460DE24D4F46F135DA34F7095329075E33C22A)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()5+

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/80ESElfBTcqArShB5ubQDA/zh-cn_image_0000002826514349.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=19B68DFE5B1875540370DB4E9EE3244D62A9694CD543DE465DDCA9DB605C110A)

```javascript
ctx.beginPath();
ctx.moveTo(30, 30);
ctx.lineTo(110, 30);
ctx.lineTo(70, 90);
ctx.closePath();
ctx.stroke();
```

## font

设置文本绘制中的字体样式。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| value | string | 字体样式支持：sans-serif, serif, monospace，该属性默认值为30px HYQiHei-65S。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/slmkdN_6Tqa7-ghGvI2hNQ/zh-cn_image_0000002798154350.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=36761AB8ECCC8D0B8EC36BCC30E35BEB729B1690D5543013624426E1B6629CB2)

```javascript
ctx.font = '30px sans-serif';
ctx.fillText("Hello World", 20, 60);
```

## textAlign

设置文本绘制中的文本对齐方式。

**参数：**

| 参数 | 类型 | 描述 |
| --- | --- | --- |
| align | string | 可选值为：  - left（默认）：文本左对齐；  - right：文本右对齐；  - center：文本居中对齐； |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3a/v3/1eGbgyCdRkaVp0O3zeoBIQ/zh-cn_image_0000002797994420.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6A8C1F527B953ECC74E9B646156744D5EEE8D7BA0D7EDBEBD3337603C7A2B3B)

```javascript
ctx.strokeStyle = '#0000ff';
ctx.moveTo(140, 10);
ctx.lineTo(140, 160);
ctx.stroke();

ctx.font = '18px sans-serif';

// Show the different textAlign values
ctx.textAlign = 'left';
ctx.fillText('textAlign=left', 140, 100);
ctx.textAlign = 'center';
ctx.fillText('textAlign=center',140, 120);
ctx.textAlign = 'right';
ctx.fillText('textAlign=right',140, 140);
```

## arc()5+

绘制弧线路径。

**参数：**

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| x | number | 是 | 弧线圆心的x坐标值，单位：vp。 |
| y | number | 是 | 弧线圆心的y坐标值，单位：vp。 |
| radius | number | 是 | 弧线的圆半径，单位：vp。 |
| startAngle | number | 是 | 弧线的起始弧度，单位：弧度。 |
| endAngle | number | 是 | 弧线的终止弧度，单位：弧度。 |
| anticlockwise | boolean | 否 | 是否逆时针绘制圆弧。  true：逆时针方向绘制弧线。  false：顺时针方向绘制弧线。  默认值：false。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/WhMH2FmYRim6tpMA7qU8UA/zh-cn_image_0000002826634291.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=2D53993FEC3E46DE9BF6F552E214E1DC67521EA733BBF1F9F0DF9BC0DAC6FC5F)

```javascript
ctx.beginPath();
ctx.arc(100, 75, 50, 0, 6.28);
ctx.stroke();
```

### rect()5+

创建矩形路径。

**参数：**

| 参数 | 类型 | 必填 | 描述 |
| --- | --- | --- | --- |
| x | number | 是 | 指定矩形的左上角x坐标值，单位：vp。 |
| y | number | 是 | 指定矩形的左上角y坐标值，单位：vp。 |
| width | number | 是 | 指定矩形的宽度，单位：vp。 |
| height | number | 是 | 指定矩形的高度，单位：vp。 |

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/hKzDIN0WSgOthVIYnizmHw/zh-cn_image_0000002826514351.png?HW-CC-KV=V1&HW-CC-Date=20261201T092304Z&HW-CC-Expire=31536000000&HW-CC-Sign=59ADEDE8B97EFDA6B0F4952131075B8B3FEC65DE7FCD4F5B3B236965A89F786B)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```
