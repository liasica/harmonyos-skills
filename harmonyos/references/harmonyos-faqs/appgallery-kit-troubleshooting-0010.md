---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/appgallery-kit-troubleshooting-0010
title: 应用打包签名及上传上架问题排查与解决
breadcrumb: FAQ > 应用服务开发 > 应用市场服务（AppGallery Kit） > 故障排查 > 应用打包签名及上传上架问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:07+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:1175c9aa7954b09bf71d50261d2cb61a5818440479e4e45fbcf3739ac440d613
---

## 证书状态或类型不匹配导致打包签名失败

### 问题现象

在开发完成后，申请、下载证书及对应Profile，期望能打包并正式发布应用，在工具中单击**Build > Build Hap(s)/APP(s) > Build APP(s)** 后报错：

```txt
hvigor ERROR: Failed :entry:default@SignHap...
hvigor ERROR: Tools execution failed.
08-22 18:07:18 ERROR - hap-sign-tool: error: Signature verify failed
Detail: Please check the message from tools.
hvigor ERROR: BUILD FAILED in 12 s 170 ms
```

### 定位过程

* 检查证书是否过期，是否误用了已吊销的证书。
* 检查证书文件和调试Profile文件是否配套使用。
* 检查调试证书和调试Profile文件的文件名是否包含中文。

  参考内容：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9b/v3/G926tTUkTZaHe0kwuvigKw/zh-cn_image_0000002835064475.png?HW-CC-KV=V1&HW-CC-Date=20261222T021006Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D933DBE0881B3F32CC7E4D9EA45BAA18F50403E3055AE100E40743314CAED6A "单击放大")

### 分析结论

* 使用的证书状态“非生效”状态。
* 使用的证书类型与Profile类型不匹配：Build Hap(s)/APP(s)时，选用了发布证书+调试Profile，或调试证书+发布Profile。
* 调试证书和调试Profile文件是中文命名，本地调试配置这两个文件路径时发生乱码，把文件名修改成英文后重新进行配置会报此错误。

### 修改建议

* 核查证书状态，若证书已过期，请重新申请新的证书及Profile。
* 重新选取对应类型的证书及Profile，再次构建应用包。
* 在HarmonyOS 开发者中心平台生成对应的调试证书和调试Profile文件时，建议使用英文命名，后续本地调试配置文件路径时就不会产生乱码，避免了修改调试文件名，可避免因与云端文件不一致导致的签名失败。

## JDK版本不一致导致签名失败

### 问题现象

本地java环境是jdk11，打包报错提示签名失败：

```txt
ERROR: Tools execution failed.
02-26 10:20:24 ERROR - hap-sign-tool: error: Init keystore failed: Integrity check failed: java.security.NoSuchAlgorithmException: Algorithm HmacPBESHA256 not available
* Try the following:
> The key store file does not exist, please check the key store file path.
> Incorrect keystore password, please input the correct plaintext password.
> The keystore was created by a newer JDK version, please use the same JDK version
Detail: Please check the message from tools.
```

### 定位过程

* 密码输入是否错误。
* 密钥(keyalias)密码和密钥库(p12)密码是否颠倒使用。
* 检查当前jdk版本在生成密钥文件后是否升级过。

### 分析结论

当前报错是生成keystore的jdk版本和执行签名的jdk版本不一致导致的。

### 修改建议

保证电脑中jdk版本与DevEco Studio中jdk版本一致，重启daemon。

## 调试与发布签名混用导致上传报错993

### 问题现象

使用同一套证书和Profile打包应用后，上传软件版本时提示错误码993。

### 定位过程

检查签名配置文件中是否同时配置了调试和发布两种签名信息。

### 分析结论

签名时将调试证书和发布签名信息同时写入了配置文件，调试证书与发布签名配置混用导致上传校验不通过。

### 修改建议

* 删除签名配置文件中的调试签名配置，仅保留发布签名信息。
* 若需保留调试签名配置项，则将其签名信息修改为与发布配置一致。

## 发布Profile未同步导致上架报错993

### 问题现象

重新申请发布证书后，应用上架时控制台报错993，提示证书Profile报错。

### 定位过程

* 在1.19.2.8
* 控制台“证书、APP ID和Profile”页面检查发布Profile绑定的证书是否为新申请的证书。
* 导出应用包上的证书和Profile进行验证：从DevEco Studio的安装目录中找到hap-sign-tool.jar，执行以下命令（旧版本工具需将命令中的verify-app改为verify-hap，否则无法成功导出），命令执行完成后会生成cer证书文件和p7b Profile文件：

  ```bash
  java -jar hap-sign-tool.jar verify-app -inFile "xxx-signed.hap" -outCertChain "outCertChain.cer" -outProfile "outprofile.p7b"
  ```
* 登录HarmonyOS 开发者中心控制台，进入“证书、APP ID和Profile”页面，下载证书和Profile，用文本编辑器对比证书文本内容，并计算Profile文件的SHA256进行对比。Windows下计算SHA256的cmd命令：certutil -hashfile D:\xx\profile\outprofile.p7b SHA256（SHA256也可以在应用管理页面对应应用的基础信息页面“SHA256证书/公钥指纹”模块直接查看）。如果证书文本内容一致、Profile的SHA256一致，说明应用包上的证书和Profile与HarmonyOS 开发者中心页面上的一致。

### 分析结论

发布Profile未同步更新，仍绑定旧证书，与新申请的证书不匹配，导致上架报错993。

### 修改建议

1. 在HarmonyOS 开发者中心控制台“证书、APP ID和Profile”页面检查发布Profile绑定的证书是否为新申请的证书。
2. 若Profile仍绑定旧证书，删除旧Profile，基于新证书重新创建发布Profile。
3. 在DevEco Studio的build-profile.json5中更新signingConfigs的storeFile、certPath、profile路径，指向新证书和新Profile。
4. 使用更新后的签名配置重新打包上传。
