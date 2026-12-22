---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/map-kit-faq-0009
title: Map Kit地图绘制与交互问题排查
breadcrumb: FAQ > 应用服务开发 > 地图服务（Map Kit） > 常见问题 > Map Kit地图绘制与交互问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:57+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a652defc3378ae36a43d52e02d9dedfced67507d1031035632352c20a368be7c
---

**Q：Map Kit点聚合场景中，如何在点绘制之后再进行图标更改？**

**A：**更新点图标有2种方式：

* 先使用[remove()](../harmonyos-references/map-map-baseoverlay.md#remove)删除老的点，再增加更换图片后新的点，达到更新图标效果，适用于应用自动触发更新场景。
* 使用[on('imageOverlayClick')](../harmonyos-references/map-map-mapcomponentcontroller.md#onimageoverlayclick)监听点击事件，在事件处理中直接更新点图标，适用于用户手动触发更新场景。

参考代码：

```ts
import { map, mapCommon, MapComponent } from '@kit.MapKit';
import { AsyncCallback } from '@kit.BasicServicesKit';

@Entry
@Component
struct ImageOverlay {
  private mapOption?: mapCommon.MapOptions;
  private callback?: AsyncCallback<map.MapComponentController>;
  private mapController?: map.MapComponentController;
  private imageOverlayParams: mapCommon.ImageOverlayParams = {
    position: {
      latitude: 30.246, longitude: 120.145
    },
    width: 120,
    height: 120,
    image: $r('app.media.reboot'),
    transparency: 0.3,
    zIndex: 101,
    anchorU: 0.5,
    anchorV: 0.5,
    clickable: true,
    visible: true,
    bearing: 0
  };

  aboutToAppear(): void {
    // 地图初始化参数，设置地图中心点坐标及层级
    this.mapOption = {
      position: {
        target: {
          latitude: 30.246,
          longitude: 120.145
        },
        zoom: 16
      },
      zoomControlsEnabled: false,
      myLocationControlsEnabled: true
    };

    // 地图初始化的回调
    this.callback = async (err, mapController) => {
      if (!err) {
        // 获取地图的控制器类，用来操作地图
        this.mapController = mapController;
        // 启用我的位置图层
        this.mapController?.setMyLocationEnabled(true);

        // 增加图片点聚合
        let imageOverlay = await this.mapController?.addImageOverlay(this.imageOverlayParams);

        // 5秒后更换点图片，先删除老的点，再增加更换图片后新的点，达到更新图片效果
        setTimeout(async () => {
          this.imageOverlayParams.image = $r('app.media.emoji_happy');
          this.imageOverlayParams.width = 80;
          this.imageOverlayParams.height = 80;
          await imageOverlay.remove();
          this.mapController?.addImageOverlay(this.imageOverlayParams);
        }, 5000);

        // 使用点击事件直接更新点图片
        let imageOverlayCallback: Callback<map.ImageOverlay> = (imageOverlay: map.ImageOverlay) => {
          imageOverlay.setImage($r('app.media.startIcon'));
        };
        this.mapController.on('imageOverlayClick', imageOverlayCallback);
      }
    };
  }

  build() {
    Column() {
      MapComponent({ mapOptions: this.mapOption, mapCallback: this.callback }).width('100%').height('100%');
    };
  }
}
```

**Q：在地图绘制路线过程中需要确定某一段路线的方向，以便控制汽车图片旋转一定角度，使车头正对路线方向，应该怎么做？**

**A：**路线起点和终点两端的经纬度坐标相减，通过反正切函数得到弧度值，然后再转角度，这就是路线和正北的夹角度数；然后将图片从正北方向旋转该度数，使得车头正对路线方向。

完整代码示例如下：

```ts
import { map, mapCommon, MapComponent } from '@kit.MapKit';
import { AsyncCallback } from '@kit.BasicServicesKit';
import { UIContext, window } from '@kit.ArkUI';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct MarkerDemo {
  private mapOption?: mapCommon.MapOptions;
  private mapController?: map.MapComponentController;
  private callback?: AsyncCallback<map.MapComponentController>;
  private mapPolyline?: map.MapPolyline;
  private mapEventManager?: map.MapEventManager;
  positions: mapCommon.LatLng[] = [{ longitude: 118.78, latitude: 31.965 }, { longitude: 118.79, latitude: 31.975 },
    { longitude: 118.79, latitude: 31.982 }];

  //显示页面时设置沉浸式效果
  onPageShow(): void {
    window.getLastWindow(new UIContext().getHostContext() as common.UIAbilityContext, (err, win) => {
      const errCode: number = err.code;
      if (errCode) {
        console.error(`Failed to obtain the window. Cause code: ${err.code}, message: ${err.message}`);
        return;
      }
      win.setWindowLayoutFullScreen(true);
    });
  }

  //隐藏页面时解除沉浸式效果
  onPageHide(): void {
    window.getLastWindow(new UIContext().getHostContext() as common.UIAbilityContext, (err, win) => {
      const errCode: number = err.code;
      if (errCode) {
        console.error(`Failed to obtain the window. Cause code: ${err.code}, message: ${err.message}`);
        return;
      }
      win.setWindowLayoutFullScreen(false);
    });
  }

  aboutToAppear(): void {
    this.mapOption = {
      position: {
        target: this.positions[0],
        zoom: 15
      }
    };
    this.callback = async (err, mapController) => {
      if (!err) {
        this.mapController = mapController;
        // polyline初始化参数
        let polylineOption: mapCommon.MapPolylineOptions = {
          points: this.positions,
          clickable: true,
          startCap: mapCommon.CapStyle.ROUND,
          endCap: mapCommon.CapStyle.ROUND,
          geodesic: false,
          jointType: mapCommon.JointType.ROUND,
          patterns: [{ type: 0, length: 100 }],
          visible: true,
          width: 50,
          zIndex: 10,
          gradient: false,
          colors: [0xff000ff00, 0xff000ff00],
          customTexture: $r('app.media.icon'),
        };
        // 创建polyline
        this.mapPolyline = await this.mapController.addPolyline(polylineOption);

        this.mapEventManager = this.mapController.getEventManager();

        this.mapEventManager.on('polylineClick', (polyline: map.MapPolyline) => {
          console.info('polylineClick', `callback polyline = ${polyline.getId()}`);
        });
        // 第一段路线起点和终点两端的经纬度坐标相减
        let startY = this.positions[1].longitude - this.positions[0].longitude;
        let startX = this.positions[1].latitude - this.positions[0].latitude;
        // 通过反正切函数得到的弧度值再转角度
        const angle: number = Math.atan2(startY, startX) * 180 / Math.PI;
        console.info('angle: ' + angle + '');
        // 地图标记
        let markerOptions: mapCommon.MarkerOptions = {
          position: this.positions[0],
          icon: $r('app.media.Car'),
          // 设置图片旋转角度
          rotation: angle,
          clickable: true,
        };
        await this.mapController?.addMarker(markerOptions);
      }
    };
  }

  build() {
    Stack() {
      Column() {
        MapComponent({
          mapOptions: this.mapOption,
          mapCallback: this.callback,
        });
      }.width('100%');
    }.height('100%');
  }
}
```

**Q：应用在用户使用过程中需要知道用户是否进行了地图缩放，是否有地图缩放事件通知？**

**A：**可通过以下方式判断地图是否进行了缩放：

* 通过[on(type: 'cameraChange')](../harmonyos-references/map-map-mapeventmanager.md#oncamerachange)监听地图相机状态变化事件，回调里通过zoom是否变化来判断是否有缩放行为。zoom获取方式为：this.mapController?.getCameraPosition().zoom。
* 参考代码如下：

  ```ts
  import { map, mapCommon, MapComponent } from '@kit.MapKit';
  import { AsyncCallback } from '@kit.BasicServicesKit';
  import { geoLocationManager } from '@kit.LocationKit';

  /**
   *
   * 1、监听用户是否进行地图缩放
   * 2、监听“我的位置”按钮点击事件，并初始化我的位置
   */
  @Entry
  @Component
  struct MapOnChangeZoom {
    private mapOption?: mapCommon.MapOptions;
    private callback?: AsyncCallback<map.MapComponentController>;
    private mapController?: map.MapComponentController;

    aboutToAppear(): void {
      // 地图初始化参数，设置地图中心点坐标及层级
      this.mapOption = {
        position: {
          target: {
            latitude: 30.246,
            longitude: 120.145
          },
          zoom: 17
        },
        zoomControlsEnabled: false,
        myLocationControlsEnabled: true
      };

      // 地图初始化的回调
      this.callback = async (err, mapController) => {
        if (!err) {
          // 获取地图的控制器类，用来操作地图
          this.mapController = mapController;
          // 启用我的位置图层
          this.mapController?.setMyLocationEnabled(true);

          let mapEventManager = mapController.getEventManager();
          let cameraChangeCallback = (position: mapCommon.LatLng) => {
            console.info('cameraChange', `callback position = ${position.longitude}`);
            // 获取当前地图缩放级别，通过zoom是否变化来判断是否有缩放行为
            let zoom = this.mapController?.getCameraPosition().zoom;
            console.info('cameraChange', `callback zoom = ${zoom}`);
          };
          mapEventManager.on('cameraChange', cameraChangeCallback);

          // 监听“我的位置”按钮点击事件
          this.mapController.on('myLocationButtonClick', () => {
            console.info('myLocationButtonClick', `myLocationButtonClick`);
            this.getMyLocation();
          });

          // 初始化我的位置
          this.getMyLocation();
        }
      };
    }

    build() {
      Column() {
        MapComponent({ mapOptions: this.mapOption, mapCallback: this.callback }).width('100%').height('100%');
      };
    }

    // 获取当前位置并视图移动过去
    getMyLocation() {
      geoLocationManager.getCurrentLocation().then(async (result) => {
        let position: geoLocationManager.Location = {
          'latitude': result.latitude,
          'longitude': result.longitude,
          'altitude': 0,
          'accuracy': 0,
          'speed': 0,
          'timeStamp': 0,
          'direction': 0,
          'timeSinceBoot': 0
        };

        this.mapController?.setMyLocation(position);
        // 创建CameraUpdate对象
        let gcj02Position: mapCommon.LatLng = await this.convertCoordinate(result.latitude, result.longitude);
        let latLng: mapCommon.LatLng = {
          latitude: gcj02Position.latitude,
          longitude: gcj02Position.longitude
        };
        let zoom = 17;
        let cameraUpdate = map.newLatLng(latLng, zoom);
        // 以动画方式移动地图相机
        this.mapController?.animateCamera(cameraUpdate, 1000);
      });
    }

    async convertCoordinate(latitude: number, longitude: number): Promise<mapCommon.LatLng> {
      let wgs84Position: mapCommon.LatLng = {
        latitude: latitude,
        longitude: longitude
      };
      let gcj02Position: mapCommon.LatLng =
        await map.convertCoordinate(mapCommon.CoordinateType.WGS84, mapCommon.CoordinateType.GCJ02, wgs84Position);

      return gcj02Position;
    }
  }
  ```
