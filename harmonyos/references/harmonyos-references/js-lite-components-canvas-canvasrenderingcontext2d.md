---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
title: CanvasRenderingContext2D对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Lite） > 画布组件 > CanvasRenderingContext2D对象
category: harmonyos-references
scraped_at: 2026-12-27T07:30:51+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:072607d31e0507cd0e189b5a868ee0b51b76e5d4f35694f5c8f8dd079888c235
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/s1srGJJlQsWFkM_SrX_T-Q/zh-cn_image_0000002843860427.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=C421EB787453A558DE340AC5F0B574AC1AD332CA97A6F892863D73F260C1FF42)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/s3gRIkE0R6-iG0Wwn5b00A/zh-cn_image_0000002843780447.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=6DCED23BF4ABD00D845E2ECCD64E59B76DA9F416B4DEA625A9BB9FED972E20CB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/7rk4xgW_SPueDJHihU8Nhw/zh-cn_image_0000002815740658.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F10CCAE8EB2E92107E1D2BA9D2B29BB7D28D4E5778C0CB66129C00F8C56B29D)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/okFtnm5bQumqZMIMonlX_A/zh-cn_image_0000002815580688.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB24685F0E0859038D678EAFAB916798B21ACDA60F0CADC9EFEDBC43F4D5B21E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Zk3Gi71yQ4mFACaGEBfcwg/zh-cn_image_0000002843860429.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=7898E8E32394437EF7D788A33E4D6C74C134E38FD5C140A6DCF6D14887D14C09)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/rt9rgBwOTjiCYDNAL1Id-w/zh-cn_image_0000002843780449.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=761A94F95EF9E99FF8525965CCD363E1CFAA9911E126CFD0E707BFD2045FCBD4)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/37/v3/jOlTMwTITo6C95fPtNtZTQ/zh-cn_image_0000002815740660.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE751405D690F306B5352881D2851221EC439A57B2322B0B7A3A11BEFB375F59)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/8aR4Ned4RfqBoCyX2rAlUg/zh-cn_image_0000002815580690.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=2CC2F79C133B0DBA65A349CF0ABCCC116E5E290C76071986AC6D67E6945340F0)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()5+

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/iWD77cU9S7iyfqDmnLHx_g/zh-cn_image_0000002843860431.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E9951EFAE0B81CB32A47731D45994ADE8A629DCAB4CF41B343857C2BAA63728)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/29/v3/f4Yes8rMRvK-jbPxxZDJPQ/zh-cn_image_0000002843780451.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=3757793676CD825E337BB8300456C00B89DDC5554B06EDFF6EE47BA25D0215C9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/wgQD_JV7QTmRYdaHfqLMYw/zh-cn_image_0000002815740662.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E5A6EE21E3C9708A7CB452A6CEF31EDC41A1920395B1BFCB5D3422C482D5F11)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()5+

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/eVfL_5bbRLqDn3SVto96Pw/zh-cn_image_0000002815580692.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=84C0B954D0C4E570ED6EF5B12E90DBBF41552CD63D221E8DBA3276066C6290EE)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/cuTNhmCdTZuu-7x_Adj7Sg/zh-cn_image_0000002843860433.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=169979B83057E5C6068E5A60EBFF8531167E849E01464CEF72BC31326610DCF8)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/hLfZUyMKSF-GE9eyw-Skww/zh-cn_image_0000002843780453.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0E3E129AD24BBCD7ED859627B5BC966BEA4354E5D1D3FEE2C294CC1A45C2075)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/-I5bmu7xS8Sew_J5rA2dzA/zh-cn_image_0000002815740664.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=661BDFD68AA76639C4EE05BB305A1BD6684DE810E6374E0589CC6B584F52A7D0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/yUGoRWT8T8K4HpeeO0bJ5g/zh-cn_image_0000002815580694.png?HW-CC-KV=V1&HW-CC-Date=20261226T233051Z&HW-CC-Expire=31536000000&HW-CC-Sign=FC43F0C6C9BBAD85BE073A01EBF5B0E2E2E5106E2B01B8E5F5690F4A1E4BB036)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```
