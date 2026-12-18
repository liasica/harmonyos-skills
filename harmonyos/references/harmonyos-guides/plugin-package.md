---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/plugin-package
title: 开发与使用应用插件（PC/2in1）
breadcrumb: 指南 > 基础入门 > 开发基础知识 > 典型场景的开发指导 > 开发与使用应用插件（PC/2in1）
category: harmonyos-guides
scraped_at: 2026-12-19T07:26:56+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:f96bfe717fe53bbfbb8082f6970d4ac2900201ce8f70cfebf3e2cc320313a51a
---

插件包是基于[HSP](in-app-hsp.md)的共享包组件，用于扩展宿主应用（加载并运行插件的应用程序）的功能。插件通常由第三方开发者或宿主应用开发者创建，旨在为宿主应用提供额外的特性或服务，例如专业设计软件通过插件为不同行业提供定制能力。插件运行依赖系统能力，例如调用ArkTS接口、使用Ability组件等。若插件自身不依赖系统能力，则可沿用应用原有的插件打包方式，无需采用HSP形式。插件不能独立运行，必须依赖宿主应用提供的运行环境和功能支持。

## 需要权限

宿主应用使用插件需申请ohos.permission.kernel.SUPPORT\_LOCAL\_PLUGIN权限，具体申请方式请参考[声明权限](declare-permissions-in-acl.md)。

```json5
"requestPermissions": [
  {
    "name": "ohos.permission.kernel.SUPPORT_LOCAL_PLUGIN"
  }
]
```

## 开发应用插件

本章节介绍如何在DevEco Studio中完成应用插件包的工程配置、签名设置与编译打包，帮助开发者快速构建可被宿主应用集成的HSP插件包。

### 工程配置

1. 插件包本质上是动态共享包HSP，参考[创建HSP模块](ide-hsp.md#section79378499185)在工程中创建插件模块plugin。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/SBW5-ynZQQ-sLdPFDEuBTw/zh-cn_image_0000002838482867.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=349C55357BAA6DE0B2FAB3C655A87793FDCDA35458D4ECECF8C547F2B16D5DC5)
2. 在[app.json5](app-configuration-file.md)中配置bundleType字段为appPlugin，该字段表示当前包为应用的插件包，bundleName为插件的包名。

   ```json5
   {
     "app": {
       "bundleName": "com.example.plugin",
       "vendor": "example",
       "versionCode": 1000000,
       "versionName": "1.0.0",
       "buildVersion": "1",
       "icon": "$media:layered_image",
       "label": "$string:app_name",
       "bundleType": "appPlugin"
     }
   }
   ```
3. 选择DevEco Studio菜单栏中的File > Project Structure，在Signing Configs页面勾选Automatically generate signature。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/l-n55jhIS8yTMYNIUgKZ1g/zh-cn_image_0000002810362940.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=B21C8AC7CA481DBD949821FA53E880D02A218E686FD6F8AD0EE55C8D3F377C56)

### 编译打包

1. 选中工程目录中插件模块的文件目录，通过DevEco Studio菜单栏的Build > Make Module ${libraryName}进行编译构建。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/9csKS3xASe-GQwWyDoUjUQ/zh-cn_image_0000002838522839.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=4D2A5A34C54CEF20F0A9ADD3972B009567DA5106E217A89028041334C1815567)
2. 编译完成后，会在工程目录中生成对应的产物。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/vpZDmghyRhyFe1eWE99ZUA/zh-cn_image_0000002810522934.png?HW-CC-KV=V1&HW-CC-Date=20261218T232655Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF80CF214307DDCE3B77819F5A8F663DE4D2FF497A1986836F6E81A0DE3D38F5)

## 使用应用插件

本章节介绍宿主应用如何安装、更新和卸载应用插件，以及如何通过调用插件接口将插件能力集成到宿主应用中。

### 安装或更新插件

1. 将插件包HSP放在宿主应用可访问的目录下，例如/storage/Users/currentUser或者宿主应用自身的沙箱目录。
2. 在宿主应用的[module.json5](module-configuration-file.md)配置文件的requestPermissions字段中申请ohos.permission.kernel.SUPPORT\_LOCAL\_PLUGIN权限。
3. 参考以下示例代码，在宿主应用中调用[installLocalPlugin](../harmonyos-references/js-apis-pluginbundlemanager.md#pluginbundlemanagerinstalllocalplugin)接口安装插件。

   ```typescript
   import { pluginBundleManager } from '@kit.AbilityKit';
   import { BusinessError } from '@kit.BasicServicesKit';

   // ...
   let pluginPaths: string[] = ['/storage/Users/currentUser/plugin.hsp'];

   pluginBundleManager.installLocalPlugin(pluginPaths)
     .then(() => {
       console.info('installLocalPlugin success');
     }).catch((err: BusinessError) => {
     console.error(`installLocalPlugin errData is errCode:${err.code}  message:${err.message}`);
   });
   // ...
   ```

**说明** 

* 更新插件后，依赖宿主应用重新加载或重启宿主应用生效。
* 如果插件包HSP放置在/storage/Users/currentUser目录下，宿主应用还需要额外申请ohos.permission.READ\_WRITE\_USER\_FILE权限。

### 查询插件

在宿主应用中调用[getAllLocalPluginInfoForSelf](../harmonyos-references/js-apis-pluginbundlemanager.md#pluginbundlemanagergetalllocalplugininfoforself)接口查询插件的信息。

```typescript
import { pluginBundleManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ...
pluginBundleManager.getAllLocalPluginInfoForSelf().then((data): void => {
  console.info('getAllLocalPluginInfoForSelf plugin data is' + JSON.stringify(data));
}).catch((err: Error): void => {
  const businessErr = err as BusinessError;
  console.error(`getAllLocalPluginInfoForSelf errData is errCode:${businessErr.code}  message:${businessErr.message}`);
});
// ...
```

### 卸载插件

在宿主应用中调用[uninstallLocalPlugin](../harmonyos-references/js-apis-pluginbundlemanager.md#pluginbundlemanageruninstalllocalplugin)接口卸载插件。

```typescript
import { pluginBundleManager } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

// ...
let pluginBundleName: string = 'com.example.plugin';

pluginBundleManager.uninstallLocalPlugin(pluginBundleName)
  .then(() => {
    console.info('uninstallLocalPlugin success');
  }).catch((err: BusinessError) => {
  console.error(`uninstallLocalPlugin errData is errCode:${err.code}  message:${err.message}`);
});
// ...
```

## 调用插件能力

本章节介绍如何使用插件中提供的功能。应用可以通过import的方式引用插件。

```ts
import native from 'plugin';

export function nativeMulti(a: number, b: number): number {
  let result: number = native.multi(a, b);
  return result;
}
```

该场景下，开发者可以使用插件包的上下文获取插件资源。通过[createPluginModuleContext](../harmonyos-references/js-apis-app-ability-application.md#applicationcreatepluginmodulecontext19)接口创建context，然后从context中获取相关信息。

```ts
import { AbilityConstant, UIAbility, application, common, Want } from '@kit.AbilityKit';
import { BusinessError } from '@kit.BasicServicesKit';

export default class EntryAbility extends UIAbility {
  onCreate(want: Want, launchParam: AbilityConstant.LaunchParam): void {
    let moduleContext: common.Context;
    try {
      application.createPluginModuleContext(this.context, 'com.example.pluginBundleName', 'pluginModuleName')
        .then((data: common.Context) => {
          moduleContext = data;
          console.info('createPluginModuleContext success!');
        })
        .catch((error: BusinessError) => {
          let code: number = (error as BusinessError).code;
          let message: string = (error as BusinessError).message;
          console.error(`createPluginModuleContext failed, error.code: ${code}, error.message: ${message}`);
        });
    } catch (error) {
      let code: number = (error as BusinessError).code;
      let message: string = (error as BusinessError).message;
      console.error(`createPluginModuleContext failed, error.code: ${code}, error.message: ${message}`);
    }
  }
}
```
