---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/create-trustanchor-from-p12
title: "证书链校验时从PKCS #12文件构造TrustAnchor对象数组"
breadcrumb: "指南 > 系统 > 安全 > Device Certificate Kit（设备证书服务） > 证书算法库框架 > 证书链校验时从PKCS #12文件构造TrustAnchor对象数组"
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:53+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:1ddab9c6531edf29f607dbcd416aeea5678f6f539718459a7a69efe53d223329
---

证书链校验时从PKCS #12文件构造TrustAnchor对象数组。

## 开发步骤

1. 导入[证书模块](../harmonyos-references/js-apis-cert.md)。
2. 基于现有的PKCS #12文件数据，调用[cert.createTrustAnchorsWithKeyStore()](../harmonyos-references/js-apis-cert.md#certcreatetrustanchorswithkeystore12)创建[X509TrustAnchor](../harmonyos-references/js-apis-cert.md#x509trustanchor11)数组对象，并返回结果。

```typescript
import { cert } from '@kit.DeviceCertificateKit';
import { BusinessError } from '@kit.BasicServicesKit';

async function test() {
  // ...
  try {
    let data = await cert.createTrustAnchorsWithKeyStore(p12Data, '123456');
    console.info('createTrustAnchorsWithKeyStore result: success, the num of result is :' + data.length);
  } catch (error) {
    let e: BusinessError = error as BusinessError;
    console.error(`createTrustAnchorsWithKeyStore failed, errCode: ${e.code}, message: ${e.message}`);
    // ...
  }
}
```
