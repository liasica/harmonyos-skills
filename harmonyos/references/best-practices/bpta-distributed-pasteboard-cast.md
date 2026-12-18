---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-distributed-pasteboard-cast
title: 跨设备剪贴板
breadcrumb: 最佳实践 > 技术创新 > 全场景 > 多端协同 > 跨设备剪贴板
category: best-practices
scraped_at: 2026-12-19T07:35:22+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:4825583a6bbf9a6c8efb1370127dd94130a32611d9f7323f711bf4c81ac26ef7
---

剪贴板分为本地剪贴板和跨设备剪贴板，本地剪贴板提供设备内的内容复制粘贴，跨设备剪贴板提供跨设备的内容复制粘贴。

当用户拥有多台设备时，可以通过跨设备剪贴板的功能，在A设备的应用上复制一段文本，粘贴到B设备的应用中，高效地完成多设备间的内容共享。

当开发者正在开发一款浏览器类应用，或是备忘录、笔记、邮件等富文本编辑类应用时，均可接入跨设备剪贴板，提升用户体验。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/71pK4K0CQcKJ_pwgz2r5ZA/zh-cn_image_0000002838707067.gif?HW-CC-KV=V1&HW-CC-Date=20261218T233521Z&HW-CC-Expire=31536000000&HW-CC-Sign=39BCD0695EE899093A17D8B2A1DA53EC2E66DDD75D1B63070C9F23293405CFE8)

## 运作机制

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/GCU9mefLSxqz93a5yAJj8g/zh-cn_image_0000002810427140.png?HW-CC-KV=V1&HW-CC-Date=20261218T233521Z&HW-CC-Expire=31536000000&HW-CC-Sign=EF91EE8AAE450C23CF0CBEAB784479F9BFA72874D818B79A9E1B8866C1105B5C)

1. 用户在设备A复制数据。
2. 系统剪贴板服务将处理相关数据，并完成数据同步。此过程开发者不感知。
3. 用户在设备B粘贴来自设备A的数据。

## 约束与限制

| 设备版本 | 使用限制 |
| --- | --- |
| HarmonyOS NEXT Developer Preview0及以上 | - 双端设备需要打开跨设备剪贴板开关。  - 双端设备需要登录同一华为账号。  - 双端设备需要打开Wi-Fi和蓝牙开关。  - 双端设备在过程中需解锁、亮屏。 |

## 接口说明

在开发具体功能前，请先查阅参考文档[@ohos.pasteboard (剪贴板)](../harmonyos-references/js-apis-pasteboard.md)

，获取详细的接口说明。

| 接口 | 说明 |
| --- | --- |
| getSystemPasteboard(): SystemPasteboard | 获取系统剪贴板对象。 |
| createData(mimeType: string, value: ValueType): PasteData | 构建一个自定义类型的剪贴板内容对象。 |
| setData(data: PasteData): Promise<void> | 将数据写入系统剪贴板，使用Promise异步回调。 |
| getData(callback: AsyncCallback<PasteData>): void | 读取系统剪贴板内容，使用callback异步回调。  应用使用自定义控件后台访问剪贴板需要申请ohos.permission.READ\_PASTEBOARD。 |
| getRecordCount(): number | 获取剪贴板内容中条目的个数。 |
| getPrimaryMimeType(): string | 获取剪贴板内容中首个条目的数据类型。 |
| getPrimaryText(): string | 获取首个条目的纯文本内容。 |

## 开发示例

**说明** 

跨设备复制的数据两分钟内有效。

* 设备A复制数据，写入到剪贴板服务。

  ```typescript
  let pasteData: pasteboard.PasteData = pasteboard.createData(pasteboard.MIMETYPE_TEXT_URI, 'PageABuilder');
  let systemPasteboard: pasteboard.SystemPasteboard = pasteboard.getSystemPasteboard();
  await systemPasteboard.setData(pasteData);
  ```
* 设备B粘贴数据，读取剪贴板内容。

  ```typescript
  PasteButton()
  // [StartExclude pasteboard_paste_1]
  // [StartExclude pasteboard_paste_2]
    .width(this.curBp === 'sm' ? CommonConstants.FULL_PERCENT : 448)
    .height($r('app.float.button_height'))
    // [EndExclude pasteboard_paste_1]
    // [EndExclude pasteboard_paste_2]
    .onClick(async (_event: ClickEvent, result: PasteButtonOnClickResult) => {
      if (result === PasteButtonOnClickResult.SUCCESS) {
        try {
          // [StartExclude pasteboard_paste_1]
          // [StartExclude pasteboard_paste_2]
          this.pasteController.setStyledString(new StyledString(''));
          // [EndExclude pasteboard_paste_1]
          // [EndExclude pasteboard_paste_2]
          let systemPasteBoard: pasteboard.SystemPasteboard = pasteboard.getSystemPasteboard();
          let gettedData = await systemPasteBoard.getData();
          // [StartExclude pasteboard_paste_1]
          if (gettedData.getRecordCount() <= 0) {
            return;
          }

          let isPastedSuccess: boolean = false;
          for (let i = 0; i < gettedData.getRecordCount(); i++) {
            let record = gettedData.getRecord(i);
            let targetTypes: string[] = [
              pasteboard.MIMETYPE_TEXT_HTML,
              pasteboard.MIMETYPE_TEXT_PLAIN,
              pasteboard.MIMETYPE_PIXELMAP
            ];
            let tmpTypes: string[] = record.getValidTypes(targetTypes);
            for (let j = 0; j < tmpTypes.length; j++) {
              switch (tmpTypes[j]) {
                case pasteboard.MIMETYPE_TEXT_HTML: {
                  let htmlRecord = await record.getData(pasteboard.MIMETYPE_TEXT_HTML);
                  htmlRecord = htmlRecord as string;
                  this.handlerPasteHtmlData(htmlRecord);
                  isPastedSuccess = true;
                  break;
                }
                case pasteboard.MIMETYPE_TEXT_PLAIN: {
                  let textRecord = await record.getData(pasteboard.MIMETYPE_TEXT_PLAIN);
                  textRecord = textRecord as string;
                  let styledString = new StyledString(textRecord);
                  this.pasteTextController.setStyledString(styledString);
                  isPastedSuccess = true;
                  break;
                }
                case pasteboard.MIMETYPE_PIXELMAP: {
                  let pixelMapRecord = await record.getData(pasteboard.MIMETYPE_PIXELMAP);
                  pixelMapRecord = pixelMapRecord as PixelMap;
                  this.pastePixelMapController.deleteSpans();
                  this.pastePixelMapController.addImageSpan(pixelMapRecord, {
                    imageStyle: {
                      size: ['57px', '57px']
                    }
                  });
                  isPastedSuccess = true;
                  break;
                }
                default:
                  break;
              }
            }
          }
          // [StartExclude pasteboard_paste_2]
          if (isPastedSuccess) {
            this.getUIContext().getPromptAction().showToast({
              message: $r('app.string.paste_complete'),
              offset: {
                dx: 0,
                dy: -140
              }
            });
          }
          // [EndExclude pasteboard_paste_1]
          // [EndExclude pasteboard_paste_2]
        } catch {
          (err: BusinessError) => {
            hilog.error(0x0000, '[PasteBoard]', `getData error.code: ${err.code}, message: ${err.message}`);
          }
        }
      }
    })
  ```
