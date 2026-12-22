---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-faq-0009
title: RCP下载传参与流式接收常见问题
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 常见问题 > RCP下载传参与流式接收常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:33+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a1fcac156800925d5fb39a386deb627a3861fb0809fe5390454ce92d0d9296df
---

**Q：在下载文件时使用HTTPS请求，需要通过请求体（Request Body）传递参数给服务端。服务端根据请求体参数鉴权通过后，将文件通过响应体返回给客户端。由于request.agent和rcp.DownloadToFile均不支持传请求体（Request Body），服务端鉴权不通过，无法完成下载；并且无HTTPS证书，需要跳过证书验证，如何通过RCP跳过HTTPS证书验证以及传递请求体实现文件下载？**

**A：**处理方式如下：

1. 通过RCP请求，跳过证书验证、传递请求体获取文件的数据。
2. 通过DocumentViewPicker将获取到的文件数据保存到本地。

示例代码如下：

```ts
import { rcp } from '@kit.RemoteCommunicationKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { picker } from '@kit.CoreFileKit';
import fs from '@ohos.file.fs';

@Entry
@Component
struct Index {
  downloadFile(fileName: string) {
    let url: string = 'xxxx://xxxxxxxx/xxxxxx';
    let headers: rcp.RequestHeaders = {
      'content-type': 'application/json',
      'xxxxxx': 'xxxxxx'
    };
    const postContent =
      `{'xxxxxx':'xxxxxx', 'xxxxxx':'xxxxxx', 'xxxxxx':'xxxxxx'}`;
    let req = new rcp.Request(url, 'POST', headers, postContent);
    req.configuration = {
      security: {
        remoteValidation: 'skip'
      }
    };

    const session = rcp.createSession();
    session.fetch(req).then(async (response) => {
      let reqBody = response.body;
      const documentSaveOptions = new picker.DocumentSaveOptions();
      documentSaveOptions.newFileNames = [fileName];
      let uris: Array<string> = [];
      const documentViewPicker = new picker.DocumentViewPicker();
      documentViewPicker.save(documentSaveOptions).then((documentSaveResult: Array<string>) => {
        if (documentSaveResult.length === 0) {
          console.error('未保存任何文件');
          return;
        }
        uris = documentSaveResult;
        let uri = uris[0];
        let file: fs.File = fs.openSync(uri, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE);
        try {
          if (!reqBody) {
            console.error('响应体为空');
            return;
          }
          fs.writeSync(file.fd, reqBody!);
          this.getUIContext().getPromptAction().showToast({message:`文件保存成功${file.path}}`});
        } finally {
          if (file) {
            fs.closeSync(file);
          }
        }

      }).catch((err: BusinessError) => {
        console.error(`Invoke documentViewPicker.save failed, code is ${err.code}, message is ${err.message}`);
      });
    }).catch((err: BusinessError) => {
      console.error(`err: err code is ${err.code}, err message is ${err.message}`);
    });
  }

  build() {
    Column() {
      Button('文件下载')
        .onClick(() => {
          this.downloadFile('测试文件.pdf');
        })
    }
    .height('100%')
    .width('100%')
  }
}
```

**Q：RCP怎么接收流式传输的数据，一直不断返回数据。**

**A：**处理方式如下：

* 使用官网[实现同步读写流](../harmonyos-guides/remote-communication-syncstreamreq.md)允许客户端与服务器之间以流的形式进行数据交互，而无需等待所有数据准备完毕，能显著提升用户体验。流式传输适用于大文件的上传下载、直播、实时数据更新等场景。
* 还可使用[session.fetch](../harmonyos-references/remote-communication-rcp.md#fetch)接口，在入参request对象的headers里面设置请求头内容，content字段里面设置请求体内容，流式响应在destination字段里设置为Stream对象即可进行处理。具体实现可参考[示例代码](https://gitee.com/harmonyos_samples/RcpFileTransfer/blob/master/entry/src/main/ets/service/FileRequest.ets)。
