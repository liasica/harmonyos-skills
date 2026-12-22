---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-windmana-faq-0010
title: 应用多窗口多实例管理常见问题
breadcrumb: FAQ > 应用框架开发 > UI框架 > 窗口管理 > 常见问题 > 应用多窗口多实例管理常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:52+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:fc9854ecea116b49cac50df017a5004bcf105ea93da87a9129f668a8a59c50a7
---

**Q：如何实现一个应用的窗口多开功能，点击按钮可以打开一个独立的窗口，每个窗口都互不干扰，可以单独的打开与关闭？**

**A：**打开多个互不干扰的独立窗口，可以通过startAbility打开多个UIAbility实例实现，每个UIAbility实例通过WindowStage持有一个主窗口，各个主窗口可以实现独立的功能。参考示例如下：

1. DocumentListPage.ets：通过EntryAbility加载该页面，该页面通过startAbility打开DocumentAbility加载DocumentPage页面。

   ```ts
   import { common, Want } from '@kit.AbilityKit';

   @Entry
   @Component
   struct DocumentListPage {
     private index: number = 1;
     @State docs: number[] = [];
     private context = this.getUIContext().getHostContext() as common.UIAbilityContext;

     build() {
       Row() {
         Column({ space: 10 }) {
           Button('新建文档')
             .onClick(() => {
               // 添加文档
               this.docs.push(this.index);
               // 跳转的目的地want,参数须根据实际情况替换
               let want: Want = {
                 deviceId: '',
                 bundleName: 'com.example.myapplication',
                 moduleName: 'entry',
                 abilityName: 'DocumentAbility',
                 parameters: {
                   instanceKey: 'idx_' + this.index++
                 }
               };
               // 跳转
               this.context.startAbility(want);
             });

           ForEach(this.docs, (idx: number) => {
             Row({ space: 10 }) {
               Image('')
                 .width(20)
                 .aspectRatio(1)
                 .backgroundColor(Color.Blue);

               Text(`文档${idx}`)
                 .fontSize(18)
                 .onClick(() => {
                   // 跳转的目的地want,参数须根据实际情况替换
                   let want: Want = {
                     deviceId: '',
                     bundleName: 'com.example.myapplication',
                     moduleName: 'entry',
                     abilityName: 'DocumentAbility',
                     parameters: {
                       instanceKey: 'idx_' + idx
                     }
                   };
                   // 跳转
                   this.context.startAbility(want);
                 });
             }.width('100%');
           });
         }
         .width('100%')
         .height('100%')
         .padding(20);
       };
     }
   }
   ```
2. DocumentAbility.ets：提供DocumentPage页面的UIAbility组件创建、销毁、前后台切换等生命周期回调。

   ```ts
   import { UIAbility } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';
   import { window } from '@kit.ArkUI';

   export default class DocumentAbility extends UIAbility {
     onCreate(): void {
       hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onCreate');
     }

     onDestroy(): void {
       hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onDestroy');
     }

     onWindowStageCreate(windowStage: window.WindowStage): void {
       hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageCreate');

       windowStage.loadContent('pages/DocumentPage', (err) => {
         if (err.code) {
           hilog.error(0x0000, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err) ?? '');
           return;
         }
         hilog.info(0x0000, 'testTag', 'Succeeded in loading the content.');
       });
     }

     onWindowStageDestroy(): void {
       hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
     }

     onForeground(): void {
       // Ability has brought to foreground
       hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onForeground');
     }

     onBackground(): void {
       // Ability has back to background
       hilog.info(0x0000, 'testTag', '%{public}s', 'Ability onBackground');
     }
   };
   ```
3. DocumentPage.ets：DocumentAbility拉起的页面详情，支持跳转回DocumentListPage页面。

   ```ts
   import { common, Want } from '@kit.AbilityKit';

   @Entry
   @Component
   struct DocumentPage {
     private context = this.getUIContext().getHostContext() as common.UIAbilityContext;
     @State content: string = '';

     build() {
       Row() {
         Column({ space: 10 }) {
           Row({ space: 10 }) {
             SymbolGlyph($r('sys.symbol.arrow_left_circle'))
               .fontSize(50)
               .onClick(() => {
                 // 跳转的目的地want,参数须根据实际情况替换
                 let want: Want = {
                   deviceId: '',
                   bundleName: 'com.example.myapplication',
                   moduleName: 'entry',
                   abilityName: 'EntryAbility',
                 };
                 // 跳转
                 this.context.startAbility(want);
               });
             Text('这里是标题，点前面符号跳转')
               .fontSize(30)
               .fontWeight(FontWeight.Bold);
           }
           .width('100%');

           Divider();
           TextArea({
             placeholder: '请输入文档内容',
             text: this.content
           })
             .layoutWeight(1)
             .onChange(val => this.content = val);
         }
         .width('100%')
         .height('100%')
         .padding(10);
       };
     }
   }
   ```
4. module.json5：abilities增加DocumentAbility配置。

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
     },
     {
       "name": "DocumentAbility",
       "srcEntry": "./ets/entryability/DocumentAbility.ets",
       "description": "$string:DocumentAbility_desc",
       "icon": "$media:layered_image",
       "label": "$string:DocumentAbility_label",
       "launchType": "specified",
       "startWindowIcon": "$media:startIcon",
       "startWindowBackground": "$color:start_window_background"
     }
   ],
   ```

**Q：如何在折叠屏展开情况下实现应用内分屏，最多展示3个窗口？**

**A：**借助系统全景多窗能力及应用内分屏能力，在折叠屏展开情况下最多展示3个窗口。通过[MultiWindowEntryInAPP](../harmonyos-references/ui-design-multiwindowentryinapp-api.md)组件配置需拉起的bundleName与UIAbility（仅限本应用，无法拉起其他应用），单击组件进入分屏（双窗口），在分屏状态下再点击组件进入全景多窗（三窗口）。参考示例如下：

1. 主页面中使用MultiWindowEntryInAPP组件，配置Want参数拉起本应用的UIAbility进入分屏。

   ```ts
   import { bundleManager, Want } from '@kit.AbilityKit';
   import { MultiWindowEntryInAPP } from '@kit.UIDesignKit';

   // 获取本应用包名
   function getSelfBundleName(): string {
     const info: bundleManager.BundleInfo = bundleManager.getBundleInfoForSelfSync(
       bundleManager.BundleFlag.GET_BUNDLE_INFO_DEFAULT
     );
     return info.name;
   }

   // 构建分屏Want，指定要拉起的UIAbility及参数
   function buildSplitWant(detailKey: string): Want {
     return {
       bundleName: getSelfBundleName(),
       moduleName: 'entry',
       abilityName: 'SplitDetailAbility',
       parameters: {
         'detailKey': detailKey
       }
     };
   }

   @Entry
   @Component
   struct Index {
     @State splitWant: Want = buildSplitWant('default');

     build() {
       Column() {
         Text('主页内容')
           .fontSize(20)
           .margin({ top: 20 })

         // 点击MultiWindowEntryInAPP组件进入分屏
         // 分屏状态下再次点击进入全景多窗
         MultiWindowEntryInAPP({ want: this.splitWant })
           .size({ width: 40, height: 40 })
           .margin({ top: 20 })
       }
       .width('100%')
       .height('100%')
       .justifyContent(FlexAlign.Center)
     }
   }
   ```
2. SplitDetailAbility.ets：分屏UIAbility，处理Want参数并加载分屏页面。

   ```ts
   import { AbilityConstant, UIAbility, Want } from '@kit.AbilityKit';
   import { window } from '@kit.ArkUI';

   export default class SplitDetailAbility extends UIAbility {
     private instanceStorage: LocalStorage = new LocalStorage();

     onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
       this.applyWant(want);
     }

     onNewWant(want: Want, launchParam: AbilityConstant.LaunchParam): void {
       this.applyWant(want);
     }

     private applyWant(want: Want): void {
       if (want.parameters) {
         const params: Record = want.parameters;
         const detailKey: string = (params['detailKey'] as string) ?? '';
         this.instanceStorage.setOrCreate('detailKey', detailKey);
       }
     }

     onWindowStageCreate(windowStage: window.WindowStage): void {
       windowStage.loadContent('pages/SplitDetailPage', this.instanceStorage, (err) => {
         if (err.code) {
           return;
         }
       });
     }
   }
   ```
3. SplitDetailPage.ets：分屏页面，通过@StorageProp接收LocalStorage中的参数。

   ```ts
   @Entry
   @Component
   struct SplitDetailPage {
     @StorageProp('detailKey') detailKey: string = '';

     build() {
       Column() {
         Text(`分屏内容：${this.detailKey}`)
           .fontSize(20)
       }
       .width('100%')
       .height('100%')
       .justifyContent(FlexAlign.Center)
     }
   }
   ```
4. MyAbilityStage.ets：通过[onAcceptWant](../harmonyos-references/js-apis-app-ability-abilitystage.md)实现多实例管理，返回唯一标识用于复用或创建实例。

   ```ts
   import { AbilityStage, Want } from '@kit.AbilityKit';

   export default class MyAbilityStage extends AbilityStage {
     onAcceptWant(want: Want): string {
       if (want.abilityName === 'SplitDetailAbility' && want.parameters) {
         const params: Record = want.parameters;
         const detailKey: string = (params['detailKey'] as string) ?? '';
         if (detailKey !== '') {
           // 返回唯一标识，相同标识复用实例，否则创建新实例
           return `SplitDetail_${detailKey}`;
         }
       }
       return '';
     }
   }
   ```
5. module.json5：配置SplitDetailAbility的启动模式与窗口支持。

   ```json
   {
     "name": "SplitDetailAbility",
     "srcEntry": "./ets/splitdetailability/SplitDetailAbility.ets",
     "launchType": "multiton",
     "removeMissionAfterTerminate": true,
     "supportWindowMode": [
       "fullscreen",
       "split",
       "floating"
     ]
   }
   ```

**Q：如何确认当前打开的UIAbility的数量？**

**A：**可以在[UIAbility](../harmonyos-references/js-apis-app-ability-uiability.md#uiability)的生命周期中记录当前已打开的UIAbility数量，示例代码如下：

```ts
import { ConfigurationConstant, UIAbility } from '@kit.AbilityKit';
import { hilog } from '@kit.PerformanceAnalysisKit';
import { window } from '@kit.ArkUI';

const DOMAIN = 0x0000;
// 已打开的UIAbility数量
let uiAbilityNum = 0;

export default class WindowsNumAbility extends UIAbility {
  onCreate(): void {
    try {
      this.context.getApplicationContext().setColorMode(ConfigurationConstant.ColorMode.COLOR_MODE_NOT_SET);
    } catch (err) {
      hilog.error(DOMAIN, 'testTag', 'Failed to set colorMode. Cause: %{public}s', JSON.stringify(err));
    }
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onCreate');
  }

  onDestroy(): void {
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onDestroy');
    // 销毁一个UIAbility时，UIAbility数量减少1，并存入AppStorage
    uiAbilityNum -= 1;
    AppStorage.setOrCreate('uiAbilityNum', uiAbilityNum);
  }

  onWindowStageCreate(windowStage: window.WindowStage): void {
    // Main window is created, set main page for this ability
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onWindowStageCreate');
    // 每次完成WindowStage创建，UIAbility数量增加1，并存入AppStorage
    uiAbilityNum += 1;
    AppStorage.setOrCreate('uiAbilityNum', uiAbilityNum);

    // 第一个窗口加载Index页面，后续新创建的窗口加载NewIndex页面
    if (uiAbilityNum === 1) {
      windowStage.loadContent('pages/Index', (err) => {
        if (err.code) {
          hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
          return;
        }
        hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
      });
    } else {
      windowStage.loadContent('pages/NewIndex', (err) => {
        if (err.code) {
          hilog.error(DOMAIN, 'testTag', 'Failed to load the content. Cause: %{public}s', JSON.stringify(err));
          return;
        }
        hilog.info(DOMAIN, 'testTag', 'Succeeded in loading the content.');
      });
    }
  }

  onWindowStageDestroy(): void {
    // Main window is destroyed, release UI related resources
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onWindowStageDestroy');
  }

  onForeground(): void {
    // Ability has brought to foreground
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onForeground');
  }

  onBackground(): void {
    // Ability has back to background
    hilog.info(DOMAIN, 'testTag', '%{public}s', 'Ability onBackground');
  }
};
```

**Q：在PC设备上，多个UIAbility实例打开的窗口如何在多任务中独立展示？窗口间如何进行数据通信？**

**A：**在PC设备上，通过UIAbility多实例打开的窗口默认在多任务中独立展示，并自带最小化、最大化、关闭按钮。若多个UIAbility实例间需要进行数据通信，可通过以下方式实现：

* [IPC与RPC通信](../harmonyos-guides/ipc-rpc-development-guideline.md)：跨进程建立对象通信连接，通过Proxy接口与Stub进行通信。
* [动态订阅公共事件](../harmonyos-guides/common-event-subscription.md)：通过订阅和发布公共事件实现窗口间的消息传递。
* [AppStorageV2](../harmonyos-guides/arkts-new-appstoragev2.md)跨Ability数据共享：通过应用全局状态存储实现跨Ability的数据同步。
