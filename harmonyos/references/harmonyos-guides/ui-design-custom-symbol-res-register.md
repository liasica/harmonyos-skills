---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register
title: 应用加载自定义Symbol
breadcrumb: 指南 > 应用框架 > UI Design Kit（UI设计套件） > 应用加载自定义Symbol
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:38+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:4b1827761b7970a810301c3147150c553dce1ef74706583d7b447b2cd03e4a10
---

## 场景介绍

从5.1.1 (19)版本开始，新增支持资源注册。

适用于需要快速定制应用内Symbol图标，不想强依赖于系统版本中预制的系统Symbol图标资源。注册流程详见[symbolRegister (symbol注册)](../harmonyos-references/ui-design-symbolregister.md)。

## 约束条件

资源注册支持Phone、Tablet、PC/2in1设备。

## 开发步骤

1. 将Symbol图标资源（TTF文件，设计规范参见[图标设计文档](../design-guides/system-icons-0000001929854962.md#section26702397263)）与动效参数资源（JSON文件）放入entry/src/main/resources/rawfile目录下，可在此目录下新建子目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/VickY6dMSnSDWQ1N5x29ug/zh-cn_image_0000002840625189.png?HW-CC-KV=V1&HW-CC-Date=20261224T235938Z&HW-CC-Expire=31536000000&HW-CC-Sign=19ACA2BE2F781981C281C70CCA3137CF254211ED95C791D8B2859EEF5F51B650)
2. 多语言场景，在entry/src/main/resources目录中对应语言目录下的string.json文件中配置对应的Symbol图标Unicode值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/IqDaADwcSiStLfofoQZ9NQ/zh-cn_image_0000002812585334.png?HW-CC-KV=V1&HW-CC-Date=20261224T235938Z&HW-CC-Expire=31536000000&HW-CC-Sign=628031D7D0D7CA2A70496C1C7275AACAC59E4840BC39998F57F3BD57DA46FD34)

   ```json
   {
     "string": [
       {
         "name": "symbol_custom_phone_fill_1",
         "value": "0x100016"
       }
     ]
   }
   ```
3. 导入相关模块。

   ```typescript
   import { symbolRegister } from '@kit.UIDesignKit'
   import { BusinessError } from '@kit.BasicServicesKit'
   ```
4. 在通过SymbolGlyph/SymbolSpan组件展示自定义Symbol图标前，需要注册加载图标资源与动效参数资源。在需要展示自定义Symbol图标的页面通过SymbolGlyph/SymbolSpan组件展示该图标。

   ```typescript
   @Entry
   @Component
   struct Index {
     aboutToAppear(): void {
       try {
         let result = symbolRegister.registerSymbol($rawfile("symbol/symbol_register.ttf"), $rawfile("symbol/symbol_register.json"));
       } catch (error) {
         let err = error as BusinessError;
         console.error("errCode: " + err.code)
         console.error("error: " + err.message);
       }
     }
     build() {
       Column(){
         SymbolGlyph($r('app.string.symbol_custom_phone_fill_1'))
       }
       .width('100%')
       .height('100%')
     }
   }
   ```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/SYUfoWgNQKiKYL6ClKYaJg/zh-cn_image_0000002812745336.png?HW-CC-KV=V1&HW-CC-Date=20261224T235938Z&HW-CC-Expire=31536000000&HW-CC-Sign=47A814735BF0908DE9532636B369609175BCC739953C92BA23ED3D1820B623EB)
