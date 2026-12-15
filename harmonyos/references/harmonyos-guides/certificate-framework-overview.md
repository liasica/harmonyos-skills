---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/certificate-framework-overview
title: 证书算法库框架概述
breadcrumb: 指南 > 系统 > 安全 > Device Certificate Kit（设备证书服务） > 证书算法库框架 > 证书算法库框架概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:23+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:dae8d12586e36c2c4f35d04003941b916a50515a2e758a8e7ead00a1daceca60
---

证书算法库框架是一个屏蔽了第三方算法库实现差异的证书算法框架，向应用提供证书、证书扩展域段、证书吊销列表的创建、解析及校验能力，此外还提供了证书链的校验能力。

开发者通过调用证书算法库框架接口，忽略底层不同三方算法库的差异，实现快速开发。

**说明** 

本框架具备处理已有证书及证书吊销列表数据后处理的能力，并不具备生成或签发证书及证书吊销列表的能力，签发证书及证书吊销列表的能力由证书颁发机构（CA）来完成，不由单个应用签发。

## 基本概念

证书算法库框架提供X.509证书的解析、序列化、X.509证书签名验签、X.509证书吊销列表、证书链校验器等相关的功能。

在开发具体的功能前，开发者需要先了解证书领域的一些基本概念。包括但不限于：

数字证书、数字证书标准X.509、证书链、TBS（To Be Signed，待签名部分：指X.509证书中被签名的数据结构，通常包含版本号、序列号、签名算法标识、颁发者、有效期、主体、主体公钥信息和扩展等字段）、CRL（Certificate Revocation List，证书吊销列表）。

## 证书规格

证书相关规格说明如下所示。

### 证书链校验不包含对时间有效性的校验

由于端侧系统时间不可信，证书链校验不包含对证书有效时间的校验。如果需要检查证书的时间有效性，可使用X.509证书的[checkValidityWithDate()](../harmonyos-references/js-apis-cert.md#checkvaliditywithdate)方法进行检查。

### 证书格式

目前仅支持DER与PEM格式的证书。

### X.509证书的基本结构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/erDO9bObSHyfNQ_pZCMXgQ/zh-cn_image_0000002805985744.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=B943742CE9014E72AAE89EC8D9784C84481EFA9B1D8B22385FF0DD2574EEB26F)

样例证书文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/-EgmKzlWTAmlRu9-MpR1FA/zh-cn_image_0000002834465427.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F70ADFDAFC695493784FEF16F6570AB38A2D08B90669D4383B1E89C0586D4C3)

### X.509证书吊销列表（CRL）基本结构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d6/v3/ixieU0-XQiepj9AlHDK2bg/zh-cn_image_0000002806145678.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=D6CE61BF4D5C896D741D3BC7998CE9B1B5D62E0300C2A38EB517707F884CDD02)

样例CRL文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/z8COh6fOQY-8MX84U3pkuA/zh-cn_image_0000002834385435.png?HW-CC-KV=V1&HW-CC-Date=20261215T145723Z&HW-CC-Expire=31536000000&HW-CC-Sign=D808B3B2CA9B42A42C995C06F3ED7C9C840B3A4901B23E90462C4C0A090703FC)

## 约束与限制

依赖加解密算法库框架的基础算法能力的部分，算法库框架不支持多线程并发操作，详情请参考[加解密算法框架](crypto-architecture-kit-intro.md#约束与限制)。

## 开发总览

证书算法库框架为开发者提供了以下相关功能的开发指导，请开发者参照开发。在开发前，请先查阅[证书规格](certificate-framework-overview.md#证书规格)。

* [证书对象的创建、解析和校验](create-parse-verify-cert-object.md)
* [证书扩展信息对象的创建、解析和校验](create-parse-verify-certextension-object.md)
* [证书吊销列表对象的创建、解析和校验](create-parse-verify-crl-object.md)
* [证书链校验器对象的创建和校验](create-verify-cerchainvalidator-object.md)
* [证书集合及证书吊销列表集合对象的创建和获取](create-get-cert-crl-object.md)
* [证书链对象的创建和校验](create-verify-certchain-object.md)
* [证书链校验时从PKCS #12文件构造TrustAnchor对象数组](create-trustanchor-from-p12.md)
* [使用系统预置CA证书校验证书链](verify-certchain-by-systemca.md)
* [证书CMS签名](create-cms-sign-object.md)
* [证书CMS封装](create-cms-enveloped-object.md)
* [证书CMS验签](create-cms-verify-object.md)
* [证书CMS解封装](create-cms-decapsulation-object.md)
* [证书PKCS #12的创建和解析](create-parse-pkcs12.md)
* [证书链在线校验证书吊销状态](create-verify-cerchainvalidator-revocation-object.md)
* [证书链校验时下载缺失的中间CA证书](allow-download-intermediate-cert.md)
* [构建并校验证书链](build-and-verify-cert-chain.md)

证书算法库框架主要提供了以下类，开发者可以查阅对应API参考，了解以下接口：

| 名称 | 类 | 功能 |
| --- | --- | --- |
| X.509证书 | [X509Cert](../harmonyos-references/js-apis-cert.md#x509cert) | 提供X.509证书的解析、序列化、X.509证书签名验证、证书相关的信息查询等功能。 |
| 证书扩展域段 | [CertExtension](../harmonyos-references/js-apis-cert.md#certextension10) | 提供X.509证书中扩展域段的获取，如是否CA，CRL分发点等字段。 |
| X.509证书吊销列表 | [X509CRL](../harmonyos-references/js-apis-cert.md#x509crl11) | 提供X.509证书吊销列表的解析、序列化、信息查询等功能。 |
| 证书链校验器 | [CertChainValidator](../harmonyos-references/js-apis-cert.md#certchainvalidator) | 提供证书链校验（不包括证书有效期的校验）、证书链算法名称查询的功能。 |
| 证书和证书吊销列表集合 | [CertCRLCollection](../harmonyos-references/js-apis-cert.md#certcrlcollection11) | 提供证书和证书吊销列表集合的查询功能。 |
| X.509证书链 | [X509CertChain](../harmonyos-references/js-apis-cert.md#x509certchain11) | 提供证书链校验、证书列表获取的功能。 |
