---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0007
title: px2vp单位转换方法及常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > px2vp单位转换方法及常见问题
category: harmonyos-faqs
scraped_at: 2026-12-15T23:04:40+08:00
doc_updated_at: 2026-12-15
content_hash: sha256:846797ec57e46a98151bbefb6b73adbde25ef4c20058ec4cec4be1f31accc6bc
---

**Q：在使用px单位进行UI开发时，发现不同设备上实际显示尺寸与设计稿预期效果存在偏差。由于px是物理像素的绝对单位，而不同设备的屏幕像素密度（DPI）不同，导致固定px值的元素在高密度屏幕上显示过小，在低密度屏幕上显示过大。**

**例如：设计稿在320DPI手机上是30px的按钮，到480DPI的同尺寸手机上，30px的按钮实际显示会小很多。那么将设计稿中的px尺寸转换为HarmonyOS系统vp（虚拟像素）单位，是否有通用的转换公式？**

**A**：vp是HarmonyOS的长度单位，它转换跟设备的屏幕像素密度有关。vp具体计算公式为：vp=px/(DPI/160)。在实际宽度为1440px的屏幕上，1vp约等于3px。

* 使用getUIContext获取UIContext实例，再使用UIContext下的vp2px/px2vp/fp2px/px2fp/lpx2px/px2lpx调用绑定实例的接口。
* 下文将举例比较"220默认值"、"220px"、"220vp"、"vp2px220px"和"px2vp220vp"的宽度区别。本代码涉及详细接口请见：[vp2px](../harmonyos-references/arkts-apis-uicontext-uicontext.md#vp2px12)等像素转换方法。

示例代码如下：

```ts
@Entry
@Component
struct Example {
  build() {
    Column() {
      Flex({ wrap: FlexWrap.Wrap }) {
        Column() {
          Text('width(220)')
            .width(220)
            .height(40)
            .backgroundColor('#f1f3f5')
            .textAlign(TextAlign.Center)
            .fontColor(Color.Black)
            .fontSize('12vp');
        }.margin(5);

        Column() {
          Text('width(\'220px\')')
            .width('220px')
            .height(40)
            .backgroundColor('#f1f3f5')
            .textAlign(TextAlign.Center)
            .fontColor(Color.Black);
        }.margin(5);

        Column() {
          Text('width(\'220vp\')')
            .width('220vp')
            .height(40)
            .backgroundColor('#f1f3f5')
            .textAlign(TextAlign.Center)
            .fontColor(Color.Black)
            .fontSize('12vp');
        }.margin(5);

        Column() {
          Text('width(vp2px(220)')
            .width(this.getUIContext().px2vp(220) + 'px')
            .height(40)
            .backgroundColor('#f1f3f5')
            .textAlign(TextAlign.Center)
            .fontColor(Color.Black)
            .fontSize('7vp')
        }.margin(5);

        Column() {
          Text('width(px2vp(220))')
            .width(this.getUIContext().px2vp(220))
            .height(40)
            .backgroundColor('#f1f3f5')
            .textAlign(TextAlign.Center)
            .fontColor(Color.Black)
            .fontSize('12fp');
        }.margin(5);
      }.width('100%');
    }
    .margin({ top: 200, left: 30 });
  }
}
```

运行结果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/pIjZ5QgjRfK-QQWxEfLM4g/zh-cn_image_0000002834862961.png?HW-CC-KV=V1&HW-CC-Date=20261215T150439Z&HW-CC-Expire=31536000000&HW-CC-Sign=1E35FCA32F73144C060C22565E96510A491170053C8E434BEA7D7AE1FE6B6227 "单击放大")

**Q：既然推荐使用vp，那lpx和designWidth有什么用？**

**A**：vp和lpx在ArkUI中分工明确，vp解决屏幕密度差异问题，保证物理尺寸一致性，lpx解决屏幕尺寸差异问题，保证布局比例一致性。二者缺一不可：仅用vp会导致大屏布局比例失衡（如元素过小），仅用lpx会失去物理尺寸稳定性（如触控区域不一致）。

* vp的价值：同一按钮在6英寸手机和10英寸平板上触控区域物理大小一致（如1cm²），避免高密度屏显示过小。
* lpx+designWidth的价值：设计稿中占满宽度的元素（如720lpx），通过designWidth映射到任意屏幕宽度（如手机720p→占满，平板1440px→仍占满），实现"一次设计，全端等比适配"。

**Q：设计稿宽度为375px、高度为811.23px，弹窗标注高度为246px。手动乘以高度缩放比（设备高÷811.23）后设置Row().height(246×高度缩放比)，实际显示高度为250多而非246。系统会按设计稿比例自动缩放吗？UI绘制时是否还需要手动乘以缩放比？**

**A：**数值不带单位时默认单位为vp，系统只按屏幕密度将vp换算为物理像素，不会以375设计稿为基准自动等比缩放，详细说明可参考[像素单位](../harmonyos-references/ts-pixel-units.md)文档。

等比还原设计稿推荐使用lpx。lpx为实际屏幕宽度与逻辑宽度（通过designWidth配置）的比值，designWidth默认值为720。将designWidth配置为375后，设计稿标注值可直接以lpx为单位书写，系统以宽度为唯一基准自动等比换算，无需手动计算任何缩放比。designWidth与autoDesignWidth在pages标签指向的profile文件中的window对象下配置，pages标签说明可参考[module.json5配置文件](../harmonyos-guides/module-configuration-file.md)，配置示例如下：

```json
// resources/base/profile/main_pages.json
{
  "src": [
    "pages/Index"
  ],
  "window": {
    "designWidth": 375,
    "autoDesignWidth": false
  }
}
```

页面代码中lpx与直接vp两种方式的对比：

```ts
@Entry
@Component
struct UnitDemoPage {
  build() {
    Column({ space: 20 }) {
      // lpx严格按375基准等比缩放，依赖main_pages.json中window对象下的designWidth配置
      Row()
        .height('246lpx')
        .width('100%')
        .backgroundColor('#FF6B6B')

      // 直接写数值即246vp，密度自适应，不做屏幕等比缩放
      Row()
        .height(246)
        .width('100%')
        .backgroundColor('#45B7D1')
    }
    .width('100%')
    .height('100%')
    .padding(20)
  }
}
```

配置和使用lpx时需要注意以下事项：

* autoDesignWidth为true时designWidth被忽略，设计基准宽度由设备宽度与屏幕密度自动计算，等比还原方案要求该项保持false。
* designWidth是module级配置，对当前module所有lpx生效。若工程中已有按默认720基准书写的lpx，改为375后需同步换算，否则全部错位。
* lpx严格等比在平板、折叠屏等宽屏设备上会把UI整体放大，空间利用率低；多设备应用建议以vp加断点自适应为主，lpx适合以手机为主、需严格还原设计稿的场景。

**Q：HarmonyOS的vp单位与其他平台的dp有什么联系？**

**A**：HarmonyOS定义的vp和fp，可以直接参照其他平台使用的dp、sp的场景，与之对应起来理解和开发即可。简单来说，涉及尺寸时用vp、dp，涉及字体时用fp、sp。

**Q：HarmonyOS中虚拟像素（vp）与物理像素（px）的换算关系是怎样的？**

**A**：可参考[vp2px](../harmonyos-references/arkts-apis-uicontext-uicontext.md#vp2px12)接口下方的说明，px值=vp值×像素密度。

**Q：为什么px2lpx会在折叠屏折叠状态和非折叠状态返回值不一致？**

**A**：在折叠设备中，屏幕的物理宽度和分辨率会随着设备的折叠状态（折叠态或非折叠态）而改变。由于lpx的计算基于实际屏幕宽度与逻辑宽度的比值，因此当屏幕宽度变化时，px和lpx之间的转换比例也会随之改变。

**Q：windowSizeChange回调返回的size单位是px，如何转换为vp单位？**

**A**：推荐在[windowSizeChange](../harmonyos-references/arkts-apis-window-window.md#onwindowsizechange7)回调中直接使用UIContext的[px2vp](../harmonyos-references/arkts-apis-uicontext-uicontext.md#px2vp12)接口将px值转换为vp值。通过getUIContext()获取UIContext实例后调用px2vp，该接口会绑定当前屏幕上下文，确保转换结果正确且实时，无需手动获取densityPixels或单独监听像素密度变化。不建议使用全局的px2vp/vp2px（已标记废弃），也不建议手动用densityPixels做除法，因为densityPixels可能受系统缩放影响，且需要额外监听display.on('change')，增加复杂度。
