---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/media-library-kit-faqs-0004
title: 图库媒体选择上传与访问常见问题
breadcrumb: FAQ > 应用框架开发 > 本地数据和文件 > 媒体文件管理（Media Library） > 常见问题 > 图库媒体选择上传与访问常见问题
category: harmonyos-faqs
scraped_at: 2026-12-03T00:09:00+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:4cace61e9d871e9f90a186fc40872213ed0c1deb1cc14fe8d16347c4a593341c
---

**Q：使用PhotoPicker拉起图库选择器，应该如何去除拍照选项只保留视频和图片的选择，如下图所示。**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/AJRrZZiJSRWcddoRLoKijw/zh-cn_image_0000002827237871.png?HW-CC-KV=V1&HW-CC-Date=20261202T160859Z&HW-CC-Expire=31536000000&HW-CC-Sign=58A87B124DE2937DF3F5DB3E79AA32DF9AB279C40B2DFC60692910EEDF28F659 "点击放大")

**A：**开发者可以通过以下步骤实现去除拍照选项的效果：

1. 使用[PhotoSelectOptions](../harmonyos-references/arkts-apis-photoaccesshelper-class.md#photoselectoptions)对象：在调用select方法时，使用PhotoSelectOptions对象来配置选择选项。该对象允许你指定媒体文件类型和其他相关参数。
2. 设置isPhotoTakingSupported参数：在PhotoSelectOptions对象中，设置isPhotoTakingSupported参数为false。当使用PhotoPicker时，拍照功能将不会被启用。
3. 调用select方法：使用配置好的PhotoSelectOptions对象调用select方法。该方法会拉起PhotoPicker界面，由于拍照功能被禁用，只能选择图片或视频，而无法进行拍照。

更多图库选项设置可参考[BaseSelectOptions](../harmonyos-references/arkts-apis-photoaccesshelper-class.md#baseselectoptions)。

**Q：如何从图库选择图片并上传到服务器？**

**A：**上传图片到服务器需要申请网络权限：ohos.permission.INTERNET。

从图库选择图片并上传到服务器，可参考以下示例代码。

```ts
import { request } from '@kit.BasicServicesKit';
import { fileIo } from '@kit.CoreFileKit';
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct Index {
  private openPhotoPicker() {
    // Obtain the application file path 
    let context = this.getUIContext().getHostContext() as common.UIAbilityContext;
    let cacheDir = context.cacheDir;
    let photoPicker = new photoAccessHelper.PhotoViewPicker();
    photoPicker.select({
      MIMEType: photoAccessHelper.PhotoViewMIMETypes.IMAGE_TYPE,
      maxSelectNumber: 1
    }, (_, result) => {
      if (result) {
        result.photoUris.forEach((uri) => {
          let file = fileIo.openSync(uri, fileIo.OpenMode.CREATE);
          // Copy the file to the cache directory
          fileIo.copyFileSync(file.fd, cacheDir + '/test.jpeg');
          this.uploadImage(['internal://cache/test.jpeg']);
        })
      }
    })
  }

  private uploadImage(paths: string[]) {
    let allFiles = Array<request.File>();
    let header = new Map<Object, string>();
    header.set('Content-Type', 'multipart/form-data');
    header.set('key2', 'value2');
    for (let i = 0; i < paths.length; i++) {
      allFiles[i] = {
        name: 'image' + i + '.jpeg',
        filename: 'image' + i + '.jpeg',
        uri: paths[i],
        type: 'image'
      }
    }
    let data: Array<request.RequestData> = [{ name: 'name', value: 'value' }];
    let uploadConfig: request.UploadConfig = {
      url: 'http://XXX&#34',
      header: header,
      method: 'POST',
      files: allFiles,
      data: data
    }
    try {
      request.uploadFile(this.getUIContext().getHostContext(), uploadConfig, (error, uploadTask) => {
        if (uploadTask) {
          uploadTask.on('progress', (uploadSize: number, totalSize: number) => {
            console.info('progress,uploadedSize:' + uploadSize + ',totalSize:' + totalSize);
          })
        } else {
          console.info('upload failure:' + error);
        }
      })
    } catch (error) {
      console.info('upload failure:' + error);
    }
  }

  build() {
    Column() {
      Button('选择图片上传')
        .width('100%')
        .onClick(() => {
          this.openPhotoPicker();
        })
    }
    .width('100%')
    .height('100%')
    .padding(16)
    .justifyContent(FlexAlign.End)
  }
}
```

**Q：PhotoViewPicker是否支持对照片按修改时间升序排序？**

**A：**当前[PhotoViewPicker](../harmonyos-references/arkts-apis-photoaccesshelper-photoviewpicker.md)不支持设置照片排序方式。

**Q：PhotoViewPicker是否允许选择GIF图片？**

**A：**默认情况下PhotoViewPicker允许选择GIF图片。如需只显示GIF图片，可通过[BaseSelectOptions](../harmonyos-references/arkts-apis-photoaccesshelper-class.md#baseselectoptions)的mimeTypeFilter属性（API 19+）配置文件类型过滤，将其内部字段mimeTypeArray设置为['image/gif']即可。配置mimeTypeFilter后，MIMEType参数将自动失效。

**Q：PhotoViewPicker是否支持显示已选择图片的序号？**

**A：**可以通过[PhotoSelectOptions](../harmonyos-references/arkts-apis-photoaccesshelper-class.md#photoselectoptions)的isSelectionNumberVisible属性来设置是否显示选择序号。

**Q：PhotoViewPicker是否支持按视频时长筛选？**

**A：**可以通过[VideoDurationFilter](../harmonyos-references/arkts-apis-photoaccesshelper-class.md#videodurationfilter19)（API 19+，配置在videoDurationFilter属性）来配置视频时长的过滤条件。该过滤器包含filterOperator（FilterOperator枚举）、videoDuration（毫秒）和extraVideoDuration（仅BETWEEN时作为上限，默认-1）三个参数，通过filterOperator指定筛选方式。

**Q：PhotoViewPicker是否支持设置拍摄视频的最大时长？**

**A：**当前PhotoViewPicker不支持设置拍摄视频时长。可通过以下替代方案实现：

1. 使用[PhotoPickerComponent](../harmonyos-references/ohos-file-photopickercomponent.md)的onItemClicked方法自定义点击行为：当点击相机项时返回false，阻止默认拉起系统相机，转而由应用自行调用[CameraPicker](../harmonyos-guides/camera-picker.md)，并传入所需的videoDuration等参数，从而实现对录制时长的控制。
2. 先调用[CameraPicker](../harmonyos-guides/camera-picker.md)拍摄（可设置时长），再调用PhotoViewPicker选择已有图片或视频。
3. 先用PhotoViewPicker的拍摄入口拍摄，然后校验视频时长。

**Q：PhotoViewPicker是否支持设置自定义UI风格？**

**A：**系统图库选择器界面风格由系统统一管控，无自定义UI风格API。可通过以下替代方案实现：

使用[PhotoPickerComponent](../harmonyos-references/ohos-file-photopickercomponent.md)（组件化嵌入方式）自行搭建UI。

**Q：通过Media Library Kit的PhotoViewPicker实现选择系统相册图片，之前选择的图片没有默认选中。**

预期效果：选择图片->完成提交->下次进入标记选中状态（不完成提交下次进入不选中）。

实际效果：选择图片->完成提交->下次进入未标记选中状态。

**A：**PhotoViewPicker选择图片时不会对选择结果进行记录，建议可以自行保存每次选择的图片uri，再通过PhotoSelectOptions属性设置预选的图片数据。

1. 将每次选择的图片uri缓存到数组preSelected中。
2. 通过PhotoSelectOptions中preselectedUris属性，将缓存的uri设置为预选择的图片。

完整示例代码如下：

```ts
import { photoAccessHelper } from '@kit.MediaLibraryKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private preSelected: string[] = [];

  build() {
    Column() {
      Button('Select')
        .padding(10)
        .fontSize(40)
        .onClick(() => {
          let photoSelectOptions = new photoAccessHelper.PhotoSelectOptions();
          photoSelectOptions.maxSelectNumber = 9;
          photoSelectOptions.preselectedUris = this.preSelected;
          photoSelectOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE;
          let photoViewPicker = new photoAccessHelper.PhotoViewPicker();
          photoViewPicker.select(photoSelectOptions)
            .then((photoSelectResult: photoAccessHelper.PhotoSelectResult) => {
              this.preSelected = photoSelectResult.photoUris;
            })
            .catch((err: BusinessError) => {
              console.error(`Invoke photoViewPicker.select failed, code is ${err.code}, message is ${err.message}`);
            });
        });
    }
    .width('100%')
    .height('100%')
    .justifyContent(FlexAlign.Center)
    .alignItems(HorizontalAlign.Center);
  }
}
```

如果preselectedUris中预选择的图片已被删除，select接口不会报异常，也不会影响未删除的图片被默认选中。

目前PhotoViewPicker不支持将预选择的图片集中显示在列表头部，如果上次选中的图片是分散的，再次进入默认选中的图片仍然是分散的。

**Q：开发者在开发过程中，需要访问公共目录中的图片或视频文件。通过PhotoPicker组件选择媒体文件时，如何实现在图片与视频混合展示场景下，根据用户的第一次选择的文件类型单独选择图片或视频。**

**A：**需要在展示所有相册文件（即MIMETYPE设置为IMAGE\_VIDEO\_TYPE）的场景下，根据用户首次选择的文件类型，实现图片与视频分开选择。在官网[示例](../harmonyos-references/ohos-file-photopickercomponent.md)的基础上，规定最大图片数量maxPhotoSelectNumber与最大视频数量maxVideoSelectNumber。

```ts
this.pickerOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE;
this.pickerOptions.maxVideoSelectNumber = 9;
this.pickerOptions.maxPhotoSelectNumber = 9;
this.pickerOptions.maxSelectNumber = 9;
```

当选择一张图片或视频时，通过在onItemClicked回调中，根据选择图片或者视频的[ItemInfo](../harmonyos-references/ohos-file-photopickercomponent.md#iteminfo).mimeType判断文件类型（如mimeType为"video/mp4"是视频文件、mimeType为"image/jpeg"或"image/png"时为图片文件，根据业务需求自行配置），并设置判断条件（如当已选择文件为视频文件时选择图片文件返回false）以实现图片视频的分开选择，示例代码如下。

```ts
private onItemClicked(itemInfo: ItemInfo, clickType: ClickType): boolean {
  if (!itemInfo) {
    return false;
  }
  let mimeType: string | undefined = itemInfo.mimeType;
  let type: ItemType | undefined = itemInfo.itemType;
  let uri: string | undefined = itemInfo.uri;
  if (type === ItemType.CAMERA) {
    // 点击相机item。
    return true; // 返回true则拉起系统相机，若应用需要自行处理则返回false。
  } else {
    if (clickType === ClickType.SELECTED) {
      if (uri) {
        if (this.videoMimeType.some(videoType => videoType === mimeType)) {
          if (this.selectedMimeType && this.imageMimeType.some(imageType => imageType === this.selectedMimeType)) {
            try {
              this.getUIContext().getPromptAction().showToast({ message: `只能选择图片` });
            } catch (error) {
              console.error(`failed to show toast: ${JSON.stringify(error)}`);
            }
            return false;
          } else {
            this.selectedUris.push(uri);
            this.selectedMimeType = mimeType;
            this.pickerOptions.preselectedUris = [...this.selectedUris];
            return true;
          }
        } else if (this.imageMimeType.some(imageType => imageType === mimeType)) {
          if (this.selectedMimeType && this.videoMimeType.some(videoType => videoType === this.selectedMimeType)) {
            try {
              this.getUIContext().getPromptAction().showToast({ message: `只能选择视频` });
            } catch (error) {
              console.error(`failed to show toast: ${JSON.stringify(error)}`);
            }
            return false;
          } else {
            this.selectedUris.push(uri);
            this.selectedMimeType = mimeType;
            this.pickerOptions.preselectedUris = [...this.selectedUris];
            return true;
          }
        } else {
          try {
            this.getUIContext().getPromptAction().showToast({ message: `未知的图片或视频类型` });
          } catch (error) {
            console.error(`failed to show toast: ${JSON.stringify(error)}`);
          }
          return false;
        }
      }
    } else {
      if (uri) {
        this.selectedUris = this.selectedUris.filter((item: string) => {
          return item != uri;
        });
        if (this.selectedUris.length <= 0) {
          this.selectedMimeType = undefined;
        }
        this.pickerOptions.preselectedUris = [...this.selectedUris];
      }
    }
    return true;
  }
}
```

若只需选择图片或视频，可以通过规定MIMETYPE展示需要的文件类型。

若需实现图片视频分开选择，可实现方式。同时用户可以根据自身业务场景需求实现诸如当已选择数组中包含图片和视频时，将其制作成动态视频等操作。

完整示例代码如下：

```ts
import {
  ClickType,
  ItemInfo,
  ItemType,
  PhotoPickerComponent,
  PickerController,
  PickerOptions,
} from '@ohos.file.PhotoPickerComponent';
import photoAccessHelper from '@ohos.file.photoAccessHelper';

@Entry
@Component
struct PickerDemo {
  @State pickerController: PickerController = new PickerController();
  pickerOptions: PickerOptions = new PickerOptions();
  selectedMimeType: string | undefined = undefined;
  selectedUris: Array<string> = new Array<string>();
  private videoMimeType: Array<string> = ['video/mp4']; // 视频类型的mimetype，根据需要设置
  private imageMimeType: Array<string> = ['image/jpeg', 'image/png']; // 图片类型的mimetype，根据需要设置

  aboutToAppear() {
    this.pickerOptions.MIMEType = photoAccessHelper.PhotoViewMIMETypes.IMAGE_VIDEO_TYPE;
    this.pickerOptions.maxVideoSelectNumber = 9;
    this.pickerOptions.maxPhotoSelectNumber = 9;
    this.pickerOptions.maxSelectNumber = 9;
  }

  private onItemClicked(itemInfo: ItemInfo, clickType: ClickType): boolean {
    if (!itemInfo) {
      return false;
    }
    let mimeType: string | undefined = itemInfo.mimeType;
    let type: ItemType | undefined = itemInfo.itemType;
    let uri: string | undefined = itemInfo.uri;
    if (type === ItemType.CAMERA) {
      // 点击相机item。
      return true; // 返回true则拉起系统相机，若应用需要自行处理则返回false。
    } else {
      if (clickType === ClickType.SELECTED) {
        if (uri) {
          if (this.videoMimeType.some(videoType => videoType === mimeType)) {
            if (this.selectedMimeType && this.imageMimeType.some(imageType => imageType === this.selectedMimeType)) {
              try {
                this.getUIContext().getPromptAction().showToast({ message: `只能选择图片` });
              } catch (error) {
                console.error(`failed to show toast: ${JSON.stringify(error)}`);
              }
              return false;
            } else {
              this.selectedUris.push(uri);
              this.selectedMimeType = mimeType;
              this.pickerOptions.preselectedUris = [...this.selectedUris];
              return true;
            }
          } else if (this.imageMimeType.some(imageType => imageType === mimeType)) {
            if (this.selectedMimeType && this.videoMimeType.some(videoType => videoType === this.selectedMimeType)) {
              try {
                this.getUIContext().getPromptAction().showToast({ message: `只能选择视频` });
              } catch (error) {
                console.error(`failed to show toast: ${JSON.stringify(error)}`);
              }
              return false;
            } else {
              this.selectedUris.push(uri);
              this.selectedMimeType = mimeType;
              this.pickerOptions.preselectedUris = [...this.selectedUris];
              return true;
            }
          } else {
            try {
              this.getUIContext().getPromptAction().showToast({ message: `未知的图片或视频类型` });
            } catch (error) {
              console.error(`failed to show toast: ${JSON.stringify(error)}`);
            }
            return false;
          }
        }
      } else {
        if (uri) {
          this.selectedUris = this.selectedUris.filter((item: string) => {
            return item != uri;
          });
          if (this.selectedUris.length <= 0) {
            this.selectedMimeType = undefined;
          }
          this.pickerOptions.preselectedUris = [...this.selectedUris];
        }
      }
      return true;
    }
  }

  build() {
    Flex({ direction: FlexDirection.Column, justifyContent: FlexAlign.Center, alignItems: ItemAlign.Center }) {
      Column() {
        PhotoPickerComponent({
          pickerOptions: this.pickerOptions,
          pickerController: this.pickerController,
          onItemClicked: (itemInfo: ItemInfo, clickType: ClickType): boolean => this.onItemClicked(itemInfo,
            clickType),
        })
          .width('100%')
          .height('100%');
      };
    };
  }
}
```

**Q：如何一次性获取全部图片与视频？**

**A：**设置[PickerOptions](../harmonyos-references/ohos-file-photopickercomponent.md#pickeroptions).MIMEType属性值为IMAGE\_VIDEO\_TYPE。

**Q：[PhotoPickerComponent](../harmonyos-references/ohos-file-photopickercomponent.md#photopickercomponent)组件是否支持全选中所有图片和视频，而不是手动选中？**

**A：**PhotoPickerComponent组件当前不支持全选，另外[PickerOptions](../harmonyos-references/ohos-file-photopickercomponent.md#pickeroptions)规定maxPhotoSelectNumber和maxVideoSelectNumber的最大值和默认值为500。
