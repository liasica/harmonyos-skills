---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/js-components-canvas-image
title: Image对象
breadcrumb: API参考 > 应用框架 > ArkUI（方舟UI框架） > JS组件 > 兼容JS的类Web开发范式（ArkUI.Full） > 画布组件 > Image对象
category: harmonyos-references
scraped_at: 2026-12-25T08:02:38+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:9b6c313e4145287016350b71c5ea9671b8e02d1d19915d81befd89d3b76dab0a
---

**说明** 

从API version 4开始支持。后续版本如有新增内容，则采用上角标单独标记该内容的起始版本。

图片对象。

## 属性

| 属性 | 类型 | 默认值 | 必填 | 描述 |
| --- | --- | --- | --- | --- |
| src | string | - | 是 | 图片资源的路径。 |
| width | <length> | 0px | 否 | 图片的宽度。 |
| height | <length> | 0px | 否 | 图片的高度。 |
| onload | Function | - | 否 | 图片加载成功后触发该事件，无参数。 |
| onerror | Function | - | 否 | 图片加载失败后触发该事件，无参数。 |

## 示例

```html
<!-- xxx.hml -->
<div>
  <canvas ref="canvas" style="width: 500px; height: 500px; "></canvas>
</div>
```

```js
// xxx.js
export default {
    onShow() {
        const el = this.$refs.canvas;
        var ctx = el.getContext('2d');
        var img = new Image();
        // 图片路径建议放在common目录下
        img.src = 'common/images/example.jpg';
        img.onload = function () {
            console.info('Image load success');
            ctx.drawImage(img, 0, 0, 360, 250);
        };
        img.onerror = function () {
            console.error('Image load fail');
        };
    }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/LQOKR8cHRU-pEKA-R6vkbw/zh-cn_image_0000002840627391.png?HW-CC-KV=V1&HW-CC-Date=20261225T000238Z&HW-CC-Expire=31536000000&HW-CC-Sign=F90BB6532ADA46172AF0542BD097862860183B4DE2782F30928537BA211A5019)
