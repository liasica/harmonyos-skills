---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/media-library-kit-troubleshooting-0001
title: 保存视频失败
breadcrumb: FAQ > 应用框架开发 > 本地数据和文件 > 媒体文件管理（Media Library） > 故障排查 > 保存视频失败
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:22+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e0fa8da03900fc5713b68ff0c999bedf33ae3fa5bcccf966bf5874b55a2a6d32
---

## 问题现象

在应用内保存视频，保存过程中提示保存失败且图库里没有刚才拍摄的视频。

## 定位过程

1. 在日志中查找错误码“13900002”，匹配到相关错误信息：

   ```txt
   path (/xxx/xxx.mp4) to realpath error: No such file or directory
   Common:{ThrowError:72} {ParseFileUri:<private>} ThrowError errCode:13900002 errMsg:no such file
   ```

   可以确认错误原因为“/xxx/xxx.mp4”这个文件不存在。
2. 查看保存视频相关代码，应用在保存视频前调用了fs.accessSync()方法校验临时视频文件是否存在。但是无论校验结果如何，应用都会调用photoAccessHelper.MediaAssetChangeRequest.createVideoAssetRequest()方法保存视频。

   例如：

   ```ts
   // 虽然判断了视频文件是否存在，但是没有对不存在的情况做任何处理
   const isExist = fs.accessSync(this.videoPath);
   const phAccessHelper = photoAccessHelper.getPhotoAccessHelper(this.context);
   // 当视频文件不存在时，执行此处代码就会报错：“No such file or directory”
   const assetChangeRequest = photoAccessHelper.MediaAssetChangeRequest.createVideoAssetRequest(this.context, this.videoPath);
   await phAccessHelper.applyChanges(assetChangeRequest);
   ```

## 分析结论

1. 保存视频时路径不正确。
2. 视频路径不存在时没有相关异常处理逻辑。

## 修改建议

1. 排查视频文件路径的正确性，确保保存时传参的路径正确。
2. 当fs.accessSync()方法返回false（即文件不存在）时，应该执行对应的异常处理逻辑，而不是继续保存视频。参考代码：

   ```ts
   import fs from '@ohos.file.fs';
   import { PromptAction, UIContext } from '@kit.ArkUI';

   @Entry
   @Component
   struct VideoSavePage {
     private context: Context | undefined = this.getUIContext().getHostContext();
     private videoPath: string = `${this.context!.filesDir}/example.mp4`; // 存在的视频文件地址，示例地址，请根据实际情况传参
     private videoPathNotExist: string = `${this.context!.filesDir}/example1.mp4`; // 不存在的视频文件地址
     uiContext: UIContext = this.getUIContext();
     promptAction: PromptAction = this.uiContext.getPromptAction();

     async saveVideo(videoPath: string) {
       // 判断文件是否存在
       let isExist: boolean;
       try {
         isExist = fs.accessSync(videoPath); // 不存在会返回 false
       } catch (e) {
         isExist = false;
       }

       if (isExist) {
         this.promptAction.showToast({ message: '视频文件存在' });
       } else {
         this.promptAction.showToast({ message: '视频文件不存在' });
       }
     }

     build() {
       Column({ space: 40 }) {
         Button('检测视频地址1是否存在')
           .onClick(() => this.saveVideo(this.videoPath));
         Button('检测视频地址2是否存在')
           .onClick(() => this.saveVideo(this.videoPathNotExist));
       }
       .width('100%')
       .height('100%')
       .justifyContent(FlexAlign.Center);
     }
   }
   ```
