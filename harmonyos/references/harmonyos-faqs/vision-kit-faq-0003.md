---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/vision-kit-faq-0003
title: 视觉服务文档识别与表格提取常见问题
breadcrumb: FAQ > AI功能开发 > 机器学习 > 场景化视觉（Vision） > 常见问题 > 视觉服务文档识别与表格提取常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:26+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:c524ea2aa371fc1c26fceb27951c486f6df8af2f24759edffbafa316cdf3de5f
---

**Q：参考官方文档Vision Kit（场景化视觉服务）的[开发实例](../harmonyos-guides/vision-documentscanner.md#开发实例)，支持识别的文件类型配置了表格类型，生成的文件格式设置为JPEG格式，手机扫描表格后未生成EXCEL格式文档，如何解决？**

**A：**用手机对准表格扫描，预览界面左下角会出现“表格提取”按钮，需要点击“表格提取”按钮后才能进入表格提取页面，生成EXCEL格式文档。

若扫描表格后未出现“表格提取”按钮，可能存在以下原因：

supportType未配置表格类型。[DocumentScannerConfig](../harmonyos-references/vision-document-scanner.md#documentscannerconfig)的supportType默认值为[DocType.DOC]，仅包含文档类型，不包含表格类型。在此配置下扫描表格，控件只会走文档识别流程，不会出现“表格提取”按钮。根据使用场景选择配置方式：仅扫描表格生成Excel时，设置supportType为[DocType.SHEET]，识别时直接按表格处理，回调返回xlsx类型文件；同时扫描文档和表格时，设置supportType为[DocType.DOC, DocType.SHEET]，默认走文档识别流程，检测到表格时预览界面左下角弹出“表格提取”按钮，点击后进入表格提取页面生成Excel。

设备不支持表格提取。部分机型不支持表格提取功能，这是硬件能力差异。配置了DocType.SHEET但设备不支持时，该属性会回退为默认值。使用前须调用[isSheetDetectionSupported](../harmonyos-references/vision-document-scanner.md#issheetdetectionsupported)方法检测设备是否支持，示例代码如下：

```ts
import {
  DocType, DocumentScanner, DocumentScannerConfig, SaveOption,
  FilterId, ShootingMode, DocumentScannerController
} from '@kit.VisionKit';

@Entry
@Component
struct DocScanPage {
  private docScanConfig: DocumentScannerConfig = new DocumentScannerConfig();

  aboutToAppear() {
    let controller: DocumentScannerController = new DocumentScannerController();
    let isSheetSupported: boolean = controller.isSheetDetectionSupported();
    if (isSheetSupported) {
      this.docScanConfig.supportType = [DocType.DOC, DocType.SHEET];
    } else {
      this.docScanConfig.supportType = [DocType.DOC];
    }
    this.docScanConfig.isGallerySupported = true;
    this.docScanConfig.maxShotCount = 3;
    this.docScanConfig.defaultFilterId = FilterId.ORIGINAL;
    this.docScanConfig.defaultShootingMode = ShootingMode.MANUAL;
    this.docScanConfig.isShareable = true;
    this.docScanConfig.originalUris = [];
  }

  build() {
    Column() {
      DocumentScanner({
        scannerConfig: this.docScanConfig,
        onResult: (code: number, saveType: SaveOption, uris: string[]) => {
          if (code === 200) {
            console.info(`DocScan`, `saveType: ${saveType}, uris: ${uris}`);
          }
        }
      }).size({ width: '100%', height: '100%' })
    }
  }
}
```

若isSheetDetectionSupported()返回false，则当前设备不支持表格提取功能，无法强制开启。文档扫描仅支持手机和平板设备。

**Q：HarmonyOS应用中调用文档扫描控件[DocumentScanner](../harmonyos-references/vision-document-scanner.md#documentscanner)不能弹出按钮转换，将表格照片转换为EXCEL表格，如何解决？**

**A：**设置[DocumentScannerConfig](../harmonyos-references/vision-document-scanner.md#documentscannerconfig)的[DocType](../harmonyos-references/vision-document-scanner.md#doctype)属性仅为[DocType.SHEET]，然后识别时会作为表格去识别，回调返回的uri会是xlsx类型。设为[DocType.DOC,DocType.SHEET]，默认识别DOC，如果检测到有SHEET会在左下角显示表格提取，点击会跳转成表格提取预览流界面。

**Q：调用textRecognition.recognizeText进行文本识别，这个接口的服务配额是多少？**

**A：**配额是10000次/月。

**Q：如何检测设备是否支持表格提取功能？**

**A：**调用[DocumentScannerController](../harmonyos-references/vision-document-scanner.md#documentscannercontroller)的[isSheetDetectionSupported](../harmonyos-references/vision-document-scanner.md#issheetdetectionsupported)方法检测当前设备是否支持表格提取。若返回false，则当前设备不支持表格提取功能，无法生成Excel格式文档。文档扫描控件仅支持手机和平板设备。
