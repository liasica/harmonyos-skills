---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-reasonable-audio-playback-use
title: 后台音频播放合理使用
breadcrumb: 最佳实践 > 功耗 > 应用功耗优化 > 后台任务低功耗 > 后台软件资源合理使用 > 后台音频播放合理使用
category: best-practices
scraped_at: 2026-12-29T10:56:56+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:a5f620558eff86312480fab6458e8623a36452047eada2361f6f7aaa5e3569ff
---

申请音频播放长时任务的应用退到后台后，禁止不写入数据或写入静音数据等恶意行为。

## 约束

系统检测到应用后台行为时，将挂起或清理应用。

## 示例

```typescript
import { fileIo } from '@kit.CoreFileKit';
// ...

const uiContext: UIContext | undefined = AppStorage.get('uiContext');
let context = uiContext!.getHostContext()!;

async function read() {
  const bufferSize: number = await audioRenderer.getBufferSize();
  let path = context.filesDir; // Path of the file

  const filePath = path + '/voice_call_data.wav'; // Prohibit the file from being played silently
  let file: fileIo.File = fileIo.openSync(filePath, fileIo.OpenMode.READ_ONLY); // Open the file
  let arrayBuffer = new ArrayBuffer(bufferSize);
  fileIo.read(file.fd, arrayBuffer).then((readSize: number) => { // Read the file content
    let buf = buffer.from(arrayBuffer, 0, readSize);
    console.info(`Succeeded in reading file data. The content of file: ${buf.toString()}`);
  }).catch((err: BusinessError) => {
    console.error(`Failed to read file data. Code: ${err.code}, message: ${err.message}`);
  }).finally(() => {
    fileIo.closeSync(file); // Close the file to avoid fd leak
  });
}
```

有关AudioRenderer开发相关接口的使用，详情可以参考[使用AudioRenderer开发音频播放功能(ArkTS)](../harmonyos-guides/using-audiorenderer-for-playback.md)。
