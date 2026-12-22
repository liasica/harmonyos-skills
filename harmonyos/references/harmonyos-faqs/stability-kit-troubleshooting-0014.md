---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-troubleshooting-0014
title: aa命令常见问题
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 故障排查 > aa命令常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:8eb76d4f2f043cc8213b818840201d33dd8ad5f20994ae96d9de85150f3521ab
---

## 问题现象

通过hdc shell aa start -U传递一个url参数时，应用实际接收到的url中缺失部分参数，如实际执行如下命令：

```screen
hdc shell aa start -U "www.example.com?yy=11&xx=2"
```

应用侧获取到的url缺失xx=2参数。

## 定位过程

1. aa命令生效只是参数丢失，说明环境没有问题。
2. 通过-U传递url参数时需要遵守url编码规范，特殊字符需要转义。
3. 查看传递的url中包含'&'特殊字符，但没有进行转义，可以判断特殊字符存在问题，特殊字符转义后再进行测试参数正常，从而可以判断参数丢失就是特殊字符没有转义导致。

## 分析结论

使用-U命令传递的url中包含特殊字符'&'，特殊字符未做特殊处理，导致命令行解析异常，丢失了字符'&'后面的数据。

## 修改建议

1. 通过"\"转义特殊字符，如下所示：

   ```screen
   hdc shell aa start -U "www.example.com?yy=11\&xx=2"。
   ```
2. aa命令整体添加双引号，同时给-U后面的url参数添加单引号，如下所示：

   ```screen
   hdc shell "aa start -U 'www.example.com?yy=11&xx=2'"。
   ```
