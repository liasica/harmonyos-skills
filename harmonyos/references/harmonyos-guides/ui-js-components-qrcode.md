---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-js-components-qrcode
title: qrcode开发指导
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (兼容JS的类Web开发范式) > 常见组件开发指导 > 基础组件 > qrcode开发指导
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:38+08:00
doc_updated_at: 2026-09-09
content_hash: sha256:697267cf44209dd7dc7f31ae2f74392cd50dc7959cc15ef26e7bcc56b386d998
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/rZXiaJ3hTe-UAyyJXmNi-g/zh-cn_image_0000002801307090.png?HW-CC-KV=V1&HW-CC-Date=20261209T043738Z&HW-CC-Expire=31536000000&HW-CC-Sign=EA96B818DC8B80EFA15FF1A0924C3A6AEF6FFE363D3541110D343CC236B75D93)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/C5yMHB9VTjaaH4nUsnixYA/zh-cn_image_0000002801147144.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043738Z&HW-CC-Expire=31536000000&HW-CC-Sign=DFEE1805B4A7453FB1B8CFDC73A16EFFCAB6BDB27CADC628D5EDAC4753004F84)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/6j7AVfcARZ-l9oPR06xWFA/zh-cn_image_0000002829707003.png?HW-CC-KV=V1&HW-CC-Date=20261209T043738Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B5DD928DDCB6E44917A842FF058FE98CB22F318CE1A6F4FBC0211131E4807A0)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/yCSLWDSjSAyj1yirsYQ0rQ/zh-cn_image_0000002829746943.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043738Z&HW-CC-Expire=31536000000&HW-CC-Sign=9CD6F8B77E2C24F44A49EB6135DA6BE1A6732AE051C1EB8AFA90A207F75717A3)
