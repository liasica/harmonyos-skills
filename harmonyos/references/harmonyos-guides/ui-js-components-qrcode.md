---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-js-components-qrcode
title: qrcode开发指导
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (兼容JS的类Web开发范式) > 常见组件开发指导 > 基础组件 > qrcode开发指导
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:08+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:32480a1e2f950625ba4fd835832c4fc6e80849f219b32d3355897b418becabcb
---

生成并显示二维码，具体用法请参考[qrcode](../harmonyos-references/js-components-basic-qrcode.md)。

## 创建qrcode组件

在pages/index目录下的hml文件中创建一个qrcode组件。

```html
<!-- xxx.hml-->
<div class="container">
  <qrcode value="Hello"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/rUmxqr9rS_-WFUiLqW-RSQ/zh-cn_image_0000002805985420.png?HW-CC-KV=V1&HW-CC-Date=20261215T145708Z&HW-CC-Expire=31536000000&HW-CC-Sign=F2E8402B9DA1C6465AF0E5E11296547A09C379B114F20E5C60A7B2DDEC8F62B2)

**说明** 

qrcode组件在创建的时候value的值为必填项。

## 设置组件类型

通过设置qrcode的type属性来选择二维码类型，如定义qrcode为矩形二维码、圆形二维码。

```html
<!-- xxx.hml-->
<div class="container">
  <select onchange="settype">
    <option for="{{bcol_list}}" value="{{$item}}">{{$item}}</option>
  </select>
  <qrcode value="Hello" type="{{qr_type}}"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
select{
  margin-top: 50px;
  margin-bottom: 50px;
}
```

```js
// index.js
export default {
  data: {
    qr_type: 'rect',
    bcol_list: ['rect','circle']
  },
  settype(e) {
    this.qr_type = e.newValue
  },
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/YTDY9ry7RGi4S83Qqg21Iw/zh-cn_image_0000002834465107.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145708Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD429293A95F991E83E16A5703AF42364036A1B207E9BBE1F3DDE1EF4E5E15F5)

## 设置样式

通过color和background-color样式为二维码设置显示颜色和背景颜色。

```html
<!-- xxx.hml-->
<div class="container">
  <qrcode value="Hello" type="rect"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
qrcode{
  width: 300px;
  height: 300px;
 color: blue;  background-color: #ffffff;
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0f/v3/WH7A8w2DRTui-TSiqa94bg/zh-cn_image_0000002806145358.png?HW-CC-KV=V1&HW-CC-Date=20261215T145708Z&HW-CC-Expire=31536000000&HW-CC-Sign=E6A139A8DACB69B6E8F5144E9F9D48F08004CDF3A438AC28DD098A9BB3C46CA7)

**说明** 

* width和height不一致时，取二者较小值作为二维码的边长，且最终生成的二维码居中显示。
* width和height只设置一个时，取设置的值作为二维码的边长。都不设置时，使用200px作为默认边长。

## 场景示例

在本场景中将二维码与输入框绑定，通过改变输入框的内容改变二维码。

```html
<!-- xxx.hml-->
<div class="container">
  <input style="margin-bottom: 100px;" onchange="change"></input>
  <qrcode value="{{textVal}}"></qrcode>
</div>
```

```css
/* xxx.css */
.container {
  width: 100%;
  height: 100%;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  background-color: #F1F3F5;
}
qrcode{
  width: 400px;
  height: 400px;
}
```

```js
// index.js
export default {
  data: {
    textVal: ''
  },
  change(e){
    this.textVal = e.value
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/B6N81H03ShmK00_lnedGVg/zh-cn_image_0000002834385115.gif?HW-CC-KV=V1&HW-CC-Date=20261215T145708Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0EC32D2F15174619A255669D02A3817BC92F63C9EBC301B6133895BD9F6A607)
