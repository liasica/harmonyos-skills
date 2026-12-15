---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
title: CanvasRenderingContext2D对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Lite） > 画布组件 > CanvasRenderingContext2D对象
category: harmonyos-references
scraped_at: 2026-12-15T23:00:26+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:efd4d21c7c83f8feb52a0885ba6c9f725e90a0e2568095f09b690abed69c8cb4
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/mxejUce9RYOc8FYTujIj_Q/zh-cn_image_0000002834467785.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=D29FA4DFF2694DD155B6B809F3B82FBC26DA46B2D4F9B3D1B7DD72E13AB6B020)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/mwXLmXTVQf2ZSnbCbJ7ZlA/zh-cn_image_0000002806148032.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=BE258679AA0DFF29486DA83BFB3363C41DF1EB7DA99F870775EE6DCD5C12AE16)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/3HXNqpNKQIeG8yv-_BZLAw/zh-cn_image_0000002834387787.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5807DDB48779E39D771EDCAED8B0B325C8CB952DE0A0429FA646FB1418E17F6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/xHVJn1_5SSKTjn47wJJ-CA/zh-cn_image_0000002805988096.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=107EF111FC5EA1E3A67EF9F6F4E0CEB4FE277ECBA4859274E231F6988823E5B3)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/hsxOUFxZRR-eKFth1vnv0g/zh-cn_image_0000002834467787.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=193A03534BDD20485A987EDAC4B2842C0E9FA1A623F07F15D8C9DD2FDD12EEB1)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/lsqgufQOS_SNeSmE6zmoAQ/zh-cn_image_0000002806148034.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=9136389638B166719929C5A931CD0E7AF8004D5FA08E3E16C87F24388BF9B440)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/gmMSt6hOR926OcD8v7PYXQ/zh-cn_image_0000002834387789.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=BF10B2EAF306639EDC8723CC456CCFFC7E689DBFBEA15E0AC3964A0B8123C5D2)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/e1nZTXVbS0ioSzb5QAYLhw/zh-cn_image_0000002805988098.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=88641AA4762428666E9CC99BF1989A40D6A22E9A7E918D339E407010C783DD5D)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()5+

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/Gt24cBnyQj2kZzwrZ37M2g/zh-cn_image_0000002834467789.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=B764031D2210F9F365F929D71AC9980FD1CB3DE7B71EDCE4BD2E58A45D6E7F0C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/jgIAsAc8QTeeTVr1bCG7fA/zh-cn_image_0000002806148036.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D38C40FED86722AB6C9867423D4F26977B736E573A2C28B5925044CB1D0D588)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3f/v3/aPpVj5wVRC63Yq2MVHftRQ/zh-cn_image_0000002834387791.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB467F54AA91C9D0A950117BC2B1B1375F9538A07A6B09AF1E16BB98CF233A62)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()5+

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7c/v3/WzV9NHXTSPStsqHLtpl0QQ/zh-cn_image_0000002805988100.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=7DEFBC2349BC4ECED745A5AE9D44CDAE1A8CAB48414E94114EC103D67C8AD1E5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6b/v3/QsPf5qAiRJ6QGM0PQCvgdw/zh-cn_image_0000002834467791.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC3D663809B5452D0E93C2BE5EF480506332E7B2340BC8D94F3DAEBC2E544CA2)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/cJeSbNZ-Rv-RZFIK7TPy0Q/zh-cn_image_0000002806148038.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=662DF5BBB75270986329BF2682445FBE618F0B25043449A0753F17F0C587E489)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/xtvs01OTSCSEVIRMRLDPYA/zh-cn_image_0000002834387793.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEC1947F68AB5447F22968D6587CCDC08F67A59A00CEFA49C2B675F8A324F841)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/36/v3/B6YV6QndTCid8vFmIYHMgw/zh-cn_image_0000002805988102.png?HW-CC-KV=V1&HW-CC-Date=20261215T150026Z&HW-CC-Expire=31536000000&HW-CC-Sign=5237CE4B20E98C5B0C3A546B0B857F4848ECD9B2CA717B7E5D9CF56BC4FCB111)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```
