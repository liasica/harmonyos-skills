---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register
title: 应用加载自定义Symbol
breadcrumb: 指南 > 应用框架 > UI Design Kit（UI设计套件） > 应用加载自定义Symbol
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:18+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:04369742d4a43a0d5dea2e9e2f37efb11b796e62684979926d454b1ccf589498
---

## 场景介绍

从5.1.1 (19)版本开始，新增支持资源注册。

适用于需要快速定制应用内Symbol图标，不想强依赖于系统版本中预制的系统Symbol图标资源。注册流程详见[symbolRegister (symbol注册)](../harmonyos-references/ui-design-symbolregister.md)。

## 约束条件

资源注册支持Phone、Tablet、PC/2in1设备。

## 开发步骤

1. 将Symbol图标资源（TTF文件，设计规范参见[图标设计文档](../design-guides/system-icons-0000001929854962.md#section26702397263)）与动效参数资源（JSON文件）放入entry/src/main/resources/rawfile目录下，可在此目录下新建子目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/RRzp64pdSPaJHMleMSe8aA/zh-cn_image_0000002834385403.png?HW-CC-KV=V1&HW-CC-Date=20261215T145718Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F988A95B6480591E1E2B4455ECA7817821AEA1C23FB52F1F242EB2C80F58789)
2. 多语言场景，在entry/src/main/resources目录中对应语言目录下的string.json文件中配置对应的Symbol图标Unicode值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/3DYDBiqZSxq6dC7gzx3RHQ/zh-cn_image_0000002805985714.png?HW-CC-KV=V1&HW-CC-Date=20261215T145718Z&HW-CC-Expire=31536000000&HW-CC-Sign=E8CFE8E8698B6334B04B24BFEBBD454C2EADCD2A4121907831C950237957896C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/rlZai9uqTNO89bZrJfaxsA/zh-cn_image_0000002834465397.png?HW-CC-KV=V1&HW-CC-Date=20261215T145718Z&HW-CC-Expire=31536000000&HW-CC-Sign=34F69B36C2C70079A33274EBF9B130A89746FEC5BC16033263ACD7170F492B2C)
