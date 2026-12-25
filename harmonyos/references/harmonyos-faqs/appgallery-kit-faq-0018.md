---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-faq-0018
title: 动态图标及名称配置切换常见问题
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 常见问题 > 动态图标及名称配置切换常见问题
category: harmonyos-faqs
scraped_at: 2026-12-25T08:08:14+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:eef340c42c04ef4a4a81d2868a6df77d540f8a9a106a5b3e71fba607c28f3795
---

**Q：动态图标切换调用selectDynamicIcon接口只能再次进入应用才能生效吗？**

**A：**通常情况下通过使用[selectDynamicIcon](../harmonyos-references/appgallery-appinfomanager.md#appinfomanagerselectdynamicicon)接口可以实现实时动态切换应用图标，而不需要重启应用。但如果应用包名中出现下划线，可能会造成切换图标无法即刻生效，该问题在5.0.0.135版本后已修复，升级最新版本可解决该问题。

**Q：用户切换为个性图标B后，卸载重新下载安装应用，是否会保留用户设置的图标B？**

**A：**不会，重新下载后会重新回到默认图标。

**Q：应用图标可以配置多少个图标，开发者需要配置更多的图标如何申请？**

**A：**默认可配置5个图标，最多可以配置10个，超出5个可以在HarmonyOS开发者中心的互动中心联系在线客服申请添加配额或发送邮件申请。

邮件发送地址与[开通图标管理服务](../harmonyos-guides/appgallery-appinfo-manage.md#申请开通服务)一致，邮件标题和内容需要参考如下模板稍作修改，注意区分：

邮件标题：HarmonyOS应用图标数量扩充申请-XXX应用。

邮件内容：

开发者账号ID：XXXXX；

应用名称：XXXXX；

应用ID：XXXXX；

应用包名：XXXXX；

应用状态：XXXXX；

申请说明：默认5个应用图标无法满足开发需求，申请扩充应用图标数量至X个。

**Q：如何实现动态修改应用图标，能否提供参考案例？**

**A：**可以参考[应用图标动态切换](../harmonyos-guides/appgallery-appinfo-use.md)。

**Q：希望应用的图标能够动态进行设置，而不需要重新上架应用，是否有方案？**

**A：**具体方案如下：

1. 开发前准备：

   使用图标管理服务之前，请先[申请开通服务](../harmonyos-guides/appgallery-appinfo-manage.md#申请开通服务)。
2. [通过HarmonyOS 开发者中心配置应用图标](../doccenter-capabilities/appgallery-appinfo-manage.md#通过harmonyos-开发者中心配置应用图标)：

   登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)，点击“APP与元服务”，在应用列表中选择已经开通图标管理服务的HarmonyOS应用，选择“分发 > 服务 > 图标管理”，进入图标管理页面，就可以管理HarmonyOS应用的个性化图标，包括[创建图标](../harmonyos-guides/appgallery-appinfo-manage.md#创建图标)、[编辑和更新图标](../harmonyos-guides/appgallery-appinfo-manage.md#编辑和更新图标)、[删除图标](../harmonyos-guides/appgallery-appinfo-manage.md#删除图标)。
3. [实现应用图标动态切换](../harmonyos-guides/appgallery-appinfo-use.md)：

   AppGallery Kit为使用动态图标的应用客户端提供[查询动态图标信息](../harmonyos-guides/appgallery-appinfo-use.md#查询动态图标信息-1)、[切换动态图标](../harmonyos-guides/appgallery-appinfo-use.md#切换动态图标-1)、[恢复默认图标](../harmonyos-guides/appgallery-appinfo-use.md#恢复默认图标-1)功能，具体可参考[开发步骤](../harmonyos-guides/appgallery-appinfo-use.md#开发步骤)。
4. 注意事项：
   * 请确保申请开通图标管理服务的应用处于正式上架状态，避免服务开通失败。只有正式发布的HarmonyOS应用支持管理个性化图标。
   * 新创建的图标，需要经过应用市场审核通过，才能在客户端使用。图标审核时间为1-3个工作日，审核状态和审核意见直接展示在图标信息查看页面，不会单独通知。
   * 草稿、审核不通过状态的图标支持编辑，审核中的图标不支持编辑，但是可以点击“撤销”按钮，将审核中的图标撤回草稿状态。审核通过的图标支持更新，但只支持变更图标名称和图标文件，图标ID和设备类型不支持变更，图标更新也需要审核通过才能生效。
   * 图标删除不需要审批，删除之后不可恢复，请谨慎操作。如果被删除的图标正在用户设备桌面上使用，图标删除后，桌面上的图标不会自动回退，需要客户端触发图标切换。
   * 从版本5.0.3(15)开始，支持实现应用图标动态切换。

5. 本地预置备用图标切换图标：

   若应用未上架应用市场，或需要支持用户在应用内自行切换图标，可在应用包体中预置备用图标，实现本地动态更换桌面图标。从API 26.0.0开始，应用可以配置多个备用图标，在应用运行时动态切换，具体可参考[配置备用图标](../doccenter-getting-started/layered-image.md#配置备用图标)。

   1. 准备备用图标资源，支持以下两种方式：
      * 方式一（分层图标JSON文件）：为每个备用图标创建分层图标JSON文件（与默认图标格式一致，包含background与foreground两层），放置于resources/base/media目录，例如layered\_image\_alt\_1.json：

        ```json
        {
          "layered-image": {
            "background": "$media:background1",
            "foreground": "$media:foreground1"
          }
        }
        ```
      * 方式二（直接引用一张图片）：将图片资源直接放入resources/base/media目录，无需创建JSON文件，备用图标可直接引用该图片资源。
   2. 在app.json5的app节点下新增[alternateIcons](../doccenter-getting-started/app-configuration-file.md#alternateicons标签)数组，每个元素包含两个必填属性：name（备用图标唯一标识）与icon（备用图标资源，上述两种方式均可），配置示例如下：

      ```json
      {
        "app": {
          "bundleName": "com.example.myapp",
          "vendor": "example",
          "versionCode": 1000000,
          "versionName": "1.0.0",
          "icon": "$media:layered_image",
          "label": "$string:app_name",
          "alternateIcons": [
            {
              "name": "com.example.myapp",
              "icon": "$media:layered_image"
            },
            {
              "name": "com.example.myapp1",
              "icon": "$media:layered_image_alt_1"
            },
            {
              "name": "com.example.myapp2",
              "icon": "$media:background"
            }
          ]
        }
      }
      ```
   3. 运行时调用[bundleManager.setAlternateIcon](../doccenter-references/api/js-apis-bundlemanager.md#bundlemanagersetalternateicon)接口切换图标，调用时传入的参数需与alternateIcons中某一项的name值一致，图标即切换为该项配置的备用图标：

      ```ts
      import { bundleManager } from '@kit.AbilityKit';
      import { BusinessError } from '@kit.BasicServicesKit';

      @Entry
      @Component
      struct Index {
        build() {
          Column() {
            Column() {
              Button('更换应用图标默认')
                .onClick(() => this.setAlternateIcon('com.example.myapp'))
            }
            Column() {
              Button('更换应用图标1')
                .onClick(() => this.setAlternateIcon('com.example.myapp1'))
            }
            Column() {
              Button('更换应用图标2')
                .onClick(() => this.setAlternateIcon('com.example.myapp2'))
            }
          }
          .width('100%').height('100%').justifyContent(FlexAlign.Center)
        }

        // 传入alternateIcons中配置的name值，切换为对应的备用图标
        setAlternateIcon(iconName: string): void {
          try {
            bundleManager.setAlternateIcon(iconName)
              .then(() => {
                console.info('Succeeded in setting alternate icon.');
              })
              .catch((err: BusinessError) => {
                console.error(`Failed. Code: ${err.code}, message: ${err.message}`);
              });
          } catch (err) {
            let e = err as BusinessError;
            console.error(`Failed. Code: ${e.code}, message: ${e.message}`);
          }
        }
      }
      ```

      使用该方式时需注意：

      * alternateIcons中每个备用图标的name必须唯一，setAlternateIcon以name作为匹配依据；将name配置为与bundleName相同的值即可表示默认图标。
      * alternateIcons中的icon字段既支持指向分层图标JSON文件（如$media:layered\_image\_alt\_1），也支持直接指向一张图片资源（如$media:background）。
      * 若使用分层图标，建议与默认图标保持相同的分层格式（background与foreground），保证桌面显示风格一致。
      * setAlternateIcon为异步接口，需通过then/catch分别处理切换成功与失败场景。

**Q：是否支持根据服务端返回的信息动态修改应用名称？**

**A：**目前应用名称不支持动态修改。应用图标支持通过图标管理服务实现动态切换，具体可参考【解决方案】章节。

**Q：in-house发布的应用是否支持动态图标管理功能？**

**A：**图标管理服务仅支持正式上架发布的HarmonyOS应用，不支持in-house发布的应用。

**Q：应用侧如何调用AppGallery Kit实现图标切换？**

**A：**应用侧可通过AppGallery Kit提供的API查询动态图标信息并触发切换。核心API包括queryIconInfo（查询动态图标信息）、switchIcon（切换动态图标）和restoreDefaultIcon（恢复默认图标）。调用时需确保应用已开通图标管理服务且图标已通过审核，否则切换不会生效。

**Q：多个应用需要开通图标管理服务，是否需要分别申请？**

**A：**图标管理服务按应用维度开通，每个应用（每个appId）需要单独向华为官方邮箱发送申请邮件。申请审核时间为1-3个工作日，审核结果会通过邮件或互动中心通知。

**Q：未上架应用市场的应用无法使用图标管理服务，是否有替代方案实现图标切换？**

**A：**可以在应用包体中预置备用图标，通过bundleManager.setAlternateIcon接口设置备用图标实现图标切换，具体实现步骤可参考【解决方案】章节。

**Q：通过alternateIcons标签和bundleManager.setAlternateIcon接口实现图标切换，是否兼容API 26以下版本？**

**A：**alternateIcons标签和bundleManager.setAlternateIcon接口的起始版本均为API 26，API 26以下不兼容，无法使用该标签和接口。API 26以下可通过申请HarmonyOS 开发者中心服务，在HarmonyOS 开发者中心管理平台配置实现图标动态切换，具体可参考【解决方案】章节。
