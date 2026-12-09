---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ui-design-custom-symbol-res-register
title: 应用加载自定义Symbol
breadcrumb: 指南 > 应用框架 > UI Design Kit（UI设计套件） > 应用加载自定义Symbol
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:48+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:aa435b400bc2d5923e50fbbdb48619a5bfaca28d55ea3346a4c2594613b3b947
---

## 场景介绍

从5.1.1 (19)版本开始，新增支持资源注册。

适用于需要快速定制应用内Symbol图标，不想强依赖于系统版本中预制的系统Symbol图标资源。注册流程详见[symbolRegister (symbol注册)](../harmonyos-references/ui-design-symbolregister.md)。

## 约束条件

资源注册支持Phone、Tablet、PC/2in1设备。

## 开发步骤

1. 将Symbol图标资源（TTF文件，设计规范参见[图标设计文档](../design-guides/system-icons-0000001929854962.md#section26702397263)）与动效参数资源（JSON文件）放入entry/src/main/resources/rawfile目录下，可在此目录下新建子目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/BDJwYmNWTX-RFEcNCJoZ5Q/zh-cn_image_0000002829747231.png?HW-CC-KV=V1&HW-CC-Date=20261209T043748Z&HW-CC-Expire=31536000000&HW-CC-Sign=39923AA4705B486D590DE86BED8410AE40358FE88D484D9511E33B50A807B536)
2. 多语言场景，在entry/src/main/resources目录中对应语言目录下的string.json文件中配置对应的Symbol图标Unicode值。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/N6a2X8LZSGKm3D_bQxBKfw/zh-cn_image_0000002801307382.png?HW-CC-KV=V1&HW-CC-Date=20261209T043748Z&HW-CC-Expire=31536000000&HW-CC-Sign=1CD83417CF8CCE67EEB390DE1503E9910383F68E3E776DF4F8A0BCDC3DB71B48)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/52/v3/-M7W5MMXS9qqcnVuX3dy2A/zh-cn_image_0000002801147434.png?HW-CC-KV=V1&HW-CC-Date=20261209T043748Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FB7B97761FBEF39FD2C6BE88F55EA891488CEDD9189451CACCD0ACD1C4EF185)
