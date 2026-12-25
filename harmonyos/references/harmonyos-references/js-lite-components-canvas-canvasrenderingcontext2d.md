---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
title: CanvasRenderingContext2D对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Lite） > 画布组件 > CanvasRenderingContext2D对象
category: harmonyos-references
scraped_at: 2026-12-25T08:02:40+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:bb0f247d555f4adaa7a504eec563e5ef9e6b1b6fd2e966cfc14b848ea7387c7f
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/Y5JkMHk7StC3CxA73kjxUQ/zh-cn_image_0000002812747720.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A914CA007BA1301D096DCCC5B2731BB0974F6317FCDD9EA64710576E1E3AE7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/huzNFUyoT76TZaCcUKh0EQ/zh-cn_image_0000002840747563.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=F13118202A0BF854FB42BAEE0F8DE8B05DB36E232A48E7F06F1B531F1BD49578)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/6f2AkNhCT--rWrGv68mkaQ/zh-cn_image_0000002840627575.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F03FB28C6068AB78D7F03467A9DD92D1B80255807369CE64A2BD9D6EE793600)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/emdbkJVxR8SdRUBymHoGWg/zh-cn_image_0000002812587718.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=C76C885766FCE97F5657CEF021E9E53B1B861B5D6E754463D24D0467A66871A0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/syyDWq26QVG54RNxxyFOXA/zh-cn_image_0000002812747722.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6909887C6ACDB593DEE6264DA9B79473CFEAED128943FE9D702C9B7E451610B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/vKIa2eAOQaioUuwR2O7LkQ/zh-cn_image_0000002840747565.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5B9154A31F9F25CD21C70A1E978571798E4807AE181F27B49A066D65B64DF6E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/marBj_m_TBSgT-cbGWKhxA/zh-cn_image_0000002840627577.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2B998F8DD99A923FED93BE493766A67BBF5D6D504A39F0A7E40C9E285656841)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/96/v3/yCOfOwkTTgiQTfiEFzkutQ/zh-cn_image_0000002812587720.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E700D29DDEF02EAEB44552B33E322BA9E348B8F50E8FC168CC81E4FA32A45B9)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()5+

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/db/v3/lJqkgbtyTl6AAMxxXRUugA/zh-cn_image_0000002812747724.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=3A85CE205F04225771916E60A5622C5523948BCAAC46E8977AC51C182AD67D60)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/VQBn_047ScW7iIcMWdCmqw/zh-cn_image_0000002840747567.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0E6CC2A0CB7D7F745419F7A6F9229D2D20AC5AB520395CD92848732CD662919)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/WBT40eF9SbKe0gpja2I5IA/zh-cn_image_0000002840627579.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E6040B63E1603C21B07456416B66DC1460B155903D359EADFCA157E9CC1CB93)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()5+

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/25AXiIOfS4WrLnzj4efR9w/zh-cn_image_0000002812587722.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD71A72EBE035039991C6DB563B4B11AE230DAF2EEE8F3C44ADE4EE55D6618EB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/2eHdScsVSSadYLEP8-IHDw/zh-cn_image_0000002812747726.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFF53936801638743C178B769B180216A2EA16BEF5456FB48B7674071F821F90)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/4RUdd_WFQDChjIFh_PrgvQ/zh-cn_image_0000002840747569.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=6707726A3D7B48F19D31DE0CA252A660F615F8C2568C3ABEEC32D7D844C99156)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/b_gPo2tkTX2G5Ic0WvY-Yw/zh-cn_image_0000002840627581.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEE2BE884EBE015D41FB189D6E6CE304B68E96E83C4042DE076F030DB2F106CB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/_t-LQTXXSaSslGDU_qwVNQ/zh-cn_image_0000002812587724.png?HW-CC-KV=V1&HW-CC-Date=20261225T000240Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F881ABBB60756AEE5D3C40E66AD23EC5C8D65F57AEA61A0A4A1828A91EAA087)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```
