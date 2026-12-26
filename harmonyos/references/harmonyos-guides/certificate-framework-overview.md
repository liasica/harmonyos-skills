---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/certificate-framework-overview
title: 证书算法库框架概述
breadcrumb: 指南 > 系统 > 安全 > Device Certificate Kit（设备证书服务） > 证书算法库框架 > 证书算法库框架概述
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:08+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:16aec71f57bf17d6df470c078a9c5d5f5bf1edd1d81799754924061d7e67c345
---

证书算法库框架是一个屏蔽了第三方算法库实现差异的证书算法框架，向应用提供证书、证书扩展域段、证书吊销列表的创建、解析及校验能力，此外还提供了证书链的校验能力。

开发者通过调用证书算法库框架接口，忽略底层不同三方算法库的差异，实现快速开发。

**说明** 

本框架具备处理已有证书及证书吊销列表数据的能力，并不具备生成或签发证书及证书吊销列表的能力，签发证书及证书吊销列表的能力由证书颁发机构（CA）来完成，不由单个应用签发。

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/zUqwYqpyTk2H90T3jaCfyQ/zh-cn_image_0000002843778109.png?HW-CC-KV=V1&HW-CC-Date=20261226T232808Z&HW-CC-Expire=31536000000&HW-CC-Sign=911F1CE9F65ED1C0D832105A656C56CAE6F3419C9B242C67CE00D04AD9D8829B)

样例证书文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bc/v3/HOFsIED1TJib-8D4KrB4EA/zh-cn_image_0000002815738318.png?HW-CC-KV=V1&HW-CC-Date=20261226T232808Z&HW-CC-Expire=31536000000&HW-CC-Sign=21D0F0B009AA4EBBFD2F28D8581C0FEAAA090E9E7521CB7592D35374F536D417)

### X.509证书吊销列表（CRL）基本结构

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/Dxiv_4DaQh6TsDsQaO14fA/zh-cn_image_0000002815578348.png?HW-CC-KV=V1&HW-CC-Date=20261226T232808Z&HW-CC-Expire=31536000000&HW-CC-Sign=95B5D1C5F0724D364E9B3FB1003CF3151CAC9FB3AE567CAF8B3A6130C638350D)

样例CRL文件：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/FnjJwXp0QDCv6Nlyikw7Ew/zh-cn_image_0000002843858091.png?HW-CC-KV=V1&HW-CC-Date=20261226T232808Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A425EB8302698CA9870690604AB806E3CECFAC0462A328AD889F4D71C5A67E4)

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
