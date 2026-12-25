---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-faq-0001
title: 地图Marker标记全场景常见问题
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 常见问题 > 地图Marker标记全场景常见问题
category: harmonyos-faqs
scraped_at: 2026-12-25T08:08:06+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:27cdc6477f8580acd1084a960d8f8865f0f4498e6a6e19f280d774ed04e0f57c
---

**Q：如何在地图上实现多个Marker的效果，多个Marker的样式不同，需要自定义样式？**

**A：**添加多个Marker和自定义Marker样式的实现方式如下：

* 添加多个Marker：可以通过调用map.MapComponentController类的[addMarker](../doccenter-references/api/map-map-mapcomponentcontroller.md#addmarker)方法，该方法会返回添加的Marker实例；再通过不同的[MarkerOptions](../doccenter-references/api/map-common.md#markeroptions)参数调用该方法创建不同的Marker实例，即可在地图上添加多个Marker标记。
* 自定义Marker样式的实现：Marker的[icon属性](../doccenter-references/api/map-common.md#markeroptions)可以自定义设置图片，可以尝试使用[组件截图](../harmonyos-references/arkts-apis-uicontext-componentsnapshot.md)的方式去构建Builder组件来实现Marker的自定义设置。

实现步骤如下：

1. 构造Marker自定义样式。
2. 通过组件截图的方式获取需要样式的图片，并添加Marker至地图上显示。

   ```ts
   import { map, mapCommon, MapComponent } from '@kit.MapKit';
   import { AsyncCallback } from '@kit.BasicServicesKit';
   import { image } from '@kit.ImageKit';

   @Entry
   @Component
   struct CustomizationMarker {
     private mapOptions?: mapCommon.MapOptions;
     private mapController?: map.MapComponentController;
     private callback?: AsyncCallback<map.MapComponentController>;
     uiContext: UIContext = this.getUIContext();

     addMarker() {
       this.uiContext.getComponentSnapshot().createFromBuilder(() => {
         this.RandomBuilder();
       },
         async (error: Error, pixmap: image.PixelMap) => {
           if (error) {
             return;
           }
           // Marker初始化参数
           let markerOptions: mapCommon.MarkerOptions = {
             position: {
               latitude: 31.984410259206815,
               longitude: 118.76625379397866
             },
             rotation: 0,
             visible: true,
             zIndex: 0,
             alpha: 1,
             anchorU: 0.5,
             anchorV: 1,
             clickable: true,
             draggable: true,
             flat: false,
             icon: pixmap
           };
           this.mapController?.addMarker(markerOptions);
         });
     }

     aboutToAppear(): void {
       // 地图初始化参数
       this.mapOptions = {
         position: {
           target: {
             latitude: 31.984410259206815,
             longitude: 118.76625379397866
           },
           zoom: 10
         }
       };
       // 地图初始化完成后获取地图控制器，并添加自定义Marker
       this.callback = (err, mapController) => {
         if (!err) {
           this.mapController = mapController;
           this.addMarker();
         }
       };
     }

     // 构造Marker自定义样式的Builder组件
     @Builder
     RandomBuilder() {
       Text('自定义Marker')
         .fontSize(20)
         .fontColor(Color.White)
         .backgroundColor(Color.Red)
         .padding(10)
     }

     build() {
       Column() {
         MapComponent({ mapOptions: this.mapOptions, mapCallback: this.callback })
           .width('100%')
           .height('100%')
       }
     }
   }
   ```

**Q：地图组件展示Marker需要哪些参数，Marker的结构是什么样的？**

**A**：展示Marker需要通过[MarkerOptions](../doccenter-references/api/map-common.md#markeroptions)构造初始化参数，主要包括position（坐标位置）、rotation（旋转角度）、visible（是否可见）、zIndex（叠加层级）、alpha（透明度）、anchorU和anchorV（锚点）、clickable（是否可点击）、draggable（是否可拖拽）、flat（是否平贴地图）、icon（图标）等属性，再调用map.MapComponentController的[addMarker](../doccenter-references/api/map-map-mapcomponentcontroller.md#addmarker)方法将Marker添加到地图上展示，完整参数结构可参考上文代码示例中的markerOptions定义。Marker参数的详细说明可参考[Marker标记](../harmonyos-guides/map-marker.md)。
