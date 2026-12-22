---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/connectivity-kit-troubleshooting-0005
title: socket.sppReadAsync循环读取异常
breadcrumb: FAQ > 系统开发 > 网络 > 短距通信（Connectivity） > 故障排查 > socket.sppReadAsync循环读取异常
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:38+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:6ed36e7fb42354c6ca45ca9290b9ddc0a8f7cf009f2a984f74e6c96d6f0d5f8e
---

## 问题现象

蓝牙spp连接成功后，调用socket.sppReadAsync，循环读取设备数据，只会成功读取一次，而后出现异常。问题代码如下：

```ts
import { socket } from '@kit.ConnectivityKit';
import { BusinessError } from '@kit.BasicServicesKit';
let clientNumber = -1; // 入参clientNumber由sppAccept或sppConnect接口获取。
let buffer = new ArrayBuffer(1024);
let data = new Uint8Array(buffer);
let flag = 1;
while (flag) {
  try {
    socket.sppReadAsync(clientNumber).then((outBuffer: ArrayBuffer) => {
      buffer = outBuffer;
      if (buffer != null) {
        console.info(`sppRead success, data = ${JSON.stringify(buffer)}`);
      } else {
        console.error('sppRead error, data is null');
      }
    });
  } catch (err) {
    flag = 0;
    console.error(`startSppRead errCode: ${(err as BusinessError).code}, errMessage: ${(err as BusinessError).message}`);
  }
}
```

## 定位过程

返回错误码401表示参数错误，删除while循环，就不会报错401，由此可得是多次调用导致的入参错误问题。socket.sppReadAsync是异步函数，在未等待执行结果后同时调用异步函数，并将同一个变量作为入参，导致数据资源存在竞争，导致入参异常。

## 分析结论

在执行异步函数时，应避免同时使用同一变量作为入参，否则可能存在资源访问异常情况，应该在异步函数执行完成后使用同一变量。

## 修改建议

socket.sppReadAsync该接口为异步接口，需要等异步回调结果返回后才能进行下一次调用。具体代码参考官方接口[socket.sppReadAsync](../harmonyos-references/js-apis-bluetooth-socket.md#socketsppreadasync18)示例代码。
