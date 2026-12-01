---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/image-effect-guidelines
title: 使用ImageEffect编辑图片
breadcrumb: 指南 > 媒体 > Image Kit（图片处理服务） > 图片开发指导(C/C++) > 图片编辑和处理 > 使用ImageEffect编辑图片
category: harmonyos-guides
scraped_at: 2026-12-01T17:20:15+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:d1738dd8c88fef44650d52f76205b3070e05180cad7ed2aa5c28bab4d16f56cb
---

## 场景介绍

ImageEffect提供了一系列接口用于图像的编辑。开发者可以通过ImageEffect接口处理不同图像输入类型Pixelmap、NativeWindow、NativeBuffer或Uri，获得滤镜处理效果。

针对ImageEffect，常见的开发场景如下：

* 通过ImageEffect提供的Native API接口添加滤镜或滤镜链，设置输入图像，最终生效滤镜效果。
* 通过注册自定义滤镜，实现开发者的定制化滤镜效果。
* 通过EffectFilter提供的Native API接口快速实现单个滤镜的处理效果。

## 接口说明

详细的接口说明请参考[ImageEffect](../harmonyos-references/capi-imageeffect.md)。

## 开发步骤

**添加动态链接库**

CMakeLists.txt中添加以下lib。

```txt
target_link_libraries(entry PUBLIC
     libace_napi.z.so
     libpixelmap_ndk.z.so
     libimage_packer.so
     libimage_source.so
     libhilog_ndk.z.so
     libimage_effect.so
     libpixelmap.so
     libnative_window.so
     libnative_buffer.so
     ${EGL-lib}
     ${GLES-lib}
)
```

根据处理的图像类型添加对应动态链接库：Pixelmap(libpixelmap.so)、NativeWindow(libnative\_window.so)、NativeBuffer(libnative\_buffer.so)。纹理输入场景（Texture）还需要额外链接EGL与OpenGL ES动态库（EGL、GLESv3）。

**添加头文件**

```
#include <multimedia/image_effect/image_effect.h>
#include <multimedia/image_effect/image_effect_filter.h>
#include <multimedia/image_effect/image_effect_errors.h>
```

### 通过ImageEffect提供的接口生效图像效果

1. 创建ImageEffect实例。

   ```
   OH_ImageEffect *imageEffect = OH_ImageEffect_Create("imageEdit");
   ```
2. 添加EffectFilter滤镜。

   ```
   OH_EffectFilter *filter = OH_ImageEffect_AddFilter(imageEffect, filterName);
   CHECK_AND_RETURN_RET_LOG(filter != nullptr, filter, "OH_ImageEffect_AddFilter fail!");
   ```
3. 设置处理数据。

   **场景一：设置OH\_PixelmapNative输入类型。**

   OH\_PixelmapNative的具体使用方法请参考[Pixelmap开发指导](image-pixelmap-operation-native.md)。

   ```
   ImageEffect_ErrorCode errorCode = OH_ImageEffect_SetInputPixelmap(imageEffectPtr.get(), pixelmapNativePtr.get());
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetInputPixelMap fail! errorCode = %{public}d", errorCode);

   // 设置输出的Pixelmap（可选），不调用该接口时会在输入Pixelmap上直接生效滤镜效果。
   errorCode = OH_ImageEffect_SetOutputPixelmap(imageEffectPtr.get(), pixelmapNativePtr.get());
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetOutputPixelmap fail!");
   ```

   **场景二：设置OH\_NativeBuffer输入类型。**

   OH\_NativeBuffer的具体使用方法请参考[NativeBuffer开发指导](native-buffer-guidelines.md)。

   ```
   // 设置输入的NativeBuffer。
   ImageEffect_ErrorCode errorCode = OH_ImageEffect_SetInputNativeBuffer(imageEffect, inputNativeBuffer);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetInputNativeBuffer fail!");

   // 设置输出的NativeBuffer（可选），不调用该接口时会在输入NativeBuffer上直接生效滤镜效果。
   errorCode = OH_ImageEffect_SetOutputNativeBuffer(imageEffect, outputNativeBuffer);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetOutputNativeBuffer fail!");
   ```

   **场景三：设置URI输入类型。**

   ```
   // 设置输入的URI。
   ImageEffect_ErrorCode errorCode = OH_ImageEffect_SetInputUri(imageEffectPtr.get(), path.c_str());
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetInputPixelMap fail! errorCode = %{public}d", errorCode);

   // 设置输出的URI（可选），不调用该接口时会在输入URI上直接生效滤镜效果。
   errorCode = OH_ImageEffect_SetOutputUri(imageEffect, path.c_str());
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetOutputUri fail!");
   ```

   **场景四：设置纹理输入类型。**

   纹理输入场景是使用硬件GPU渲染的高性能场景，此场景下，应用需要提供合法的OpenGL上下文环境，并在正确的环境下，设置参数以及进行渲染操作。该场景还需要引入EGL、OpenGL ES以及色彩空间管理相关头文件，例如#include <EGL/egl.h>、#include <GLES3/gl3.h>、#include <native\_color\_space\_manager/native\_color\_space\_manager.h>。

   纹理输入类型从API版本20开始支持。应用需要自行创建输入、输出纹理（例如通过glGenTextures创建），并保证输入纹理与输出纹理不是同一块纹理。纹理输入场景下，滤镜直接处理GPU纹理，仅支持输入、输出均为纹理缓冲（EFFECT\_BUFFER\_TYPE\_TEXTURE）的滤镜，例如Brightness、Contrast。Crop等需要PixelMap信息的滤镜以及以像素缓冲注册的自定义滤镜不适用于纹理输入，需要从滤镜链中排除。

   ```
   // 设置输入的纹理ID。
   errorCode = OH_ImageEffect_SetInputTextureId(imageEffect, inputTexture->GetName(), ColorSpaceName::SRGB);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetInputTextureId fail! errorCode = %{public}d", errorCode);

   // 设置输出的纹理ID，注意不能与输入是同一块纹理，否则可能产生渲染异常。
   errorCode = OH_ImageEffect_SetOutputTextureId(imageEffect, outputTexture->GetName());
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetOutputTextureId fail!");
   ```

   **场景五：设置OHNativeWindow输入类型。**

   以相机预览场景为例来说明OHNativeWindow输入场景。XComponent组件为相机预览流提供的SurfaceId，可在native c++层将SurfaceId转换成OHNativeWindow，下面提供一份代码示例。

   XComponent模块的具体使用方法请参考[XComponent组件参考](../harmonyos-references/ts-basic-components-xcomponent.md)。

   NativeWindow模块的具体使用方法请参考[OHNativeWindow](../harmonyos-references/capi-nativewindow.md)。

   Camera的具体使用方法请参考[Camera预览参考](native-camera-preview.md)。

   (1) 在xxx.ets中添加一个XComponent组件。

   ```ts
   XComponent({
     id: 'xcomponentId',
     type: XComponentType.SURFACE,
     controller: this.mXComponentController,
     libraryname: 'entry'
   })
     .onLoad(async () => {
       // 获取XComponent的SurfaceId。
       this.mSurfaceId = this.mXComponentController.getXComponentSurfaceId();
       // 调用native接口获取输入SurfaceId。
       this.mSurfaceId = imageEffect.getSurfaceId(this.mSurfaceId);
       // 调用相机接口启动预览，将获取到的输入SurfaceId传递给相机框架。
       this.startPreview(this.mSurfaceId);
     })
     .width('100%')
     .height('100%')
   ```

   (2) imageEffect.getSurfaceId的native c++层具体实现。

   ```
   // 根据SurfaceId创建NativeWindow，注意创建出来的NativeWindow在使用结束后需要主动调用OH_NativeWindow_DestroyNativeWindow进行释放。
   uint64_t outputSurfaceId;
   std::istrstream iss(surfaceId.c_str());
   iss >> outputSurfaceId;
   LOG_I("outputSurfaceId %{public}llu", outputSurfaceId);
   OHNativeWindow *outputNativeWindow = nullptr;
   int32_t res = OH_NativeWindow_CreateNativeWindowFromSurfaceId(outputSurfaceId, &outputNativeWindow);
   CHECK_AND_RETURN_RET_LOG(res == 0, result, "OH_NativeWindow_CreateNativeWindowFromSurfaceId fail!");

   OH_ImageEffect *imageEffect = OH_ImageEffect_Create("imageEdit");
   CHECK_AND_RETURN_RET_LOG(imageEffect != nullptr, result, "OH_ImageEffect_Create fail!");

   ImageEffect_Any runningType;
   runningType.dataType = ImageEffect_DataType::EFFECT_DATA_TYPE_INT32;
   runningType.dataValue.int32Value = 1;
   ImageEffect_ErrorCode errorCode = OH_ImageEffect_Configure(imageEffect, "runningType", &runningType);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_Configure fail!");

   // 设置输出显示的Surface。
   errorCode = OH_ImageEffect_SetOutputSurface(imageEffect, outputNativeWindow);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_SetOutputSurface fail!");

   // 获取输入的Surface。注意获取的inputNativeWindow在使用结束后需要主动调用OH_NativeWindow_DestroyNativeWindow进行释放。
   OHNativeWindow *inputNativeWindow = nullptr;
   errorCode = OH_ImageEffect_GetInputSurface(imageEffect, &inputNativeWindow);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_GetInputSurface fail!");

   ImageEdit::imageEffect_ = imageEffect;

   // 从获取到输入的NativeWindow中获取SurfaceId。
   uint64_t inputSurfaceId = 0;
   res = OH_NativeWindow_GetSurfaceId(inputNativeWindow, &inputSurfaceId);
   CHECK_AND_RETURN_RET_LOG(res == 0, result, "OH_NativeWindow_GetSurfaceId fail!");

   OH_NativeWindow_DestroyNativeWindow(outputNativeWindow);
   OH_NativeWindow_DestroyNativeWindow(inputNativeWindow);

   std::string inputSurfaceIdStr = std::to_string(inputSurfaceId);
   ```
4. 启动效果器。

   ```
   errorCode = OH_ImageEffect_Start(imageEffectPtr.get());
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_ImageEffect_Start fail! errorCode = %{public}d", errorCode);
   ```
5. 停止生效效果（可选，仅在输入Surface场景下才有效）。

   ```
   // 停止生效滤镜效果。
   ImageEffect_ErrorCode errorCode = OH_ImageEffect_Stop(imageEffect);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result, "OH_ImageEffect_Stop fail!");
   ```
6. 序列化效果器（可选）。

   ```
   // 序列化效果器（可选）。
   char *imageinfo = nullptr;
   errorCode = OH_ImageEffect_Save(imageEffect, &imageinfo);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result, "OH_ImageEffect_Save fail!");
   ```
7. 销毁效果器实例。

   ```
   ImageEffect_ErrorCode errorCode = OH_ImageEffect_Release(imageEffect);
   CHECK_AND_RETURN_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, "OH_ImageEffect_Release fail!");
   ```

### 自定义滤镜

以下步骤描述了如何实现并注册自定义滤镜接口：

1. 定义 ImageEffect\_FilterDelegate。

   ```
   // 图像信息结构体。
   struct EffectBufferInfo {
       void *addr = nullptr;
       int32_t width = 0;
       int32_t height = 0;
       int32_t rowSize = 0;
       ImageEffect_Format format = ImageEffect_Format::EFFECT_PIXEL_FORMAT_UNKNOWN;
   };
   ```

   ```
   // 自定义滤镜具体实现。
   delegateBrightness = {
       .setValue =
           [](OH_EffectFilter *filter, const char *key, const ImageEffect_Any *value) {
               // 参数校验，校验成功时返回true，否则返回false。
               if (value->dataValue.floatValue >= DATA_VALUE_MIN && value->dataValue.floatValue <= DATA_VALUE_MAX) {
                   return true;
               } else {
                   return false;
               }
           },
       .render = [](OH_EffectFilter *filter, OH_EffectBufferInfo *info,
                    OH_EffectFilterDelegate_PushData pushData) { return RenderBrightness(filter, info, pushData); },
       .save = SaveFilterBrightness,
       .restore = [](const char *info) -> OH_EffectFilter * {
           // 创建OH_EffectFilter实例，其中"CustomBrightness"为自定义滤镜的滤镜名。
           OH_EffectFilter *filter = OH_EffectFilter_Create("CustomBrightness");
           CHECK_AND_RETURN_RET_LOG(filter != nullptr, nullptr, "OH_EffectFilter_Create fail!");
           // 解析json字符串info获取key和value。
           std::map<std::string, std::string> parsedJson = Json::Parse(info);
           if (parsedJson.find("values") != parsedJson.end()) {
               std::string valuesStr = parsedJson["values"];
               std::map<std::string, std::string> valuesJson = Json::Parse(valuesStr);
               if (valuesJson.find("brightness") != valuesJson.end()) {
                   float brightness =
                       std::stof(valuesJson["brightness"].substr(1, valuesJson["brightness"].size() - 2));
                   ImageEffect_Any value;
                   value.dataType = ImageEffect_DataType::EFFECT_DATA_TYPE_FLOAT;
                   value.dataValue.floatValue = brightness;
                   // 设置滤镜参数，value为info中按json解析出来的参数。
                   LOG_E("brightness value: %{public}f ", value.dataValue.floatValue);
                   ImageEffect_ErrorCode errorCode = OH_EffectFilter_SetValue(filter, "brightness", &value);
                   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, nullptr,
                                            "OH_EffectFilter_SetValue fail!");
               }
           }
           return filter;
       }};
   ```

   其中Render接口的实现分两种场景。

   **场景一：自定义算法可以直接修改info中的像素数据（比如：亮度调节滤镜）。**

   ```
   bool RenderBrightness(OH_EffectFilter *filter, OH_EffectBufferInfo *info, OH_EffectFilterDelegate_PushData pushData)
   {
       // 获取图像信息具体参数。
       EffectBufferInfo inputBufferInfo;
       OH_EffectBufferInfo_GetAddr(info, &inputBufferInfo.addr);
       OH_EffectBufferInfo_GetWidth(info, &inputBufferInfo.width);
       OH_EffectBufferInfo_GetHeight(info, &inputBufferInfo.height);
       OH_EffectBufferInfo_GetRowSize(info, &inputBufferInfo.rowSize);
       OH_EffectBufferInfo_GetEffectFormat(info, &inputBufferInfo.format);

       // 调用自定义滤镜算法。
       ApplyCustomBrightnessAlgo(filter, inputBufferInfo);

       // 编辑完成后调用pushData直接传递原图。
       pushData(filter, info);
       return true;
   }
   ```

   **场景二：自定义算法不能直接修改info中的像素数据（比如：裁剪滤镜）。**

   ```
   bool RenderCrop(OH_EffectFilter *filter, OH_EffectBufferInfo *info, OH_EffectFilterDelegate_PushData pushData)
   {
       // 获取图像信息具体参数。
       EffectBufferInfo inputBufferInfo;
       OH_EffectBufferInfo_GetAddr(info, &inputBufferInfo.addr);
       OH_EffectBufferInfo_GetWidth(info, &inputBufferInfo.width);
       OH_EffectBufferInfo_GetHeight(info, &inputBufferInfo.height);
       OH_EffectBufferInfo_GetRowSize(info, &inputBufferInfo.rowSize);
       OH_EffectBufferInfo_GetEffectFormat(info, &inputBufferInfo.format);

       // 创建输出像素信息。
       EffectBufferInfo outputBufferInfo;

       // 调用自定义滤镜算法。
       ApplyCustomCropAlgo(filter, inputBufferInfo, outputBufferInfo);

       // 生成outputOhInfo。
       OH_EffectBufferInfo *outputOhInfo = OH_EffectBufferInfo_Create();
       OH_EffectBufferInfo_SetAddr(outputOhInfo, outputBufferInfo.addr);
       OH_EffectBufferInfo_SetWidth(outputOhInfo, outputBufferInfo.width);
       OH_EffectBufferInfo_SetHeight(outputOhInfo, outputBufferInfo.height);
       OH_EffectBufferInfo_SetRowSize(outputOhInfo, outputBufferInfo.rowSize);
       OH_EffectBufferInfo_SetEffectFormat(outputOhInfo, outputBufferInfo.format);

       // 编辑完成后调用pushData传递outputOhInfo。
       pushData(filter, outputOhInfo);

       // 释放资源。
       OH_EffectBufferInfo_Release(outputOhInfo);

       return true;
   }
   ```
2. 生成自定义滤镜信息。

   ```
   // 创建 OH_EffectFilterInfo 实例。
   OH_EffectFilterInfo *customFilterInfo = OH_EffectFilterInfo_Create();
   CHECK_AND_RETURN_RET_LOG(customFilterInfo != nullptr, result, "OH_EffectFilterInfo_Create fail!");
   // 设置自定义滤镜名。
   OH_EffectFilterInfo_SetFilterName(customFilterInfo, "CustomBrightness");
   // 设置自定义滤镜所支持的内存类型。
   ImageEffect_BufferType bufferTypeArray[] = {ImageEffect_BufferType::EFFECT_BUFFER_TYPE_PIXEL};
   OH_EffectFilterInfo_SetSupportedBufferTypes(customFilterInfo,
       sizeof(bufferTypeArray) / sizeof(ImageEffect_BufferType), bufferTypeArray);
   // 设置自定义滤镜所支持的像素格式。
   ImageEffect_Format formatArray[] = {ImageEffect_Format::EFFECT_PIXEL_FORMAT_RGBA8888};
   OH_EffectFilterInfo_SetSupportedFormats(customFilterInfo,
       sizeof(formatArray) / sizeof(ImageEffect_Format), formatArray);
   ```
3. 将 ImageEffect\_FilterDelegate 注册到效果器。

   ```
   ImageEffect_ErrorCode errorCode = OH_EffectFilter_Register(customFilterInfo, &delegateBrightness);
   CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                            "OH_EffectFilter_Register fail! errorCode = %{public}d", errorCode);
   ```

### EffectFilter快速实现单个滤镜的处理效果

1. 创建滤镜。

   ```
   // 创建滤镜。比如：创建对比度效果器。
   OH_EffectFilter *filter = OH_EffectFilter_Create(filterName);
   CHECK_AND_RETURN_LOG(filter != nullptr, "OH_EffectFilter_Create fail!");
   ```
2. 设置滤镜参数。

   ```
   // 设置滤镜参数，滤镜强度设置为传入参数。
   ImageEffect_Any value;
   value.dataType = ImageEffect_DataType::EFFECT_DATA_TYPE_FLOAT;
   value.dataValue.floatValue = static_cast<float>(filterValue);
   ImageEffect_ErrorCode errorCode = OH_EffectFilter_SetValue(filter, OH_EFFECT_FILTER_INTENSITY_KEY, &value);
   CHECK_AND_RETURN_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, "OH_EffectFilter_SetValue fail!");
   ```
3. 生效滤镜。

   ```
   // 生效滤镜效果。
   errorCode = OH_EffectFilter_Render(filter, inputPixelmap, outputPixelmap);
   CHECK_AND_RETURN_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, "OH_EffectFilter_Render fail!");
   ```
4. 销毁滤镜实例。

   ```
   // 销毁滤镜实例。
   errorCode = OH_EffectFilter_Release(filter);
   CHECK_AND_RETURN_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, "OH_EffectFilter_Release fail!");
   ```

### 查询能力

* 根据滤镜名查询滤镜信息。

  ```
  OH_EffectFilterInfo *filterInfo = OH_EffectFilterInfo_Create();
  // 示例代码：传入nullptr的format，获取OH_Formats的size。
  ImageEffect_ErrorCode errorCode = OH_EffectFilter_LookupFilterInfo(filterName.c_str(), filterInfo);
  CHECK_AND_RETURN_RET_LOG(errorCode == ImageEffect_ErrorCode::EFFECT_SUCCESS, result,
                           "OH_EffectFilter_LookupFilterInfo fail! errorCode = %{public}d", errorCode);

  char *name = nullptr;
  OH_EffectFilterInfo_GetFilterName(filterInfo, &name);

  uint32_t supportedBufferTypesCount = 0;
  ImageEffect_BufferType *bufferTypeArray = nullptr;
  OH_EffectFilterInfo_GetSupportedBufferTypes(filterInfo, &supportedBufferTypesCount, &bufferTypeArray);

  uint32_t supportedFormatsCount = 0;
  ImageEffect_Format *formatArray = nullptr;
  OH_EffectFilterInfo_GetSupportedFormats(filterInfo, &supportedFormatsCount, &formatArray);

  LOG_I("LookupFilterInfo: name=%{public}s, bufferTypesCount=%{public}d, formatsCount=%{public}d", name,
        supportedBufferTypesCount, supportedFormatsCount);

  std::string infoStr = CommonUtils::EffectInfoToString(filterInfo);
  LOG_I("LookupFilterInfo:%{public}s", infoStr.c_str());
  status = napi_create_string_utf8(env, infoStr.c_str(), strlen(infoStr.c_str()), &result);
  CHECK_AND_RETURN_RET_LOG(status == napi_ok, result, "napi_create_string_utf8 fail!");

  OH_EffectFilterInfo_Release(filterInfo);
  ```
* 根据条件查询满足条件的滤镜。

  ```
  ImageEffect_FilterNames *filterNames = OH_EffectFilter_LookupFilters(key);
  CHECK_AND_RETURN_RET_LOG(filterNames != nullptr, result, "OH_EffectFilter_LookupFilters fail!");

  std::string res = "size: " + std::to_string(filterNames->size) + std::string(", name: ");
  for (int i = 0; i < filterNames->size; i++) {
      res += filterNames->nameList[i];
      if (i < filterNames->size - 1) {
          res += " | ";
      }
  }
  status = napi_create_string_utf8(env, res.c_str(), res.size(), &result);
  // 释放FilterNames虚拟内存资源。
  OH_EffectFilter_ReleaseFilterNames();
  ```
