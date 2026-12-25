---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-troubleshooting-0001
title: HTTP分片上传报错问题定位
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 故障排查 > HTTP分片上传报错问题定位
category: harmonyos-faqs
scraped_at: 2026-12-26T07:54:36+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:ced0ccd6594f33327d5d5de5d4940782e0cd269164f1599f2488181f6a4fd21e
---

## 问题现象

**场景一：**

通过http.MultiFormData[]上传失败，错误信息：

```json
{"timestamp":1747124996117,"status":400,"error":"Bad Request","exception":"org.springframework.web.multipart.support.MissingServletRequestPartException","message":"Required request part 'chunk' is not present","path":"/upload/clip"}
```

**场景二：**

使用http模块的multiFormDataList向HTTPS服务端提交带有图片的multipart/form-data请求（未手动设置header中的Content-Type）时，预期正常发出携带请求体的multipart/form-data请求，实际底层抓包显示Content-Type变为application/json; charset=utf-8，size\_upload为0（未上传任何数据），服务端收到空请求后返回500。

**场景三：**

使用http模块发起PUT请求上传文件时，不设置Content-Length服务端报缺少参数错误，手动在header中设置Content-Length后系统报异常。

**场景四：**

使用http模块的multiFormDataList发送multipart/form-data请求，multiFormDataList中同时传入文件和文本两个数据项（手动在header中设置了Content-Type: multipart/form-data）时，预期文本参数和文件参数都能正常请求到后端，实际文本参数没有正常请求到后端。

## 问题定位

**场景一：**

这是传参错误导致,错误示例如下:

```ts
uploadFile1(filePath: string) {
    let httpRequest = http.createHttp();
    let requestMultipart: http.MultiFormData[] = [];
    let formData: http.MultiFormData = {
      name: 'xxx.mp4',
      contentType: 'video/mp4',
      filePath: filePath,
      remoteFileName: 'xxx.mp4',
      data: {
        'vid': 'xxx',
        'fseq': 'xxx',
        'cmd5': 'xxx',
        'chunk': ''
      }
    };
    requestMultipart.push(formData);
    httpRequest.request(
      this.uploadUrl,
      {
        method: http.RequestMethod.POST,
        header: {
          'Content-Type': 'multipart/form-data',
          'APPID': 'xxx',
          'TOKEN': 'xxx',
          'VERSION': 'xxx',
        },
        multiFormDataList: requestMultipart,
      }, (err: BusinessError, data: http.HttpResponse) => {
      if (err) {
        console.error(`Failed to uploadFile. Code: ${err.code}, message: ${err.message}`);
        return;
      }
      console.info(`Succeeded to uploadFile:  ${data}`);
    });
  }
```

应把data数据放到requestMultipart中。

**场景二：**

底层抓包显示Content-Type为application/json且size\_upload为0，说明multiFormDataList整体未被底层网络栈采纳，请求回退到了http模块的默认行为。http模块请求头的Content-Type默认值为application/json（Content-Type默认行为可参考[Network Kit FAQ](faqs-network-kit.md)），只有底层netstack成功解析并组装每一个[MultiFormData](../harmonyos-references/js-apis-http.md#multiformdata11)项后，Content-Type才会被切换为multipart/form-data; boundary=...，同时构造出请求体。

当某个数据项不满足约束时，multipart组装会静默失败且不向应用层报错，请求按默认配置发出。MultiFormData的data字段运行时仅支持string、ArrayBuffer、Resource三种类型，若误将Uint8Array等对象直接当作ArrayBuffer传入，或ArrayBuffer的byteLength为0，均会导致组装静默失败。与历史成功场景（http发送纯文本）对比，本次请求的变化点不是HTTPS（HTTPS只影响传输层，不会改写Content-Type），而是新增的图片二进制数据项；据此判定，该数据项不满足约束，是导致multipart组装静默失败的问题数据项。

**场景三：**

设置PUT方法时，系统会根据extraData自动计算并设置Content-Length，此时若再手动在header中添加Content-Length，会导致重复设置引发异常，这是正常现象。若不设置Content-Length，服务端报缺少参数错误，且明确缺少的就是Content-Length，需优先检查extraData指定的ArrayBuffer是否有误，若ArrayBuffer无效导致最终未携带请求体，系统也就不会设置Content-Length。

**场景四：**

检查使用http模块的multiFormDataList发送multipart/form-data请求的代码，查看请求头设置，发现手动在header中设置了Content-Type: multipart/form-data，缺少boundary参数，导致后端无法根据boundary分隔符正确解析multipart请求体中的文本字段。

## 分析结论

**场景一：**

数据结构不对导致服务器无法捕获引起错误，修改传参可解决处理。

**场景二：**

multiFormDataList中某个数据项不满足约束（如data字段误将Uint8Array当作ArrayBuffer传入，或ArrayBuffer的byteLength为0），导致multipart组装静默失败且不向应用层报错，请求回退到http模块的默认行为，按默认配置发出Content-Type为application/json、无请求体（size\_upload为0）的请求。

**场景三：**

PUT请求的Content-Length由系统根据extraData数据长度自动计算设置，手动在header中设置Content-Length会与系统自动设置重复，引发异常；extraData指定的ArrayBuffer无效时请求体缺失，系统不会设置Content-Length，服务端因此报缺少参数错误。

**场景四：**

手动在header中设置了Content-Type: multipart/form-data（缺少boundary参数），导致后端无法根据boundary分隔符正确解析multipart请求体中的文本字段。

## 修改建议

**场景一：**

通过对象requestMultipart上传时需要把data数据拎出来单独push到requestMultipart对象里面才能收到，代码示例如下：

```ts
import { http } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct Index {
  private uploadUrl: string = 'http://127.0.0.1:9588/'; //替换为实际服务器URL。

  uploadFile(filePath: string) {
    let httpRequest = http.createHttp();
    let requestMultipart: http.MultiFormData[] = [];
    let formData: http.MultiFormData = {
      name: 'share.txt', //数据名称。
      contentType: 'text/plain', //数据类型，自API 11开始支持该属性。
      filePath: filePath, //替换为实际文件路径。
      remoteFileName: 'share.txt', //上传到服务器保存为文件的名称。
    };
    requestMultipart.push(formData);

    httpRequest.request(
      this.uploadUrl,
      {
        method: http.RequestMethod.POST,
        header: {
          'Content-Type': 'multipart/form-data',
        },
        multiFormDataList: requestMultipart,
      }, (err: BusinessError, data: http.HttpResponse) => {
      if (err) {
        console.error(`Failed to uploadFile. Code: ${err.code}, message: ${err.message}`);
        return;
      }
      console.info(`Succeeded to uploadFile:  ${data.result}`);
    });
  }

  build() {
    Column({ space: 10 }) {
      Button('MultiFormData分片上传').onClick(() => {
        let context = this.getUIContext()?.getHostContext();
        if (!context) {
          return;
        }
        let filePath = context.filesDir + '/' + 'share.txt'; //文件沙箱路径，使用时替换实际文件路径。
        this.uploadFile(filePath);
      });
    }
    .height('100%')
    .width('100%');
  }
}
```

**场景二：**

1. 校验二进制数据的类型与内容。发送前打印数据的byteLength，确认数据是真正的ArrayBuffer且长度大于0。若数据实际是Uint8Array（例如new Uint8Array(...)的返回值），需改传其buffer属性或直接构造ArrayBuffer。
2. 二分法定位问题数据项。先只保留文本字段发送一次，抓包应显示Content-Type为multipart/form-data; boundary=...，且size\_upload大于0；再加回图片项。若纯文本正常、加图片后回退为application/json，则确认该图片二进制项即为问题数据项。
3. 按MultiFormData字段约束修正multipart写法：method为POST；不设置header的Content-Type；二进制项remoteFileName必填；请求完成后调用destroy()释放连接。完整示例可参考[如何发送form-data数据](https://developer.huawei.com/consumer/cn/forum/topic/0203197008531277109)。
4. 真机对比验证。真机正常、仅模拟器异常时，升级DevEco Studio与模拟器镜像后复测。

**场景三：**

PUT请求不需要显式指定Content-Length，只要extraData指定了数据，系统会自动根据extraData数据长度配置Content-Length，不要手动在header中设置Content-Length。通过extraData传递完整请求体数据即可，代码示例如下：

```ts
import { http } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 使用标准PUT方法上传文件内容。
async function putUploadFile(url: string, fileContent: ArrayBuffer): Promise<void> {
  let httpRequest: http.HttpRequest = http.createHttp();
  try {
    let response: http.HttpResponse = await httpRequest.request(url, {
      method: http.RequestMethod.PUT, // 使用标准PUT方法。
      extraData: fileContent, // 请求体数据，系统自动计算Content-Length。
      header: {
        'Content-Type': 'application/octet-stream' // 设置内容类型，不要手动设置Content-Length。
      },
      expectDataType: http.HttpDataType.STRING
    });
    console.info(`响应码: ${response.responseCode}`);
    console.info(`响应结果: ${response.result}`);
  } catch (err) {
    let e = err as BusinessError;
    console.error(`请求失败，错误码: ${e.code}，错误信息: ${e.message}`);
  } finally {
    httpRequest.destroy();
  }
}
```

若服务端报缺少Content-Length，优先检查extraData指定的ArrayBuffer是否有效即可。

**场景四：**

使用http模块的multiFormDataList发送multipart/form-data请求时，不要手动在header中设置缺少boundary参数的Content-Type: multipart/form-data，应确保Content-Type为multipart/form-data; boundary=xxxxx格式（自动包含boundary参数），并确认请求体中--boundary的值与请求头中boundary=参数值一致，代码示例如下：

```ts
import { http } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

// 使用multiFormDataList同时上传文本字段和文件字段。
function uploadMultipartData(uploadUrl: string, textData: string, imageData: ArrayBuffer): void {
  let httpRequest = http.createHttp();
  let formDataList: Array<http.MultiFormData> = [
    { name: 'textField', contentType: 'text/plain', data: textData }, // 文本数据项。
    { name: 'multipartFile', contentType: 'image/jpeg', data: imageData, remoteFileName: 'test.png' } // 文件数据项，remoteFileName为上传到服务端保存的文件名。
  ];
  httpRequest.request(uploadUrl, {
    method: http.RequestMethod.POST,
    expectDataType: http.HttpDataType.STRING,
    header: {
      'Content-Type': 'multipart/form-data',
      'boundary': '--111111--' // 通过boundary参数确保Content-Type为multipart/form-data; boundary=xxxxx格式。
    },
    readTimeout: 100000,
    connectTimeout: 100000,
    multiFormDataList: formDataList
  }).then((data: http.HttpResponse) => {
    console.info(`Upload success: ${data.result}`);
    httpRequest.destroy();
  }).catch((err: BusinessError) => {
    console.error(`Upload error: ${err.code} ${err.message}`);
    httpRequest.destroy();
  });
}
```

## 背景知识

http模块请求头的Content-Type默认值为application/json。使用multiFormDataList提交multipart/form-data请求时，只有底层netstack成功解析并组装每一个MultiFormData项后，Content-Type才会被切换为multipart/form-data; boundary=...，同时构造出请求体；当某个数据项不满足约束时，multipart组装会静默失败且不向应用层报错，请求回退到http模块的默认行为，按默认配置发出。

[extraData](faqs-network-1.md)代表发送请求的额外数据：当http请求为POST、PUT方法时，此字段为http请求的content；当http请求为GET、OPTIONS、DELETE、TRACE、CONNECT方法时，此字段为http请求的参数补充，参数内容会拼接到URL中进行发送。
