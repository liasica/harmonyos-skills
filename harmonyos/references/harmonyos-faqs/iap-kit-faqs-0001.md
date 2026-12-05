---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/iap-kit-faqs-0001
title: JWS数据解码与验签常见问题
breadcrumb: FAQ > 应用服务开发 > 应用内支付服务（IAP Kit） > 常见问题 > JWS数据解码与验签常见问题
category: harmonyos-faqs
scraped_at: 2026-12-05T10:29:37+08:00
doc_updated_at: 2026-12-04
content_hash: sha256:654d9419730b81dec5f37dd98fcd2f4ca72575c0b1f11d2dce4be66b55a0735c
---

**Q：IAP服务器API返回结果以及服务端关键事件通知返回的是JSON Web Signature（JWS）格式的数据，针对该数据开发者如何进行解码和验签？**

**A：**IAP服务器返回的JWS的数据由Header、Payload和Signature三部分数据组成，需要分别进行Base64编码，然后才能进行传输，Header解码后的alg和typ参数是固定为ES256和JWT，对于x5c证书链需固定顺序为叶子证书、中间证书、根证书，后续按照如下步骤进行解码验签：

1. 使用Huawei CBG Root CA G2证书对证书链进行验证；
2. 校验叶子证书的OID：1.3.6.1.4.1.2011.2.415.1.1（固定值）；
3. 证书校验通过则从叶子证书获取到PublicKey；
4. 使用Header指定的算法和获取到的PublicKey进行JWT验签，服务端验签参考文档：[JWS解码和验签示例](../harmonyos-references/iap-verifying-signature.md#jws解码和验签示例)。

其中，步骤1中使用的Huawei CBG Root CA G2根证书文件RootCaG2Ecdsa.cer，可从IAP Kit[对返回结果验签](../harmonyos-references/iap-verifying-signature.md)文档下载，部署到服务器侧并配置证书路径，作为证书链校验的信任锚点。

以Java语言为例的部分示例代码如下，代码中依次完成alg校验、x5c证书链校验、JWT验签及Payload的Base64URL解码：

```java
public static String checkAndDecodeJWS(String jwsStr) throws Exception {
    if (jwsStr == null || jwsStr.isEmpty()) {
        // TODO: Need to replace it with the actual business logic.
        throw new Exception("jwsStr was null");
    }
    DecodedJWT decodedJWT = JWT.decode(jwsStr);
    if (!HEADER_PARAM_ALG_ES256.equals(decodedJWT.getAlgorithm())) {
        // TODO: Need to replace it with the actual business logic.
        throw new Exception("alg must be ES256");
    }
    String[] x5cChain = decodedJWT.getHeaderClaim(HEADER_PARAM_X5C).asArray(String.class);
    if (x5cChain == null) {
        // TODO: Need to replace it with the actual business logic.
        throw new Exception("x5c chain was null");
    }
    // Verify the x5c certificate chain and obtain the public key.
    PublicKey publicKey = verifyChainAndGetPubKey(x5cChain);
    // Use the public key to verify the signature of the jws.
    JWTVerifier jwtVerifier = JWT.require(Algorithm.ECDSA256((ECPublicKey) publicKey)).build();
    jwtVerifier.verify(decodedJWT);
    // Decode and return the payload.
    return new String(Base64.getUrlDecoder().decode(decodedJWT.getPayload()), StandardCharsets.UTF_8);
}
```

**Q：JWS数据支持的证书类型有哪些？**

**A：**通过TLS1.2和TLS1.3加密套件生成的证书目前JWS数据都是支持的。其中TLS1.3版本对应的加密套件是TLS\_AES\_128\_GCM\_SHA256、TLS\_AES\_256\_GCM\_SHA384和TLS\_CHACHA20\_POLY1305\_SHA256，TLS1.2版本对应的加密套件是TLS\_ECDHE\_RSA\_WITH\_AES\_256\_GCM\_SHA384，TLS\_ECDHE\_RSA\_WITH\_AES\_128\_GCM\_SHA256，TLS\_ECDHE\_ECDSA\_WITH\_AES\_256\_GCM\_SHA384和TLS\_ECDHE\_ECDSA\_WITH\_AES\_128\_GCM\_SHA256。
