---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-faq-0004
title: 如何通过hdc命令获取当前真机调试的页面信息
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 常见问题 > 如何通过hdc命令获取当前真机调试的页面信息
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:64c1885065bb2dfeba46e517ac50976b4b01878d855a6d7ef637ca0109ffedb8
---

**Q：如何通过hdc命令获取当前真机调试的页面信息，判断当前是哪一个page页面？**

A：获取当前真机调试的页面信息，操作步骤如下：

1. 执行hdc命令，将在真机的/data/local/tmp目录下生成一个json文件，命令参考如下：

   ```screen
   hdc shell uitest dumpLayout
   ```
2. 通过DevEco Device File Browser查看/data/local/tmp下的layout\_xxx.json文件,type为root的attributes属性展示了当前页面对应的应用信息：abilityName、bundleName，以及当前页面对应的页面路径PagePath。
