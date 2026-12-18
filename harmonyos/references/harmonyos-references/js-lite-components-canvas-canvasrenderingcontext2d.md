---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-lite-components-canvas-canvasrenderingcontext2d
title: CanvasRenderingContext2D对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Lite） > 画布组件 > CanvasRenderingContext2D对象
category: harmonyos-references
scraped_at: 2026-12-19T07:31:13+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:3529df7e6d8052e1aeb4fa8f7091ac946840f6193d85f2339db90b1cf24bcef5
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/nSTMVwy3T6aiX0IHT9B6pw/zh-cn_image_0000002810526552.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=3B78F7E31CD4E2555363A775820AF2CA24AAEC86618889F5312FEB511F162594)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/DGeHgDAIRD200KHxK_75uA/zh-cn_image_0000002838486485.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=05811E91161454CEFC1D5AE0D0CFDCCA1C75B1C1E9B87760F27197BF7BB212CF)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/b7FPRL3BTWyqfqcB1M4pfQ/zh-cn_image_0000002810366558.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=27CCC1A7C6BAC3FF853A2D134A72C75FD69015CD8029396558050A2E3706A509)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/wr3_xfB4QxuOilRxGfvs_A/zh-cn_image_0000002838526457.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=EC7702A3A26F27E67BD79B0AFE1475E8A6AE92FFF42130438C55B6D3DBD46602)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/lOmYTzfTSp688nteWeBRfw/zh-cn_image_0000002810526554.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=52D311D6C3CEFE54A189F43DEFF3522766384BEC99C4FF728513B9B706525F23)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/TjWoZNrjSRaPKuhuVPtOgg/zh-cn_image_0000002838486487.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=F21AF77ABDF7BC12D40222650CFA8F694C7B3682B3DA7D24F6F2E517A695E2E5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/_nOPHOPuQ4iCrGnOlwQTPQ/zh-cn_image_0000002810366560.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=962300DE902DA560994828ACD37CF46BD282F02D92AB1EB9A39E57A98A5F844A)

```javascript
ctx.lineWidth = 10;
ctx.strokeStyle = '#0000ff';
ctx.strokeRect(25, 25, 155, 105);
```

### stroke()5+

进行边框绘制操作。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/RW7HxQbGQ9a8bap22nnKRw/zh-cn_image_0000002838526459.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=1EE9120828C1C09F35570A2FC193091C1348051885C06FEE1E37C37A86CB6BC8)

```javascript
ctx.moveTo(25, 25);
ctx.lineTo(25, 105);
ctx.strokeStyle = 'rgb(0,0,255)';
ctx.stroke();
```

### beginPath()5+

创建一个新的绘制路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/DTMwLtaEQdmA2FnVCfNPrg/zh-cn_image_0000002810526556.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=91AF2D001C55BE70C475963182FF7431B2981FD55ACABE1C9FCC1A72E67F01DD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/Gx-9_1TeRFeFLkuyeCfroQ/zh-cn_image_0000002838486489.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FF476FF9637448C8BE984E8758F0871F991CB3F1B5BBD28303B512B037B1DF6)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/ipjq174zR5KPqBJGA8IkDA/zh-cn_image_0000002810366562.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=2F25D668EDE7AEC3404064F7C960E69FCB1B78C7895F72DB68E20CC985671583)

```javascript
ctx.beginPath();
ctx.moveTo(10, 10);
ctx.lineTo(280, 160);
ctx.stroke();
```

### closePath()5+

结束当前路径形成一个封闭路径。

**示例：**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/SCjoy1e9TO6iSmtjx__jFg/zh-cn_image_0000002838526461.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=A0D2908524341122924B62EA0B42B061EC82FB66E1F7905FBA986A771D088406)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/y_xnOwAKRKi52Iio-AV6yQ/zh-cn_image_0000002810526558.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=430624D3691957DCBC7E1E7D6999EDCE84B35E0AEE8FFEF27D78E0AE322BB02A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/H64AuxV6RWixKvNNZPPS0g/zh-cn_image_0000002838486491.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B117273233FAE4EEFD26D61E36C67690C58298718CF0116D4F02E8B1B4083EA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/66H0WX99SbmYbBaB3_lOyw/zh-cn_image_0000002810366564.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=E4DE8F328B2314C5C33C660EA8E4BF75C670060404914A093C30566022B76952)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/epT7FCdUQWqc6dxBYJZlqA/zh-cn_image_0000002838526463.png?HW-CC-KV=V1&HW-CC-Date=20261218T233113Z&HW-CC-Expire=31536000000&HW-CC-Sign=24A570E693576AD3420362612A852D870D5F5C5CA02FD8C70A7F28C3E4D1EFAA)

```javascript
ctx.rect(20, 20, 100, 100); // Create a 100*100 rectangle at (20, 20)
ctx.stroke(); // Draw it
```
