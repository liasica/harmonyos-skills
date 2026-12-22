---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/location-kit-faq-0002
title: 定位服务持续定位常见问题与排查
breadcrumb: FAQ > 应用服务开发 > 位置服务（Location Kit） > 常见问题 > 定位服务持续定位常见问题与排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:02+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:b4fb394f54381ceb2a3eda018ee995f65d33853de176ef5c11d62af9a2da360d
---

**Q：位置信息请求参数[LocationRequest](../harmonyos-references/js-apis-geolocationmanager.md#locationrequest)指定**优先级类型priority为LocationRequestPriority.ACCURACY\*\*，scenario取值UNSET，使priority参数生效，设置**上报位置信息的时间间隔为1秒**。\*\*

代码片段如下：

```ts
let requestInfo: geoLocationManager.LocationRequest = {
      'priority': geoLocationManager.LocationRequestPriority.ACCURACY, // 精度优先
      'scenario': geoLocationManager.LocationRequestScenario.UNSET,
      'timeInterval': options.intervalTime || 1,
      'distanceInterval': options.spacing || 0,
      'maxAccuracy': 0
    }

    geoLocationManager.on('locationChange', requestInfo, (location) => {
      locationChange(location) // 处理location数据
      console.warn(`pcb callback ${JSON.stringify(location)}`)
    });
```

**A：**位置请求中位置信息优先级类型(LocationRequestPriority)为精度优先(ACCURACY)，该定位精度优先策略主要以GNSS定位技术为主，但是在**GNSS提供稳定位置结果之前会使用网络定位技术**提供服务；

这两种定位模式允许的**最小时间间隔不同，GNSS定位时为1秒，网络定位时为20秒**，当设置值小于最小间隔时，以最小时间间隔生效；所以导致**初始时使用的是网络定位时间间隔大概是20秒**，在GNSS提供稳定位置结果后时间间隔大概是1秒。

在持续定位过程中，如果超过30秒无法获取GNSS定位结果则使用网络定位技术。对设备的硬件资源消耗较大，功耗较大。

需要注意的是，用户处于室内场景时，会使用网络定位技术获取位置。即使在请求参数[LocationRequest](../harmonyos-references/js-apis-geolocationmanager.md#locationrequest)或[ContinuousLocationRequest](../harmonyos-references/js-apis-geolocationmanager.md#continuouslocationrequest12)设置上报时间间隔为1秒，也会20秒上报一次。在室外GNSS定位信号稳定时，会按照指定时间间隔上报。

**Q：实时导航等场景下，应用可能需要退至后台并持续更新位置信息，如何实现后台持续定位长时任务？**

**A：**具体步骤如下：

1. 在module.json5文件的requestPermissions中声明位置权限和后台运行位置权限。

   ```json
   {
           "name" : "ohos.permission.LOCATION",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "inuse"
           },
           "reason": "$string:location_use"
         },
         {
           "name" : "ohos.permission.APPROXIMATELY_LOCATION",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "inuse"
           },
           "reason": "$string:location_use"
         },
         {
           "name" : "ohos.permission.LOCATION_IN_BACKGROUND",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "always"
           },
           "reason": "$string:location_use"
         },
         {
           "name" : "ohos.permission.KEEP_BACKGROUND_RUNNING",
           "usedScene": {
             "abilities": [
               "EntryAbility"
             ],
             "when": "always"
           },
           "reason": "$string:location_use"
         }
   ```
2. 在module.json5文件中为需要使用长时任务的UIAbility声明长时任务类型backgroundModes为location。

   ```json
   "abilities": [
         {
           "name": "EntryAbility",
           "srcEntry": "./ets/entryability/EntryAbility.ets",
           "description": "$string:EntryAbility_desc",
           "icon": "$media:layered_image",
           "label": "$string:EntryAbility_label",
           "startWindowIcon": "$media:startIcon",
           "startWindowBackground": "$color:start_window_background",
           "exported": true,
           "backgroundModes": ["location"],// 声明支持定位后台模式
           "skills": [
             {
               "entities": [
                 "entity.system.home"
               ],
               "actions": [
                 "ohos.want.action.home"
               ]
             }
           ]
         }
       ],
   ```
3. 添加后台应用的相关信息。

   ```ts
   let wantAgentInfo: wantAgent.WantAgentInfo = {
         // 添加需要被拉起应用的bundleName和abilityName
         wants: [
           {
             bundleName: 'com.example.backgroundtask',
             abilityName: 'EntryAbility'
           }
         ],
         // 指定点击通知栏消息后的动作是拉起ability
         actionType: wantAgent.OperationType.START_ABILITY,
         // 使用者自定义的一个私有值
         requestCode: 0,
         // 点击通知后，动作执行属性
         actionFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG],
       };
   ```
4. 向用户申请位置权限。

   ```ts
   // 启动定位之前先申请位置权限
               await reqPermissionsFromUser(['ohos.permission.APPROXIMATELY_LOCATION', 'ohos.permission.LOCATION'],
                 this.getUIContext().getHostContext() as common.UIAbilityContext);
   ```
5. 启动长时任务时，长时任务类型配置为location。

   ```ts
   let list: Array<string> = ['location']; // 注意长时任务类型
             backgroundTaskManager.startBackgroundRunning(this.context, list, wantAgentObj)
               .then(async () => {
                 console.info('Operation startBackgroundRunning succeeded');
                 // 此处执行具体的长时任务逻辑，该示例中为获取位置信息
                 if (!geoLocationManager.isLocationEnabled()) {
                   this.message = 'permission error';
                 }
                 let request: geoLocationManager.ContinuousLocationRequest = {
                   'interval': 1,
                   'locationScenario': geoLocationManager.UserActivityScenario.NAVIGATION
                 };
                 try {
                   geoLocationManager.on('locationChange', request, (location: geoLocationManager.Location) => {
                     this.latitude = location.latitude;
                     this.longitude = location.longitude;
                   });
                 } catch (err) {
                   this.message = JSON.stringify(err);
                 }
               })
               .catch((error: BusinessError) => {
                 console.error(`Failed to Operation startBackgroundRunning. code is ${error.code} message is ${error.message}`);
               });
   ```

前台定位与后台定位是两套独立的权限，需注意以下区别和依赖关系：

* 前台定位权限：ohos.permission.APPROXIMATELY\_LOCATION（模糊定位）和ohos.permission.LOCATION（精确定位），通过运行时弹窗授予。
* 后台定位权限：ohos.permission.LOCATION\_IN\_BACKGROUND，由于安全隐私要求，系统不允许应用通过弹窗方式授予该权限，需引导用户前往设置界面手动选择“始终允许”。设置路径为：设置 > 隐私与安全 > 位置 > 具体应用，或设置 > 应用和元服务 > 具体应用 > 位置。
* 权限依赖：申请后台位置权限前必须先获得前台位置权限，因此module.json5中应同时声明前台与后台权限。
* 权限生效判断：仅授权前台权限时，应用在前台可正常获取位置，退至后台后定位回调会停止上报；只有用户额外授予了“始终允许”（即后台权限生效），应用在后台才能继续收到位置信息。检查后台定位权限是否已授予，可调用abilityAccessCtrl的checkAccessToken方法进行判断，若未授予则提示用户前往设置页开启：

  ```ts
  const atManager = abilityAccessCtrl.createAtManager();
  const appInfo = atManager.getApplicationInfoSync(context.applicationInfo.name);
  const result = atManager.checkAccessToken(appInfo.accessTokenId, 'ohos.permission.LOCATION_IN_BACKGROUND');
  if (result === 0) {
    // 后台定位权限已授予
  } else {
    // 引导用户前往设置页开启“始终允许”
  }
  ```

完整代码：

```screen
import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
import { abilityAccessCtrl, common, Permissions, WantAgent, wantAgent } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { geoLocationManager } from '@kit.LocationKit';

async function reqPermissionsFromUser(permissions: Array<Permissions>,
  context: common.UIAbilityContext): Promise<boolean> {
  let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
  // requestPermissionsFromUser会判断权限的授权状态来决定是否唤起弹窗
  let data = await atManager.requestPermissionsFromUser(context, permissions);
  let grantStatus: Array<number> = data.authResults;
  let length: number = grantStatus.length;
  for (let i = 0; i < length; i++) {
    if (grantStatus[i] === 0) {
      return true; // 用户授权，可以继续访问目标操作
    }
  }
  return false; // 授权失败
}

@Entry
@Component
struct Index {
  @State message: string = 'ContinuousTask';
  @State latitude: number = 0;
  @State longitude: number = 0;
  // 通过getUIContext().getHostContext()方法，来获取page所在的UIAbility上下文
  private context: Context | undefined = this.getUIContext().getHostContext();

  startContinuousTask() {
    let wantAgentInfo: wantAgent.WantAgentInfo = {
      // 添加需要被拉起应用的bundleName和abilityName
      wants: [
        {
          bundleName: 'com.example.backgroundtask',
          abilityName: 'EntryAbility'
        }
      ],
      // 指定点击通知栏消息后的动作是拉起ability
      actionType: wantAgent.OperationType.START_ABILITY,
      // 使用者自定义的一个私有值
      requestCode: 0,
      // 点击通知后，动作执行属性
      actionFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG],
    };

    try {
      // 通过wantAgent模块下getWantAgent方法获取WantAgent对象
      wantAgent.getWantAgent(wantAgentInfo).then((wantAgentObj: WantAgent) => {
        try {
          let list: Array<string> = ['location']; // 注意长时任务类型
          backgroundTaskManager.startBackgroundRunning(this.context, list, wantAgentObj)
            .then(async () => {
              console.info('Operation startBackgroundRunning succeeded');
              // 此处执行具体的长时任务逻辑，该示例中为获取位置信息
              if (!geoLocationManager.isLocationEnabled()) {
                this.message = 'permission error';
              }
              let request: geoLocationManager.ContinuousLocationRequest = {
                'interval': 1,
                'locationScenario': geoLocationManager.UserActivityScenario.NAVIGATION
              };
              try {
                geoLocationManager.on('locationChange', request, (location: geoLocationManager.Location) => {
                  this.latitude = location.latitude;
                  this.longitude = location.longitude;
                });
              } catch (err) {
                this.message = JSON.stringify(err);
              }
            })
            .catch((error: BusinessError) => {
              console.error(`Failed to Operation startBackgroundRunning. code is ${error.code} message is ${error.message}`);
            });
        } catch (error) {
          console.error(`Failed to Operation startBackgroundRunning. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
        }
      });
    } catch (error) {
      console.error(`Failed to Operation getWantAgent. code is ${(error as BusinessError).code} message is ${(error as BusinessError).message}`);
    }
  }

  stopContinuousTask() {
    backgroundTaskManager.stopBackgroundRunning(this.context).then(async () => {
      console.info(`Succeeded in operationing stopBackgroundRunning.`);
    }).catch((err: BusinessError) => {
      console.error(`Failed to operation stopBackgroundRunning. Code is ${err.code}, message is ${err.message}`);
    });
  }

  build() {
    Row() {
      Column() {
        Button('启动后台定位任务')
          .width(250)
          .height(40)
          .onClick(async () => {
            // 启动定位之前先申请位置权限
            await reqPermissionsFromUser(['ohos.permission.APPROXIMATELY_LOCATION', 'ohos.permission.LOCATION'],
              this.getUIContext().getHostContext() as common.UIAbilityContext);
            this.startContinuousTask();
          });

        Button('取消后台长时任务')
          .margin({ top: 10, bottom: 10 })
          .width(250)
          .height(40)
          .onClick(() => {
            this.stopContinuousTask();
          });

        Text(`latitude: ${this.latitude}`);
        Text(`longitude: ${this.longitude}`);
      }
      .width('100%');
    }
    .height('100%');
  }
}
```

**Q：后台持续定位时，系统如何平衡精度与功耗？应用如何监听位置提供者变化并动态调整定位策略？**

**A：**系统底层融合了GNSS、基站、WLAN、蓝牙等多种定位技术。应用无需手动开关硬件，只需在[ContinuousLocationRequest](../harmonyos-references/js-apis-geolocationmanager.md#continuouslocationrequest12)中声明业务场景或功耗场景，系统会自动匹配最优的技术组合与降级策略。

用户活动场景：如NAVIGATION（导航）、TRAJECTORY\_TRACKING（轨迹记录）、SPORT（运动）。导航类以GNSS为主，若30秒无GNSS结果会自动降级到网络定位兜底。

功耗场景：如LOW\_POWER\_CONSUMPTION（低功耗）。主要使用基站/WLAN定位，精度下降明显（可达数百米），但功耗极低，适合后台仅需粗略位置的场景。

interval（上报间隔）影响的是回调频率，而非GNSS芯片的底层工作频率。想真正省电，关键在切换场景参数，而非单纯拉长interval。

监听位置提供者变化并动态调整定位策略，需要区分“系统位置总开关”和“单次结果的定位来源”，两者处理方式完全不同：

1. 监听系统位置服务开关：通过[geoLocationManager.on('locationEnabledChange')](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanageronlocationenabledchange)订阅位置服务状态变化。当用户在系统设置中关闭或开启定位时触发，应用应停止当前订阅，并根据新状态决定是否用新的场景参数重新订阅。
2. 检查单次结果来源：在位置回调中，Location对象包含可选的sourceType字段（如GNSS、NETWORK），描述的是当前这条结果来自哪种技术，并非独立的切换通知。应用可记录上一次来源进行比对，但不能仅因来源变成NETWORK就立即重启定位，应结合accuracy和业务需求综合判断。
3. 动态调整请求参数：根据业务状态（如导航中与仅后台保活）或错误事件（locationError），在同一个请求实例上调整参数，能避免“取消再重订”带来的额外开销。

**Q：后台持续位置订阅时，锁屏休眠后回调间隔被拉长、室内坐标漂移、偶尔收不到locationChange回调，如何设计降级策略？**

**A：**锁屏休眠后出现回调间隔拉长、坐标漂移、回调中断三个现象，分别对应不同原因，需要分开归因再统一设计降级策略。

1. 回调间隔被拉长：长时任务（LOCATION类型）保证应用进程在后台不被挂起或终止，但不承诺定位回调频率不受系统功耗管控影响。设备锁屏进入休眠态后，系统会对GNSS芯片的持续工作、传感器调度进行降频，高频订阅请求在休眠态会被系统按功耗策略重新调度，实际回调间隔因此被拉长。这是系统行为，不是订阅失效，应用侧无法通过重新订阅强制恢复高频，只能通过合理的场景声明让系统给出最优调度。
2. 室内坐标漂移：室内GNSS信号被建筑物遮挡、多径反射严重，系统会自动降级到网络定位（Wi-Fi、基站融合），精度从米级下降到几十甚至几百米，在轨迹上表现为漂移和锯齿。可以通过回调中Location对象的locationType字段区分定位来源，并结合accuracy（精度半径，单位米）对每个点做质量评估。
3. 回调中断：常见原因有三类。一是长时任务被系统或用户取消，可通过[backgroundTaskManager.on('continuousTaskCancel')](../harmonyos-references/js-apis-resourceschedule-backgroundtaskmanager.md#backgroundtaskmanageroncontinuoustaskcancel15)监听。二是用户在设置中把位置权限从“始终允许”改为“使用期间”，后台定位权限失效。三是设备深度休眠时GNSS芯片被暂停，恢复后订阅仍有效但中间存在空洞。

降级策略设计的核心思路是用场景化参数代替固定高频参数，让系统在不同状态下自主选择最优的定位方式和频率，应用侧只做质量过滤和轨迹补偿。

* 前台高精度档：使用[ContinuousLocationRequest](../harmonyos-references/js-apis-geolocationmanager.md#continuouslocationrequest12)配置locationScenario为UserActivityScenario.TRAJECTORY\_TRACKING（轨迹记录场景）或NAVIGATION，interval设为1~2秒，系统会优先使用GNSS。
* 锁屏/后台降级档：切换为PowerConsumptionScenario.LOW\_POWER或将interval放宽到5~10秒，通过先off再on重新订阅生效。轨迹记录类应用不建议在后台维持高频订阅，既会被系统限频，又徒增功耗。
* 静止检测进一步降档：连续多个点速度接近0且位移小于精度半径时，可放宽到30秒一档，检测到恢复移动后切回升档。
* 漂移过滤：根据locationType和accuracy给每个点打质量分，精度差于阈值的点不直接入轨迹或降权处理，结合速度合理性校验丢弃异常点。
* 轨迹连续性补偿：回调中断后恢复时，先用[geoLocationManager.getLastLocation()](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanagergetlastlocation)取缓存位置补点，并在轨迹中对空洞区间做标记或插值。轨迹点先落本地数据库，批量上报，减少网络唤醒次数。
* 可靠性兜底：监听continuousTaskCancel事件，任务被取消时立即停止订阅、保存轨迹并提示用户。监听权限变化，权限被收回时引导用户重新授权。

以下示例代码包含长时任务申请、动态降级切换、漂移过滤和任务取消监听，module.json5配置参考前述配置。

```ts
import { geoLocationManager } from '@kit.LocationKit';
import { backgroundTaskManager } from '@kit.BackgroundTasksKit';
import { wantAgent, WantAgent, Context } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';
以下示例代码包含长时任务申请、动态降级切换、漂移过滤和任务取消监听，module.json5配置。

// 定位档位：前台高精度/后台低功耗/静止超低频
enum TrackMode {
  HIGH_PRECISION = 0,
  BACKGROUND = 1,
  STATIONARY = 2
}

// 轨迹点业务模型
class TrackPoint {
  latitude: number = 0;
  longitude: number = 0;
  accuracy: number = 0;          // 精度半径，米
  speed: number = 0;             // 米/秒
  locationType: number = 0;      // 定位来源：1-GNSS、2-网络、3-室内高精度
  timestamp: number = 0;
  isFiltered: boolean = false;   // 是否为降权/过滤点
}

class TrackLocationService {
  private context: Context;
  private currentMode: TrackMode = TrackMode.HIGH_PRECISION;
  private lastPoint: TrackPoint | null = null;
  private stationaryCount: number = 0;   // 连续静止点计数
  private readonly trackBuffer: TrackPoint[] = [];

  // 位置回调：定义为类的箭头函数属性，避免在方法内部声明函数
  private readonly locationCallback = (location: geoLocationManager.Location): void => {
    this.onLocation(location);
  };

  // 长时任务取消回调：任务被系统或用户取消时触发
  private readonly taskCancelCallback =
    (info: backgroundTaskManager.ContinuousTaskCancelInfo): void => {
      console.warn(`continuousTask cancelled, reason: ${info.cancelReason}`);
      this.stopTrack();
    };

  constructor(context: Context) {
    this.context = context;
  }

  // 启动轨迹记录：申请长时任务、开启订阅、监听任务取消
  async startTrack(): Promise<void> {
    try {
      const wantAgentInfo: wantAgent.WantAgentInfo = {
        wants: [
          {
            bundleName: 'com.example.trackapp',
            abilityName: 'EntryAbility'
          }
        ],
        actionType: wantAgent.OperationType.START_ABILITY,
        requestCode: 0,
        actionFlags: [wantAgent.WantAgentFlags.UPDATE_PRESENT_FLAG]
      };
      const wantAgentObj: WantAgent = await wantAgent.getWantAgent(wantAgentInfo);
      // 申请LOCATION类型长时任务，保证后台进程不被挂起
      const res: backgroundTaskManager.ContinuousTaskNotification =
        await backgroundTaskManager.startBackgroundRunning(
          this.context, ['location'], wantAgentObj);
      console.info(`startBackgroundRunning ok, id: ${res.notificationId}`);

      // 监听长时任务取消事件，避免订阅被切断却无感知
      backgroundTaskManager.on('continuousTaskCancel', this.taskCancelCallback);
      this.subscribe(TrackMode.HIGH_PRECISION);
    } catch (error) {
      const e: BusinessError = error as BusinessError;
      console.error(`startTrack failed: ${e.code} ${e.message}`);
    }
  }

  // 按档位重新订阅：切换档位时必须先off再on，参数才生效
  private subscribe(mode: TrackMode): void {
    try {
      geoLocationManager.off('locationChange', this.locationCallback);
    } catch (err) {
      // 首次订阅时off会抛错，静默处理
    }
    this.currentMode = mode;
    let request: geoLocationManager.ContinuousLocationRequest;
    if (mode === TrackMode.HIGH_PRECISION) {
      // 前台轨迹记录：轨迹跟踪场景，系统优先GNSS，高频上报
      request = {
        interval: 2,
        locationScenario: geoLocationManager.UserActivityScenario.TRAJECTORY_TRACKING
      };
    } else if (mode === TrackMode.BACKGROUND) {
      // 锁屏/后台：低功耗场景，系统自主调度GNSS与网络定位，降低频率
      request = {
        interval: 10,
        locationScenario: geoLocationManager.PowerConsumptionScenario.LOW_POWER
      };
    } else {
      // 静止状态：超低频保活，检测到移动后立即升档
      request = {
        interval: 30,
        locationScenario: geoLocationManager.PowerConsumptionScenario.LOW_POWER
      };
    }
    try {
      geoLocationManager.on('locationChange', request, this.locationCallback);
      console.info(`subscribe mode: ${mode}`);
    } catch (err) {
      const e: BusinessError = err as BusinessError;
      console.error(`subscribe failed: ${e.code} ${e.message}`);
    }
  }

  // 前后台切换入口：锁屏/退后台时调用
  switchToBackground(): void {
    if (this.currentMode === TrackMode.HIGH_PRECISION) {
      this.subscribe(TrackMode.BACKGROUND);
    }
  }

  // 回到前台时调用
  switchToForeground(): void {
    this.stationaryCount = 0;
    this.subscribe(TrackMode.HIGH_PRECISION);
    // 中断补偿：取一次缓存位置，填补回调空洞
    this.fillGapWithLastLocation();
  }

  // 位置回调处理：质量过滤、静止检测、降级决策
  private onLocation(location: geoLocationManager.Location): void {
    const point: TrackPoint = new TrackPoint();
    point.latitude = location.latitude;
    point.longitude = location.longitude;
    point.accuracy = location.accuracy;
    point.speed = location.speed;
    point.locationType = location.locationType;
    point.timestamp = location.time;

    // 漂移过滤：室内网络定位且精度差于50米的点标记为降权点，不参与轨迹平滑
    if (point.locationType === 2 && point.accuracy > 50) {
      point.isFiltered = true;
    }
    // 速度合理性校验：与上一点推算速度超过55m/s（约200km/h）视为漂移点
    if (this.lastPoint !== null) {
      const dt: number = (point.timestamp - this.lastPoint.timestamp) / 1000;
      if (dt > 0) {
        const dist: number = this.distanceMeters(this.lastPoint, point);
        if (dist / dt > 55) {
          point.isFiltered = true;
        }
      }
    }

    this.trackBuffer.push(point);
    if (this.trackBuffer.length >= 20) {
      this.flushBuffer(); // 批量落盘/上报，减少网络唤醒
    }

    // 静止检测：速度低于0.5m/s且位移小于精度半径，连续10个点后降档
    if (point.speed < 0.5 && this.lastPoint !== null &&
      this.distanceMeters(this.lastPoint, point) < point.accuracy) {
      this.stationaryCount++;
      if (this.stationaryCount >= 10 && this.currentMode !== TrackMode.STATIONARY) {
        this.subscribe(TrackMode.STATIONARY);
      }
    } else {
      this.stationaryCount = 0;
      // 恢复移动：立即从静止档升回后台档或前台档
      if (this.currentMode === TrackMode.STATIONARY) {
        this.subscribe(TrackMode.BACKGROUND);
      }
    }
    this.lastPoint = point;
  }

  // 用系统缓存位置补回调空洞
  private fillGapWithLastLocation(): void {
    try {
      const cached: geoLocationManager.Location = geoLocationManager.getLastLocation();
      const gapPoint: TrackPoint = new TrackPoint();
      gapPoint.latitude = cached.latitude;
      gapPoint.longitude = cached.longitude;
      gapPoint.accuracy = cached.accuracy;
      gapPoint.speed = cached.speed;
      gapPoint.locationType = cached.locationType;
      gapPoint.timestamp = cached.time;
      gapPoint.isFiltered = true; // 缓存点标记为补点，不与正常点混淆
      this.trackBuffer.push(gapPoint);
      console.info('gap filled by lastLocation');
    } catch (err) {
      // 缓存不可用时静默跳过
    }
  }

  // 停止轨迹记录：取消订阅、停止长时任务、落盘
  stopTrack(): void {
    try {
      geoLocationManager.off('locationChange', this.locationCallback);
      backgroundTaskManager.off('continuousTaskCancel', this.taskCancelCallback);
      this.flushBuffer();
      backgroundTaskManager.stopBackgroundRunning(this.context);
      console.info('track stopped');
    } catch (err) {
      const e: BusinessError = err as BusinessError;
      console.error(`stopTrack failed: ${e.code}`);
    }
  }

  // 批量写入本地数据库或上报
  private flushBuffer(): void {
    if (this.trackBuffer.length === 0) {
      return;
    }
    console.info(`flush ${this.trackBuffer.length} points`);
    this.trackBuffer.splice(0, this.trackBuffer.length);
  }

  // 两点间球面距离，单位米
  private distanceMeters(a: TrackPoint, b: TrackPoint): number {
    const rad: number = Math.PI / 180;
    const dLat: number = (b.latitude - a.latitude) * rad;
    const dLon: number = (b.longitude - a.longitude) * rad;
    const lat1: number = a.latitude * rad;
    const lat2: number = b.latitude * rad;
    const h: number = Math.sin(dLat / 2) ** 2 +
      Math.cos(lat1) * Math.cos(lat2) * Math.sin(dLon / 2) ** 2;
    return 2 * 6371000 * Math.asin(Math.sqrt(h));
  }
}
```

在页面生命周期中接入档位切换：

```ts
import { UIAbility } from '@kit.AbilityKit';

export default class EntryAbility extends UIAbility {
  private trackService: TrackLocationService | null = null;

  onCreate(): void {
    this.trackService = new TrackLocationService(this.context);
  }

  // 退后台/锁屏：降档
  onBackground(): void {
    this.trackService?.switchToBackground();
  }

  // 回前台：升档并补点
  onForeground(): void {
    this.trackService?.switchToForeground();
  }
}
```

室内场景若为商场、机场、高铁站、医院等场所，可申请开通室内高精度定位能力，回调中locationType为3时精度可达10~20米，能显著缓解室内漂移。轨迹点建议先写入本地数据库，按批次上报，避免每个点都唤醒网络。被过滤的降权点建议保留但打标，绘制轨迹时用平滑算法处理，不要直接丢弃，否则空洞会破坏连续性。

**Q：其他应用未运行时，应用如何获取设备位置信息？定位原理是什么？**

**A：**[Location Kit（位置服务）](../harmonyos-guides/location-kit.md)是系统级位置服务，由系统维护运行，不依赖某个特定定位应用是否在前台。位置子系统使用多种定位技术提供服务：GNSS定位（适用于室外导航等场景，通过搜索卫星信号计算定位结果）、网络定位技术（包括基站定位和WLAN/蓝牙定位，适用于室内场景，通过扫描周围Wi-Fi/基站信息上报云端获取定位结果）。应用需申请位置权限并经用户授权后，方可调用[geoLocationManager.on('locationChange')](../harmonyos-references/js-apis-geolocationmanager.md#geolocationmanageronlocationchange)等接口获取设备位置信息。未申请位置权限或未经用户授权的应用无权获取位置信息。

**Q：后台定位权限如何授予？为什么申请后台定位权限时没有弹窗？**

**A：**后台定位权限（ohos.permission.LOCATION\_IN\_BACKGROUND）由于安全隐私要求，系统不允许应用通过弹窗方式授予，需引导用户前往设置界面手动选择“始终允许”。设置路径为：设置 > 隐私与安全 > 位置 > 具体应用，或设置 > 应用和元服务 > 具体应用 > 位置。申请后台位置权限前必须先获得前台位置权限（ohos.permission.APPROXIMATELY\_LOCATION和ohos.permission.LOCATION）。
