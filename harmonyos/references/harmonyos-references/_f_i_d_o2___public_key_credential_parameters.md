---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_parameters
title: FIDO2_PublicKeyCredentialParameters
breadcrumb: API参考 > 系统 > 安全 > Online Authentication Kit（在线认证服务） > C API > 结构体 > FIDO2_PublicKeyCredentialParameters
category: harmonyos-references
scraped_at: 2026-12-09T12:41:49+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:43b739c6c144d7c4a4900dd4b62fdb102cf784583b66040e84565929d8df2d5b
---

## 概述

PublicKey凭证参数。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2（通行密钥服务）](passkey.md)

**所在头文件：** [fido2\_api.h](onlineauthentication_capi_header_fido2.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| [FIDO2\_PublicKeyCredentialType](passkey.md#fido2_publickeycredentialtype-1) [type](_f_i_d_o2___public_key_credential_parameters.md#type) | PublicKey凭证类型。 |
| [FIDO2\_Algorithm](passkey.md#fido2_algorithm-1) [alg](_f_i_d_o2___public_key_credential_parameters.md#alg) | 凭证所使用的密码算法。 |

## 结构体成员变量说明

### alg

```cpp
FIDO2_Algorithm FIDO2_PublicKeyCredentialParameters::alg
```

**描述**

凭证所使用的密码算法。

### type

```cpp
FIDO2_PublicKeyCredentialType FIDO2_PublicKeyCredentialParameters::type
```

**描述**

PublicKey凭证类型。
