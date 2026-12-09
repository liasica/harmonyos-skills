---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___credential_creation_option_array
title: FIDO2_CredentialCreationOptionArray
breadcrumb: API参考 > 系统 > 安全 > Online Authentication Kit（在线认证服务） > C API > 结构体 > FIDO2_CredentialCreationOptionArray
category: harmonyos-references
scraped_at: 2026-12-09T12:41:49+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:4efc1df112ae43fbc5fcdb6f632238878738762be7b22e6118af38e243907661
---

## 概述

PublicKey凭证参数列表。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2（通行密钥服务）](passkey.md)

**所在头文件：** [fido2\_api.h](onlineauthentication_capi_header_fido2.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| uint32\_t [pubKeyCredParamNum](_f_i_d_o2___credential_creation_option_array.md#pubkeycredparamnum) | PubKeyCredParam参数数目。 |
| [FIDO2\_PublicKeyCredentialParameters](_f_i_d_o2___public_key_credential_parameters.md) \* [pubKeyCredParams](_f_i_d_o2___credential_creation_option_array.md#pubkeycredparams) | PublicKey凭证参数列表。 |

## 结构体成员变量说明

### pubKeyCredParamNum

```cpp
uint32_t FIDO2_CredentialCreationOptionArray::pubKeyCredParamNum
```

**描述**

PubKeyCredParam参数数目。

### pubKeyCredParams

```cpp
FIDO2_PublicKeyCredentialParameters* FIDO2_CredentialCreationOptionArray::pubKeyCredParams
```

**描述**

PublicKey凭证参数列表。
