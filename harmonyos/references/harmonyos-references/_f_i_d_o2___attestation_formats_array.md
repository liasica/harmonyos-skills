---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/_f_i_d_o2___attestation_formats_array
title: FIDO2_AttestationFormatsArray
breadcrumb: API参考 > 系统 > 安全 > Online Authentication Kit（在线认证服务） > C API > 结构体 > FIDO2_AttestationFormatsArray
category: harmonyos-references
scraped_at: 2026-12-09T12:41:47+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:149147c701f4849b2e1acf6a3bef1e42b8aa119e587009af282758226abbbc17
---

## 概述

依赖方的数组可以使用此成员指定一个关于认证方使用的证明语句格式的首选项。

**起始版本：** 6.0.0(20)

**相关模块：** [FIDO2（通行密钥服务）](passkey.md)

**所在头文件：** [fido2\_api.h](onlineauthentication_capi_header_fido2.md)

## 汇总

### 成员变量

| 名称 | 描述 |
| --- | --- |
| uint32\_t [attestationFormatsNum](_f_i_d_o2___attestation_formats_array.md#attestationformatsnum) | 认证器证明语句格式列表长度。取值范围：[0, 10]。 |
| char \*\* [attestationFormats](_f_i_d_o2___attestation_formats_array.md#attestationformats) | 认证器证明语句格式列表。 |

## 结构体成员变量说明

### attestationFormats

```cpp
char** FIDO2_AttestationFormatsArray::attestationFormats
```

**描述**

认证器证明语句格式列表。

### attestationFormatsNum

```cpp
uint32_t FIDO2_AttestationFormatsArray::attestationFormatsNum
```

**描述**

认证器证明语句格式列表长度。
