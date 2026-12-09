---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___public_key_credential_descriptor_array
title: FIDO2_PublicKeyCredentialDescriptorArray
breadcrumb: API参考 > 系统 > 安全 > Online Authentication Kit（在线认证服务） > C API > 结构体 > FIDO2_PublicKeyCredentialDescriptorArray
category: harmonyos-references
scraped_at: 2026-12-09T12:41:49+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:78ee80ac5ee29793f0d9bc4846c32bb2730f5f156d8f6bb76462a90244782efd
---

## 概述

PublicKey凭证描述符数组。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2（通行密钥服务）](passkey.md)

**所在头文件：** [fido2\_api.h](onlineauthentication_capi_header_fido2.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| uint32\_t [allowCredentiallNum](_f_i_d_o2___public_key_credential_descriptor_array.md#allowcredentiallnum) | 允许凭证数目，最大为20。 |
| [FIDO2\_PublicKeyCredentialDescriptor](_f_i_d_o2___public_key_credential_descriptor.md) \* [allowCredentials](_f_i_d_o2___public_key_credential_descriptor_array.md#allowcredentials) | 允许的凭据列表。默认值为[]。 |

## 结构体成员变量说明

### allowCredentiallNum

```cpp
uint32_t FIDO2_PublicKeyCredentialDescriptorArray::allowCredentiallNum
```

**描述**

允许凭证数目。

### allowCredentials

```cpp
FIDO2_PublicKeyCredentialDescriptor* FIDO2_PublicKeyCredentialDescriptorArray::allowCredentials
```

**描述**

允许的凭据列表。默认值为[]。
