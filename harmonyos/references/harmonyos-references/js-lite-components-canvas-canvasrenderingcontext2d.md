---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
title: CanvasRenderingContext2D对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Lite） > 画布组件 > CanvasRenderingContext2D对象
category: harmonyos-references
scraped_at: 2026-12-09T12:40:56+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:9afe8598fcf8a4cdb1e73c6b9644cf43acf3cb08f33f5467f6a00d75a2ecca5f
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/D_pvB_uzS9mgal_QL3mUOg/zh-cn_image_0000002801309766.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=8A8E59AE769974988FBD703CF91717485704B1A9F646B65901DC2F7B7D6DFCCD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/tsQumxdcTnGUO913ZPJt0A/zh-cn_image_0000002801149820.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=48DE9855A3970B0E7CE230688E247C0FDC9297F7871CE9ECB8CA4AEC33E4D1CD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/DLJk7uM0RC2kHMYUV54p2g/zh-cn_image_0000002829709675.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=DF0F8922A4C437C36ABE4D85940192528909D9B81041CD2FDF4791BB82896A0A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/KuCK-G1sR--iEKTp0e9gbw/zh-cn_image_0000002829749621.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=B17E34D18A9C973A55E0A0A2416833724539D00CD41F55169EBB7D0B56B604F5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6/v3/oKdqhW5VTVaXrVWIRnYDzQ/zh-cn_image_0000002801309768.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=D9A3D24838AD44844D4F347372D6E62125FDBBA519E24ADDA86130CF4797DED6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/Yt2Jfjf0SFCBavIeTI-3RA/zh-cn_image_0000002801149822.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1F6484E52FF59EC4C6A185146C6718FF8201E1D5ADA6F62BF2C41A9F22AD7F9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/nBZ7uB8SSw6Mw4BiSplKdg/zh-cn_image_0000002829709677.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=28DBC34B496191287E52F2E5225BFAE836B6C85134405475FDFF536E95E2B953)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/s1WU4GzCRoG3C9dpO-s3oQ/zh-cn_image_0000002829749623.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=F54117C0F1D85E325C7FD877DD98B7B7A4DD453D9C4D938FC96D0AC34EC017CE)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()5+

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cf/v3/ywiNI8VlSUaTupIUGjmmow/zh-cn_image_0000002801309770.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=A21219AA889F50ADFED17ECADA67C33DBA31AE6AA89A9EF7096A1FA40878F946)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/TO7FBcypTKecw7DECl46WA/zh-cn_image_0000002801149824.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=7404F9CDFFF2EDA2DED479E853DEF35AD13EA93CB508BE836FA9C645A9101684)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/aw9o5dmPRWmsnmbn6iqAyQ/zh-cn_image_0000002829709679.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5DEC7FB0C26F7A3C39E66B755E6EEF3EB544202478987B906B0D657F1E9E3AC)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()5+

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/GVVIhDlUTDSEqWV3Lb6YIw/zh-cn_image_0000002829749625.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=350494156ECB7A973C9A0B3D4BA2ABD90F2626276859B9C4C0C3310C7F5D8AA8)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/OH10oJEkSEGMrJzhASfQhw/zh-cn_image_0000002801309772.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=9201C48F92D5EAB5D4DB493DE48D1D13AA013F64C7CCD912F2EFA932861795A2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/22yzsC7jTiu_1s_R_wM9uw/zh-cn_image_0000002801149826.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=0518733AB85AD7588DD973445AD680D85EDACC7A2C7290A4C9EC5AD60D413A36)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/i3WjT2czQI6VLxFR4U6wcg/zh-cn_image_0000002829709681.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C987446F093EEEBB173CCE17619A1F6513503DDF1FF043FB0040C96AD8460BA7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/ytrAlUAcQLClIkwJmWglrA/zh-cn_image_0000002829749627.png?HW-CC-KV=V1&HW-CC-Date=20261209T044055Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6ACD274FEE63CE7320E869F4145AD0D14774427D6F3B22B2D78CB0249D3536D)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```
