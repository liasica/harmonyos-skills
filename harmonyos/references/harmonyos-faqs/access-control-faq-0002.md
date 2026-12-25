---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/access-control-faq-0002
title: 应用权限申请授权与设置检查常见问题
breadcrumb: FAQ > 系统开发 > 安全 > 程序访问控制 > 常见问题 > 应用权限申请授权与设置检查常见问题
category: harmonyos-faqs
scraped_at: 2026-12-26T07:54:32+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:11881af24e5dd0bc5f2f8a10cf7328b134b4027603bdcb49d82b2952aa6bcb77
---

**Q：调用[requestPermissionsFromUser()](../harmonyos-references/js-apis-abilityaccessctrl.md#requestpermissionsfromuser9)接口申请相关权限，用户拒绝后，后续再调用requestPermissionsFromUser()接口不会弹出授权弹窗。当应用需要同时申请多个权限时，可以将多个权限放入一个数组一次性传入requestPermissionsFromUser()接口，返回结果中的authResults数组与传入的permissions数组按下标一一对应，通过authResults[i]即可判断permissions[i]的授权状态。应用在调用受权限保护的接口前，若未校验权限状态直接调用相关接口，可能导致应用异常。建议在页面加载时预检权限状态并提前降级UI，避免用户点击后才暴露权限缺失问题。**

**A**：为避免过度打扰用户，系统限制频繁弹出权限请求，如果调用requestPermissionsFromUser()接口被用户拒绝授权，将无法再次弹出窗口，此时可使用[requestPermissionOnSetting()](../harmonyos-references/js-apis-abilityaccessctrl.md#requestpermissiononsetting12)二次拉起权限弹窗，或者引导用户跳转到系统设置的权限页进行手动开启权限，具体操作如下：

当用户触发需要使用权限的场景时，首先使用checkAccessToken()判断当前是否已经授权，如果已经授权，则可以直接访问目标操作，否则需要向用户申请授权。调用requestPermissionsFromUser()方法可以向用户申请授权，支持一次性传入多个权限，通过authResults数组判断各权限的授权结果。若之前已经拒绝过该权限，可使用requestPermissionOnSetting()二次拉起权限弹窗，或者引导用户跳转到系统设置的权限页进行手动开启权限。完整的权限处理流程为：进页面先通过checkAccessToken()查权限状态，无权限时UI降级兜底，用户主动触发时再申请权限，永久拒绝时弹引导，引导中调用requestPermissionOnSetting()拉起设置页。每一步都有兜底处理，避免应用异常。

1. 权限检查：

   申请相关权限前应使用[checkAccessToken()](../harmonyos-references/js-apis-abilityaccessctrl.md#checkaccesstoken9)检查是否有该权限，若无权限则进行如下操作。

   使用requestPermissionsFromUser()接口请求相应的权限时，系统会拉起权限弹窗。示例代码如下：

   ```ts
   let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
           let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
           atManager.requestPermissionsFromUser(context, ['ohos.permission.APPROXIMATELY_LOCATION'], (err: BusinessError, data: PermissionRequestResult) => {
             if (err) {
               console.error(`requestPermissionsFromUser fail, code: ${err.code}, message: ${err.message}`);
             } else {
               console.info(`requestPermissionsFromUser success, result: ${data}`);
               console.info(`requestPermissionsFromUser data permissions: ${data.permissions}`);
               console.info(`requestPermissionsFromUser data authResults: ${data.authResults}`);
               console.info(`requestPermissionsFromUser data dialogShownResults: ${data.dialogShownResults}`);
             }
           });
   ```

   当需要同时申请多个权限时，可以将同一个业务场景需要的user\_grant权限放入一个Permissions[]数组中一次性传入requestPermissionsFromUser()接口，无需每个权限单独调用。返回结果中的authResults数组与传入的permissions数组按下标对应，authResults[i]即为permissions[i]的授权结果，等于[GrantStatus](../harmonyos-references/js-apis-abilityaccessctrl.md#grantstatus).PERMISSION\_GRANTED时表示该权限已授权。位置权限需要注意：精确定位通常需要和模糊定位一起申请，或者在已有模糊定位后再申请精确定位。

   建议在页面的aboutToAppear生命周期中调用checkAccessToken()预检权限状态，根据结果控制UI展示：有权限时展示完整功能，无权限时展示降级界面（如占位图加提示文字），避免用户点击后才触发权限申请导致应用异常。
2. 二次向用户申请授权：

   用户已经拒绝过该权限则不会再次弹出，需要引导用户开启权限有以下两种方案。

   * 调用requestPermissionOnSetting()二次拉起权限设置弹窗，示例代码如下：

     ```ts
     let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
             let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
             atManager.requestPermissionOnSetting(context, ['ohos.permission.APPROXIMATELY_LOCATION']).then((data: Array<abilityAccessCtrl.GrantStatus>) => {
               console.info(`requestPermissionOnSetting success, result: ${data}`);
             }).catch((err: BusinessError) => {
               console.error(`requestPermissionOnSetting fail, code: ${err.code}, message: ${err.message}`);
             });
     ```

     **说明** 

     应适度使用requestPermissionOnSetting()方法进行权限请求。
   * 可以引导用户点击跳转到对应应用的权限页面，让用户手动授权，示例代码如下：

     ```ts
     let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
             context?.startAbility({
               bundleName: 'com.huawei.hmos.settings',
               abilityName: 'com.huawei.hmos.settings.MainAbility',
               uri: 'systemui_notification_settings', // uri为空的时候，拉起设置主页面
               parameters: {
                 pushParams: {
                   bundleName: 'com.example.myapplication' // 传要跳转的对应应用的包名
                 }
               }
             });
     ```

     通过PermissionRequestResult中的dialogShownResults可以区分首次拒绝和永久拒绝（API 12+）。当authResults为-1时，dialogShownResults为true表示用户刚点击拒绝，为false表示之前已拒绝过不再弹窗，此时需要引导用户去设置页开启权限。

   完整示例代码如下：

   ```ts
   import { abilityAccessCtrl, Context, PermissionRequestResult, common } from '@kit.AbilityKit';
   import { BusinessError } from '@kit.BasicServicesKit';

   @Entry
   @ComponentV2
   struct GetPermission {
     build() {
       Column() {
         Button('权限检查').onClick(() => {
           let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
           let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
           atManager.requestPermissionsFromUser(context, ['ohos.permission.APPROXIMATELY_LOCATION'], (err: BusinessError, data: PermissionRequestResult) => {
             if (err) {
               console.error(`requestPermissionsFromUser fail, code: ${err.code}, message: ${err.message}`);
             } else {
               console.info(`requestPermissionsFromUser success, result: ${data}`);
               console.info(`requestPermissionsFromUser data permissions: ${data.permissions}`);
               console.info(`requestPermissionsFromUser data authResults: ${data.authResults}`);
               console.info(`requestPermissionsFromUser data dialogShownResults: ${data.dialogShownResults}`);
             }
           });
         });
         Button('二次拉起权限设置弹框').onClick(() => {
           let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
           let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
           atManager.requestPermissionOnSetting(context, ['ohos.permission.APPROXIMATELY_LOCATION']).then((data: Array<abilityAccessCtrl.GrantStatus>) => {
             console.info(`requestPermissionOnSetting success, result: ${data}`);
           }).catch((err: BusinessError) => {
             console.error(`requestPermissionOnSetting fail, code: ${err.code}, message: ${err.message}`);
           });
         });
         Button('引导用户手动开启权限').onClick(() => {
           let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
           context?.startAbility({
             bundleName: 'com.huawei.hmos.settings',
             abilityName: 'com.huawei.hmos.settings.MainAbility',
             uri: 'systemui_notification_settings', // uri为空的时候，拉起设置主页面
             parameters: {
               pushParams: {
                 bundleName: 'com.example.myapplication' // 传要跳转的对应应用的包名
               }
             }
           });
         });
       }
       .width('100%')
       .height('100%');
     }
   }
   ```

   以下示例展示了将权限预检、UI降级、永久拒绝引导组合使用的完整实现：

   ```ts
   import { abilityAccessCtrl, bundleManager, common, Permissions, PermissionRequestResult } from '@kit.AbilityKit';
   import { BusinessError } from '@kit.BasicServicesKit';

   @Entry
   @ComponentV2
   struct PermissionDemoPage {
     @Local hasPermission: boolean = false;
     @Local showGuideDialog: boolean = false;
     private permission: Permissions = 'ohos.permission.CAMERA';
     private atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();

     async aboutToAppear(): Promise<void> {
       this.hasPermission = await this.checkPermission(this.permission);
     }

     async checkPermission(permission: Permissions): Promise<boolean> {
       try {
         const bundleInfo: bundleManager.BundleInfo =
           await bundleManager.getBundleInfoForSelf(bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION);
         const tokenId: number = bundleInfo.appInfo.accessTokenId;
         const status: abilityAccessCtrl.GrantStatus =
           await this.atManager.checkAccessToken(tokenId, permission);
         return status === abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED;
       } catch (err) {
         return false;
       }
     }

     requestPermission(): void {
       const context: common.UIAbilityContext =
         this.getUIContext().getHostContext() as common.UIAbilityContext;
       this.atManager.requestPermissionsFromUser(context, [this.permission])
         .then(async (data: PermissionRequestResult) => {
           if (data.authResults[0] === 0) {
             this.hasPermission = true;
             return;
           }
           if (data.dialogShownResults && !data.dialogShownResults[0]) {
             this.showGuideDialog = true;
           }
         })
         .catch((err: BusinessError) => {
           console.error(`requestPermissionsFromUser failed: ${err.code}`);
         });
     }

     openPermissionSetting(): void {
       const context: common.UIAbilityContext =
         this.getUIContext().getHostContext() as common.UIAbilityContext;
       this.atManager.requestPermissionOnSetting(context, [this.permission])
         .then(async (result: Array<abilityAccessCtrl.GrantStatus>) => {
           if (result[0] === abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED) {
             this.hasPermission = true;
             this.showGuideDialog = false;
           }
         })
         .catch((err: BusinessError) => {
           console.error(`requestPermissionOnSetting failed: ${err.code}`);
         });
     }

     build() {
       Column() {
         if (this.hasPermission) {
           Text('相机功能区域').fontSize(20)
         } else {
           Column() {
             Text('需要相机权限才能使用此功能').fontSize(16).fontColor('#999')
             Button('申请权限').onClick(() => this.requestPermission())
           }
         }
       }
       .width('100%').height('100%').justifyContent(FlexAlign.Center)
       .bindContentCover(this.showGuideDialog, this.buildGuideCover(), {
         modalTransition: ModalTransition.NONE, backgroundColor: Color.Transparent
       })
     }

     @Builder
     buildGuideCover(): void {
       Column() {
         Column() {
           Text('相机权限已被拒绝')
           Text('请在设置中开启相机权限后使用')
           Row() {
             Button('取消').onClick(() => { this.showGuideDialog = false })
             Button('去设置').onClick(() => this.openPermissionSetting())
           }
         }
         .padding(24).borderRadius(16).backgroundColor(Color.White)
       }
       .width('100%').height('100%')
       .backgroundColor('rgba(0,0,0,0.4)')
       .justifyContent(FlexAlign.Center)
     }
   }
   ```

**Q：调用requestPermissionOnSetting()接口无法拉起系统二次授权弹窗，报错12100001。**

**A**：参考[错误码信息](../harmonyos-references/errorcode-access-token.md)，二次授权需要保证当次申请的所有权限在同一个[权限组](../harmonyos-guides/app-permission-group-list.md)中。

**Q：在首次申请用户授权弹窗弹出时不进行选择授权方式，直接返回上一级、返回应用后台或退出应用会有什么结果？**

**A**：首次申请用户授权弹窗弹出时不进行选择授权方式直接返回，会默认用户选择拒绝授权，在应用权限设置页面可以看到应用对应权限为关闭状态；再次调用申请用户授权接口dialogShownResults参数会返回false，表示非首次调用申请用户授权接口。

**Q：可以跳转应用总权限页，如何跳转到各自的权限详情页？**

**A**：目前不支持跳转到应用单个权限详情页。

**Q：申请用户权限没有弹出对应的提示框？**

**A**：参考权限[APP\_TRACKING\_CONSENT](../harmonyos-guides/permissions-for-all-user.md#ohospermissionapp_tracking_consent)，部分权限在申请时，有开关去控制是否弹窗向用户请求授权。开关关闭，当应用请求权限时，系统不会弹窗，默认授予应用权限。

**Q：abilityAccessCtrl.AtManager.on('selfPermissionStateChange')监听权限变化报错401。**

**A**：[abilityAccessCtrl.AtManager.on()](../harmonyos-references/js-apis-abilityaccessctrl.md#on18)接口为API18开始启用，需要检查SDK和系统版本是否在API18及以上。

**Q：申请ohos.permission.APP\_TRACKING\_CONSENT权限时，部分设备弹出授权弹窗，部分设备未弹出，哪种行为是正确的？**

**A**：两种行为都是正确的。是否弹窗向用户请求授权，取决于"要求应用请求关联"的开关状态。如果开关关闭，当应用请求权限时，系统不会弹窗，默认授予应用权限；如果开关开启，当应用请求权限时，系统将弹窗，需要用户确认才能授予应用权限。"要求应用请求关联"的开关状态可在"设置 > 隐私与安全 > 跨应用关联"页面中查看，详情参考[ohos.permission.APP\_TRACKING\_CONSENT](../harmonyos-guides/permissions-for-all-user.md#ohospermissionapp_tracking_consent)。

**Q：调用requestPermissionsFromUser()接口申请多个权限时，应该多次调用还是仅调用一次？如何判断每个权限的授权结果？**

**A**：可以一次调用，将同一个业务场景需要的user\_grant权限放入一个Permissions[]数组中传给requestPermissionsFromUser()接口，无需每个权限单独调用。返回结果中的authResults数组与传入的permissions数组按下标对应，authResults[i]即为permissions[i]的授权结果，等于GrantStatus.PERMISSION\_GRANTED时表示该权限已授权。位置权限需要注意：精确定位通常需要和模糊定位一起申请，或者在已有模糊定位后再申请精确定位。

**Q：uniapp开发的HarmonyOS应用，首次申请权限被拒绝后如何再次申请权限？**

**A**：通过UTSHarmony.requestSystemPermission()申请权限，在拒绝回调中判断doNotAskAgain为true时，调用atManager.requestPermissionOnSetting()拉起权限设置弹窗进行二次授权。示例代码如下：

```ts
export const requestPermission = async () => {
  const permissions: Permissions[] = ["ohos.permission.ACCESS_BLUETOOTH"];
  let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
  const context = UTSHarmony.getUIAbilityContext();
  // 首次授权弹窗
  UTSHarmony.requestSystemPermission(
    permissions,
    (allRight, grantedList) => {
      console.info(`allRight: ${allRight}, grantedList: ${grantedList}`);
    },
    async (doNotAskAgain: boolean, grantedList: Array<string>) => {
      console.info(`doNotAskAgain: ${doNotAskAgain}, grantedList: ${grantedList}`);
      if (doNotAskAgain) {
        // 如果拒绝了授权，拉起权限设置弹框
        const res = await atManager.requestPermissionOnSetting(context, permissions);
        console.info(`再次授权弹窗: ${res}`);
      }
    }
  );
};
```

**Q：如何检查当前应用程序是否已经被授予相关权限，例如：wifi权限、数据联网权限？**

**A**：以检查应用是否具备wifi权限、数据联网权限为例：

1. 申请ohos.permission.GET\_WIFI\_INFO、ohos.permission.INTERNET权限。
2. 通过调用checkAccessToken()方法来校验当前是否已经授权。

   参考代码如下：

   ```ts
   import { abilityAccessCtrl, bundleManager, Permissions } from '@kit.AbilityKit';
   import { BusinessError } from '@kit.BasicServicesKit';

   @Entry
   @Component
   struct demo {
     @State message: string = '点击权限检查';
     @State wifiStatus: boolean = false;
     @State internetStatus: boolean = false;

     build() {
       RelativeContainer() {
         Text(this.message)
           .id('权限检查')
           .fontSize($r('app.float.page_text_font_size'))
           .fontWeight(FontWeight.Bold)
           .alignRules({
             center: { anchor: '__container__', align: VerticalAlign.Center },
             middle: { anchor: '__container__', align: HorizontalAlign.Center }
           })
           .onClick(() => {
             this.checkPermissions();
             this.message = 'wifi权限' + this.wifiStatus + ",数据联网权限：" + this.internetStatus;
           })
       }
       .height('100%')
       .width('100%')
     }

     async checkPermissionGrant(permission: Permissions): Promise<abilityAccessCtrl.GrantStatus> {
       let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
       let grantStatus: abilityAccessCtrl.GrantStatus = abilityAccessCtrl.GrantStatus.PERMISSION_DENIED;
       // 获取应用程序的accessTokenID。
       let tokenId: number = 0;
       try {
         let bundleInfo: bundleManager.BundleInfo =
           await bundleManager.getBundleInfoForSelf(bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION); // 获取包含应用信息的 BundleInfo，比如应用名称、应用包名、应用组件
         let appInfo: bundleManager.ApplicationInfo = bundleInfo.appInfo;
         tokenId = appInfo.accessTokenId;  // 获取`tokenId` ，它是 HarmonyOS 中用于应用权限管理的一个关键标识符
       } catch (error) {
         const err: BusinessError = error as BusinessError;
         console.error(`Failed to get bundle info for self. Code is ${err.code}, message is ${err.message}`);
       }

       // 校验应用是否被授予权限。
       try {
         grantStatus = await atManager.checkAccessToken(tokenId, permission);  // `checkAccessToken` 是 `atManager` 对象上的一个方法，用于验证给定的令牌ID和权限是否有效。
       } catch (error) {
         const err: BusinessError = error as BusinessError;
         console.error(`Failed to check access token. Code is ${err.code}, message is ${err.message}`);
       }
       return grantStatus;
     }

     async checkPermissions(): Promise<void> {
       let grantStatus1: boolean = await this.checkPermissionGrant('ohos.permission.GET_WIFI_INFO') ===
       abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED;
       let grantStatus2: boolean = await this.checkPermissionGrant('ohos.permission.INTERNET') ===
       abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED;
       console.info("wifi权限：" + grantStatus1);
       console.info("数据联网权限：" + grantStatus2);
       this.wifiStatus = grantStatus1;
       this.internetStatus = grantStatus2;
       return;
     }
   }
   ```

若需查询应用是否允许使用蜂窝或Wi-Fi网络上网，可调用[policy.getNetAccessPolicy](../harmonyos-references/js-apis-net-policy.md#policygetnetaccesspolicy)接口查询自身应用的联网策略。

1. 申请ohos.permission.GET\_WIFI\_INFO、ohos.permission.INTERNET权限。
2. 通过调用checkAccessToken()方法来校验当前是否已经授权。

**Q：应用中使用了存储、相机、麦克风等权限，并做了跳转到系统设置-应用权限设置页的权限管理功能。但是有时候跳转到系统设置-应用权限设置页不存在上述权限，为什么？**

**A**：在API23之前，对于授权方式为用户授权的权限，系统设置-应用权限设置页不存在权限是因为应用的权限设置中只展示应用申请过的权限，该特性是系统规格，只有在调用requestPermissionsFromUser这个接口，并且用户选择是否授予权限之后，才会在应用详情页显示该权限开关。从API23开始，系统设置-应用权限设置页会展示所有权限。

**Q：此时如何引导用户修改权限？**

**A**：要在应用中的统一权限管理页引导用户管理权限，可以在进行跳转操作前，使用requestPermissionsFromUser申请该权限，此时有以下两种情况：

* 如果用户未申请过权限，会弹出权限申请提示框，用户可以选择允许或拒绝授权权限，关闭权限弹框。
* 如果用户已经申请过权限，可能接受或拒绝，不会弹出权限申请提示框，此时跳转到系统设置-应用权限设置页。

授权方式为用户授权的权限都需要[在配置文件中声明权限](../harmonyos-guides/declare-permissions.md#在配置文件中声明权限)。

参考以下代码：

在配置文件module.json5中声明ohos.permission.MICROPHONE权限后：

```ts
import { abilityAccessCtrl, common, PermissionRequestResult, Permissions, Want } from '@kit.AbilityKit';
import { bundleManager } from '@kit.AbilityKit';

@Entry
@Component
struct PermissionManager {
  PERMISSION_LIST: Permissions[] = ["ohos.permission.MICROPHONE"];

  requestPermission(permissionList: Array<Permissions>) {
    let atManager: abilityAccessCtrl.AtManager = abilityAccessCtrl.createAtManager();
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    atManager.requestPermissionsFromUser(context, permissionList).then((data: PermissionRequestResult) => {
      // dialogShowResults数组长度根据申请权限的数量判断，以下以单个权限申请为例
      if (data.dialogShownResults && data.dialogShownResults[0]) { // 用户首次申请，弹框
        let grantStatus: Array<number> = data.authResults;
        if (grantStatus[0] === 0) {
          // 用户授权，可以继续访问目标操作
        } else {
          // 用户拒绝授权，提示用户涉及该权限的功能无法继续使用
          return;
        }
      } else if (data.dialogShownResults && !data.dialogShownResults[0]) {
        // 非首次申请，跳转到系统设置页进行关闭或打开权限的操作
        bundleManager.getBundleInfoForSelf(bundleManager.BundleFlag.GET_BUNDLE_INFO_DEFAULT, (err, bundleInfo) => {
          if (err) {
            console.error(`Failed to getBundleInfoForSelf. Code: ${err.code}, message: ${err.message}`);
            return;
          }
          let want: Want = {
            bundleName: 'com.huawei.hmos.settings',
            abilityName: 'com.huawei.hmos.settings.MainAbility',
            uri: 'application_info_entry',
            // 传递你的应用的包名作为参数
            parameters: {
              pushParams: bundleInfo.name ?? ''
            }
          };
          context.startAbility(want)
            .then(() => {
              console.info('Success to startAbility');
            })
            .catch((err: BusinessError<Error>) => {
              console.error(`Failed to startAbility. Code: ${err.code}, message: ${err.message}`);
            });
        });
      }
    }).catch((err: BusinessError<Error>) => {
      console.error(`data: ${err}`);
    });
  }

  build() {
    Column() {
      Button('requestPermission')
        .onClick(() => {
          this.requestPermission(this.PERMISSION_LIST);
        })
    }
      .alignItems(HorizontalAlign.Center)
      .justifyContent(FlexAlign.Center)
      .width('100%')
      .height('100%')
  }
}
```

**Q：Stage模型下UIAbility在后台被回收重启后，如何保证用户已勾选的授权状态不丢失？**

**A**：需要区分系统权限的授权状态与应用内自定义勾选状态两种情况。

对于系统权限，授权状态由系统保存，应用重启后不会丢失，直接调用[checkAccessToken()](../harmonyos-references/js-apis-abilityaccessctrl.md#checkaccesstoken9)查询即可，无需自行保存。本地持久化一个granted=true不能替代实际授权状态；普通进程重启也不等于所有权限都被清空，一次性授权到期、用户撤销等情况需要重新查询。使用前的最小查询示例如下：

```ts
import { abilityAccessCtrl, bundleManager, Permissions } from '@kit.AbilityKit';

// 查询指定权限是否已授权
async function hasPermission(permission: Permissions): Promise<boolean> {
  const info = await bundleManager.getBundleInfoForSelf(
    bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_APPLICATION);
  const state = await abilityAccessCtrl.createAtManager()
    .checkAccessToken(info.appInfo.accessTokenId, permission);
  return state === abilityAccessCtrl.GrantStatus.PERMISSION_GRANTED;
}
```

进入功能后查询系统权限，已授权直接使用，未授权再按用户动作申请；本地只保存业务协议版本、引导完成状态等数据。若每次重启都弹框，先记录每次查询/申请的权限名和结果，排除权限名改变、重新安装以及重复调用申请入口的情况。

对于应用内自定义勾选状态，应用重启后数据会丢失，需通过持久化机制保证恢复，可选用以下两种方案：

* 方案一：通过[用户首选项](../harmonyos-guides/data-persistence-by-preferences.md)实现数据持久化。
* 方案二：通过[PersistentStorage](../harmonyos-guides/arkts-persiststorage.md)持久化存储UI状态。

推荐采用用户首选项（Preferences）作为主存储，配合[appRecovery](../harmonyos-references/js-apis-app-ability-apprecovery.md)实现后台自动保存：

1. 用户勾选授权时，通过Preferences的putSync()写入并调用flush()落盘，数据存储在应用沙箱内，进程被杀后磁盘文件仍然存在。
2. 应用重启后，在UIAbility的onWindowStageCreate（或页面aboutToAppear）中通过getSync()读取授权状态，恢复UI显示。
3. 可选增强：在AbilityStage中调用appRecovery.enableAppRecovery()配置SAVE\_WHEN\_BACKGROUND标志，应用切入后台时自动触发onSaveState()保存关键状态；重启后在onCreate()中判断launchParam.launchReason是否为AbilityConstant.LaunchReason.APP\_RECOVERY，若为恢复场景则从want.parameters读取保存的状态。
