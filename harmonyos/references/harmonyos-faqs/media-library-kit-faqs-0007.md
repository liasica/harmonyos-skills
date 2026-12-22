---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/media-library-kit-faqs-0007
title: 批量保存图片视频至相册权限弹窗常见问题
breadcrumb: FAQ > 应用框架开发 > 本地数据和文件 > 媒体文件管理（Media Library） > 常见问题 > 批量保存图片视频至相册权限弹窗常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:22+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e8794e089b81cef4303733d3ffdc122cdc5e0dba8118e08c74d1921ac8add23b
---

**Q：某些场景下因为客观因素无法使用安全控件，使用系统弹窗保存方案会频繁弹窗授权影响用户体验。需要一种在一次性授权后，一段时间内将多张图片保存至相册，无需每次弹窗确认的方案，实现短时间内的无感保存能力？**

**A：**申请SHORT\_TERM\_WRITE\_IMAGEVIDEO权限后，将图片保存至沙箱路径，使用createAssetWithShortTermPermission接口拉起保存确认弹框，在用户同意保存后返回已创建并授予保存权限的uri，将此uri保存至相册。

1. 申请SHORT\_TERM\_WRITE\_IMAGEVIDEO权限，并在module.json5配置文件的requestPermissions标签中配置相关权限，具体可参考[声明权限](../harmonyos-guides/declare-permissions.md#在配置文件中声明权限)。
2. 将图片资源保存至沙箱路径，代码示例如下：

   ```ts
   import { photoAccessHelper } from '@kit.MediaLibraryKit';
   import { fileIo, fileUri } from '@kit.CoreFileKit';
   import { common } from '@kit.AbilityKit';
   import { PromptAction } from '@kit.ArkUI';

   @Entry
   @Component
   struct Index {
     uiContext: UIContext = this.getUIContext();
     promptAction: PromptAction = this.uiContext.getPromptAction();

     // 将图片资源保存到沙箱路径，此处示例为保存本地资源
     getPath() {
       let contexts = this.getUIContext().getHostContext() as common.UIAbilityContext;
       // test.jpg仅供参考使用，实际场景请使用真实的rawfile文件名。
       let array = contexts.resourceManager.getRawFileContentSync('test.jpg');
       let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
       let filesDir = context.cacheDir;
       let filePath = filesDir + '/test.png';
       let file = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
       fileIo.writeSync(file.fd, array.buffer);
       fileIo.closeSync(file);
       return filePath;
     }

     async shortTermSaveImage(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {
       console.info('createAssetWithShortTermPermissionDemo.');
       let filePath = this.getPath();
       try {
         let photoCreationConfig: photoAccessHelper.PhotoCreationConfig = {
           fileNameExtension: 'jpg',
           photoType: photoAccessHelper.PhotoType.IMAGE,
           subtype: photoAccessHelper.PhotoSubtype.DEFAULT,
         };

         let resultUri: string = await phAccessHelper.createAssetWithShortTermPermission(photoCreationConfig);
         let resultFile: fileIo.File = fileIo.openSync(resultUri, fileIo.OpenMode.READ_WRITE);
         // 使用getUriFromPath方法把传入的路径path生成应用自己的uri
         let dirUri = fileUri.getUriFromPath(filePath);
         let srcFile: fileIo.File = fileIo.openSync(dirUri, fileIo.OpenMode.READ_ONLY);
         let bufSize: number = 2000000;
         let readSize: number = 0;
         let buf = new ArrayBuffer(bufSize);
         let readLen = fileIo.readSync(srcFile.fd, buf, {
           offset: readSize,
           length: bufSize
         });
         if (readLen > 0) {
           readSize += readLen;
           fileIo.writeSync(resultFile.fd, buf, { length: readLen });
         }
         fileIo.closeSync(srcFile);
         fileIo.closeSync(resultFile);
         this.promptAction.openToast({
           message: '已保存至相册',
           duration: 3000,
         });
       } catch (err) {
         console.error(`createAssetWithShortTermPermission failed, errCode is ${err.code} errMsg is ${err.message}`);
         this.promptAction.openToast({
           message: '保存失败',
           duration: 3000,
         });
       }
     }

     build() {
       Column({ space: 10 }) {
         // test.jpg仅供参考使用，开发者可替换为实际使用图片
         Image($rawfile('test.jpg')).width(150);
         Button('短时权限保存照片').onClick(() => {
           let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
           let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context);
           this.shortTermSaveImage(phAccessHelper);
         });

       }
       .height('100%')
       .width('100%');
     }
   }
   ```
3. 使用createAssetWithShortTermPermission接口提供给应用拉起保存确认弹框，在用户同意保存后返回已创建并授予保存权限的uri，并将此uri保存至相册，代码示例如下：

   ```ts
   async shortTermSaveImage(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {
       console.info('createAssetWithShortTermPermissionDemo.');
       let filePath = this.getPath();
       try {
         let photoCreationConfig: photoAccessHelper.PhotoCreationConfig = {
           fileNameExtension: 'jpg',
           photoType: photoAccessHelper.PhotoType.IMAGE,
           subtype: photoAccessHelper.PhotoSubtype.DEFAULT,
         };

         let resultUri: string = await phAccessHelper.createAssetWithShortTermPermission(photoCreationConfig);
         let resultFile: fileIo.File = fileIo.openSync(resultUri, fileIo.OpenMode.READ_WRITE);
         // 使用getUriFromPath方法把传入的路径path生成应用自己的uri
         let dirUri = fileUri.getUriFromPath(filePath);
         let srcFile: fileIo.File = fileIo.openSync(dirUri, fileIo.OpenMode.READ_ONLY);
         let bufSize: number = 2000000;
         let readSize: number = 0;
         let buf = new ArrayBuffer(bufSize);
         let readLen = fileIo.readSync(srcFile.fd, buf, {
           offset: readSize,
           length: bufSize
         });
         if (readLen > 0) {
           readSize += readLen;
           fileIo.writeSync(resultFile.fd, buf, { length: readLen });
         }
         fileIo.closeSync(srcFile);
         fileIo.closeSync(resultFile);
         this.promptAction.openToast({
           message: '已保存至相册',
           duration: 3000,
         });
       } catch (err) {
         console.error(`createAssetWithShortTermPermission failed, errCode is ${err.code} errMsg is ${err.message}`);
         this.promptAction.openToast({
           message: '保存失败',
           duration: 3000,
         });
       }
     }
   ```

完整示例代码如下：

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { fileIo, fileUri } from '@kit.CoreFileKit';
import { common } from '@kit.AbilityKit';
import { PromptAction } from '@kit.ArkUI';

@Entry
@Component
struct Index {
  uiContext: UIContext = this.getUIContext();
  promptAction: PromptAction = this.uiContext.getPromptAction();

  // 将图片资源保存到沙箱路径，此处示例为保存本地资源
  getPath() {
    let contexts = this.getUIContext().getHostContext() as common.UIAbilityContext;
    // test.jpg仅供参考使用，实际场景请使用真实的rawfile文件名。
    let array = contexts.resourceManager.getRawFileContentSync('test.jpg');
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    let filesDir = context.cacheDir;
    let filePath = filesDir + '/test.png';
    let file = fileIo.openSync(filePath, fileIo.OpenMode.READ_WRITE | fileIo.OpenMode.CREATE);
    fileIo.writeSync(file.fd, array.buffer);
    fileIo.closeSync(file);
    return filePath;
  }

  async shortTermSaveImage(phAccessHelper: photoAccessHelper.PhotoAccessHelper) {
    console.info('createAssetWithShortTermPermissionDemo.');
    let filePath = this.getPath();
    try {
      let photoCreationConfig: photoAccessHelper.PhotoCreationConfig = {
        fileNameExtension: 'jpg',
        photoType: photoAccessHelper.PhotoType.IMAGE,
        subtype: photoAccessHelper.PhotoSubtype.DEFAULT,
      };

      let resultUri: string = await phAccessHelper.createAssetWithShortTermPermission(photoCreationConfig);
      let resultFile: fileIo.File = fileIo.openSync(resultUri, fileIo.OpenMode.READ_WRITE);
      // 使用getUriFromPath方法把传入的路径path生成应用自己的uri
      let dirUri = fileUri.getUriFromPath(filePath);
      let srcFile: fileIo.File = fileIo.openSync(dirUri, fileIo.OpenMode.READ_ONLY);
      let bufSize: number = 2000000;
      let readSize: number = 0;
      let buf = new ArrayBuffer(bufSize);
      let readLen = fileIo.readSync(srcFile.fd, buf, {
        offset: readSize,
        length: bufSize
      });
      if (readLen > 0) {
        readSize += readLen;
        fileIo.writeSync(resultFile.fd, buf, { length: readLen });
      }
      fileIo.closeSync(srcFile);
      fileIo.closeSync(resultFile);
      this.promptAction.openToast({
        message: '已保存至相册',
        duration: 3000,
      });
    } catch (err) {
      console.error(`createAssetWithShortTermPermission failed, errCode is ${err.code} errMsg is ${err.message}`);
      this.promptAction.openToast({
        message: '保存失败',
        duration: 3000,
      });
    }
  }

  build() {
    Column({ space: 10 }) {
      // test.jpg仅供参考使用，开发者可替换为实际使用图片
      Image($rawfile('test.jpg')).width(150);
      Button('短时权限保存照片').onClick(() => {
        let context: Context = this.getUIContext().getHostContext() as common.UIAbilityContext;
        let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(context);
        this.shortTermSaveImage(phAccessHelper);
      });

    }
    .height('100%')
    .width('100%');
  }
}
```

**Q：应用需要一次保存多个图片视频，希望提前申请权限后实现无感保存，不弹窗。尝试通过requestPermissionsFromUser申请SHORT\_TERM\_WRITE\_IMAGEVIDEO权限不支持，使用WRITE\_IMAGEVIDEO权限调用showAssetsCreationDialog每存一张弹一次窗，安全控件SaveButton需要每次点击按钮不符合需求。**

**A：**使用WRITE\_IMAGEVIDEO权限实现提前授权后批量无感保存，完整流程如下：

1. 在module.json5配置文件中声明WRITE\_IMAGEVIDEO权限，具体可参考[声明权限](../harmonyos-guides/declare-permissions.md#在配置文件中声明权限)。
2. 到应用市场申请该受限权限的ACL授权，描述清楚批量保存图片视频的使用场景。
3. 拿到ACL后配置到签名证书的Profile中。
4. 调用[requestPermissionsFromUser](../harmonyos-references/js-apis-abilityaccessctrl.md#requestpermissionsfromuser9)弹一次系统权限窗进行预授权。
5. 授权后循环调用[createAsset](../harmonyos-references/arkts-apis-photoaccesshelper-photoaccesshelper.md#createasset)批量创建资源，全程无感保存，代码示例如下：

   ```ts
   import { abilityAccessCtrl, Permissions, common } from '@kit.AbilityKit';
   import { photoAccessHelper } from '@kit.MediaLibraryKit';
   import { fileIo as fs } from '@kit.CoreFileKit';

   // 提前申请WRITE_IMAGEVIDEO，弹一次系统权限窗
   async function requestWritePermission(): Promise<void> {
     let atManager = abilityAccessCtrl.createAtManager();
     let permissions: Permissions[] = ['ohos.permission.WRITE_IMAGEVIDEO'];
     await atManager.requestPermissionsFromUser(this.getUIContext().getHostContext() as common.UIAbilityContext, permissions);
   }

   // 授权后，循环createAsset批量无感保存
   async function saveBatch(srcFileUris: string[]): Promise<void> {
     let phAccessHelper = photoAccessHelper.getPhotoAccessHelper(this.getUIContext().getHostContext() as common.UIAbilityContext);
     for (let src of srcFileUris) {
       // 创建媒体资源返回目标uri，WRITE_IMAGEVIDEO授权下不弹窗
       let desUri = await phAccessHelper.createAsset(photoAccessHelper.PhotoType.IMAGE, 'jpg');
       // 把应用沙箱内容写入目标uri
       let srcFile = fs.openSync(src, fs.OpenMode.READ_ONLY);
       let desFile = fs.openSync(desUri, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
       fs.copyFileSync(srcFile.fd, desFile.fd);
       fs.closeSync(srcFile);
       fs.closeSync(desFile);
     }
   }
   ```

ACL未配齐时createAsset会报权限不足，API 14及以后返回错误码201，API 10到13返回错误码13900012。WRITE\_IMAGEVIDEO是受限权限，能否申请下来取决于应用市场审核，批量保存场景才建议使用，单张保存场景建议使用SaveButton或showAssetsCreationDialog。
