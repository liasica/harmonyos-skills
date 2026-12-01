---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/theme-font-arkts
title: 使用主题字体（ArkTS）
breadcrumb: 指南 > 图形 > ArkGraphics 2D（方舟2D图形服务） > 文本 > 字体管理 > 使用主题字体（ArkTS）
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:22+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:73b76812609bbf3f45acd1e7ab6658d25f17b55d97a629b2d682970cf784c416
---

## 场景介绍

主题字体，特指系统**主题应用**中能使用的字体，属于一种特殊的自定义字体，可以通过相关接口调用使能主题应用中的主题字体。

## 实现机制

**图1** 主题字体的切换和使用

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0d/v3/ADRoMwAqQe-iGhdI_lgUUw/zh-cn_image_0000002826632331.jpg?HW-CC-KV=V1&HW-CC-Date=20261201T092021Z&HW-CC-Expire=31536000000&HW-CC-Sign=F7DAC8947A1C8B15FAD456BBDB8F5723F4E1798FE12294CDAA5B2A410D18AA2F)

针对主题字体的切换使用，应用方应确保订阅主题字体变更事件，当接收到字体变更事件后，由应用方主动调用页面刷新才能实现主题字体的切换，否则主题字体只能在重启应用后才生效。

## 接口说明

注册使用主题字体的常用接口如下表所示，详细接口说明请见[@ohos.graphics.text (文本模块)](../harmonyos-references/js-apis-graphics-text.md)。

| 接口 | 描述 |
| --- | --- |
| getGlobalInstance(): FontCollection | 获取应用全局字体集的实例。 |

## 开发步骤

1. 请确保在设备系统**主题应用**中，能成功应用一项主题字体。
2. 导入依赖的相关模块。

   ```typescript
   import { text } from '@kit.ArkGraphics2D';
   ```
3. 使用getGlobalInstance()接口获取全局字体集对象，系统框架在注册主题字体过程中仅会将主题字体信息传入全局字体集对象中。

   ```typescript
   // 获取字体管理器全局FontCollection实例
   let fontCollection = text.FontCollection.getGlobalInstance();
   ```
4. 创建段落样式，并使用字体集实例构造段落生成器ParagraphBuilder实例，用于生成段落。

   **说明** 

   在生成段落对象设置段落样式入参时，不能指定fontFamilies属性，否则系统会优先使用指定字体而非主题字体。

   若未在系统**主题应用**中设置一项主题字体，则将使用系统默认字体进行绘制。

   ```typescript
   // 设置文本样式
   let myTextStyle: text.TextStyle = {
     color: { alpha: 255, red: 255, green: 0, blue: 0 },
     fontSize: 33
   };
   // 创建一个段落样式对象，以设置排版风格
   let myParagraphStyle: text.ParagraphStyle = {
     textStyle: myTextStyle,
     align: text.TextAlign.JUSTIFY,
     wordBreak: text.WordBreak.NORMAL
   };
   // 创建一个段落生成器
   let paragraphBuilder = new text.ParagraphBuilder(myParagraphStyle, fontCollection);
   ```
5. 设置文本样式，添加文本内容，并生成段落文本用于后续文本的绘制显示。

   ```typescript
   // 在段落生成器中设置文本样式
   paragraphBuilder.pushStyle(myTextStyle);
   // 在段落生成器中设置文本内容
   paragraphBuilder.addText("Hello World. \nThis is the theme font.");
   // 通过段落生成器生成段落
   let paragraph = paragraphBuilder.build();
   ```
6. 创建渲染节点，并保存到数组。（此处示例代码为简化逻辑，采用数组作为容器，实际开发中应结合应用情况选择更恰当的容器来保证节点的添加与删除对应。）

   ```typescript
   // 创建渲染节点数组
   const renderNodeMap: Array<RenderNode> = new Array();
   // 创建节点控制器
   class MyNodeController extends NodeController {
     private rootNode: FrameNode | null = null;
     makeNode(uiContext: UIContext): FrameNode {
       this.rootNode = new FrameNode(uiContext);
       if (this.rootNode == null) {
         return this.rootNode;
       }
       const renderNode = this.rootNode.getRenderNode();
       if (renderNode != null) {
         renderNode.frame = { x: 0, y: 0, width: 300, height: 50 };
         renderNode.pivot = { x: 0, y: 0 };
       }
       return this.rootNode;
     }
     addNode(node: RenderNode): void {
       if (this.rootNode == null) {
         return;
       }
       const renderNode = this.rootNode.getRenderNode();
       if (renderNode != null) {
         renderNode.appendChild(node);
         // 将节点添加到渲染节点数组中
         renderNodeMap.push(node);
       }
     }
     clearNodes(): void {
       if (this.rootNode == null) {
         return;
       }
       const renderNode = this.rootNode.getRenderNode();
       if (renderNode != null) {
         renderNode.clearChildren();
         // 将节点从渲染节点数组中移除
         renderNodeMap.pop();
       }
     }
   }
   ```
7. 创建渲染节点更新函数，并导出函数，供其他文件（如：EntryAbility.ets）使用；重绘制节点目的为更新排版中字体信息，若不更新字体信息，使用之前残留结果，可能造成文字乱码。

   ```typescript
   // 导出渲染节点更新函数
   export function updateRenderNodeData() {
     renderNodeMap.forEach((node) => {
       // 主动触发节点重绘制
       node.invalidate();
     });
   }
   ```
8. 在EntryAbility.ets中接收主题字体变更事件，并调用渲染节点更新函数。

   ```typescript
   import { AbilityConstant, Configuration, UIAbility, Want } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { window } from '@kit.ArkUI';
   import { updateRenderNodeData } from '../pages/Index';

   // ...

   export default class EntryAbility extends UIAbility {
     preFontId = "";
     // ...

     onConfigurationUpdate(newConfig: Configuration): void {
       let fontId = newConfig.fontId;
       if (fontId && fontId !== this.preFontId) {
         this.preFontId = fontId;
         updateRenderNodeData();
         // ...
       }
     }
   }
   ```

## 效果展示

以下展示了在系统**主题应用**中切换使用不同主题字体后，对应的文字渲染效果。

不同主题字体显示效果不同，此处仅示意。

**图2** 主题字体1的效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/X9J18wXRSBqhGYffAUj5Pg/zh-cn_image_0000002826512391.png?HW-CC-KV=V1&HW-CC-Date=20261201T092021Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE097617824378B64329B13507FD761117744E74E4005F7930040B201921E499)

**图3** 主题字体2的效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/U4JSkjj_QIy4purWC7t2Fg/zh-cn_image_0000002798152394.png?HW-CC-KV=V1&HW-CC-Date=20261201T092021Z&HW-CC-Expire=31536000000&HW-CC-Sign=37F398EC0E3D09D8BAEF637F5BA2E9F2B321A28B6AD2D3554D29C3A897D8F2B6)
