---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-computing-platform-troubleshooting-0001
title: CANN Kit离线模型转换工具使用报错
breadcrumb: FAQ > AI功能开发 > 计算平台 > CANN异构计算框架（CANN Kit） > 故障排查 > CANN Kit离线模型转换工具使用报错
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:29+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:e13a0053c49b35e14e3e6690139a9e1190147247b99f71f7d3126baf34cd3735
---

## 问题现象

使用CANN Kit提供的OMG模型转换工具进行转换时，执行如下命令会产生报错。

```shell
omg --model XXX.tflite --framework 3 --output ./mobilenet_v2 --input_shape input_1:-1,224.1,224,0 --out_nodes predictions/Softmax
```

## 定位过程

问题描述中的转换命令有三点错误，给出的解决方案如下：

1. XXX.tflite模型虽然是TensorFlow框架的模型，但是官方目前只支持TensorFlow2.0的XXX.pb格式的模型。如果一定要将XXX.tflite转为XXX.om模型，可以先将XXX.tflite模型转为官方支持的框架模型，再转为XXX.om模型。
2. 模型的输入shape:"-1,224.1,224,0"只能是正整数，-1，224.1和0是不符合要求的，并且还要保证--input\_shape的输入参数与模型输入的shape一致兼容。
3. 单输出节点的参数格式，应为--out\_nodes predictions/Softmax:0。

更多OMG参数说明，请参考[OMG参数](../harmonyos-guides/cannkit-overall-parameter.md)。

## 分析结论

在使用OMG离线模型转换工具时，需确认原AI模型官方是否支持，如果官方不支持，可以先将模型转换为官方支持的模型，再使用OMG离线模型转换工具。此外，还需要注意转换命令其它参数是否合理。

## 修改建议

针对当前无法直接转换的模型（如TensorFlow Lite），可以先将模型转换为官方支持的框架模型，再转换为OM模型部署到端侧应用中。
