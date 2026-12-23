---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-debug-native-memory-view
title: 查看内存信息
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 代码调试 > Native代码调试 > 查看内存信息
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:57+08:00
doc_updated_at: 2026-11-06
content_hash: sha256:83bb632055fac605cbe40d3c81db39363b04d7a8363c93136e2515af1c17b9ea
---

在native调试窗口中，点击**内存**，打开内存查看窗口。

## 查看指定地址内存

在内存视图中，填写地址、数量、进制，点击地址旁的搜索按钮，或者按回车键，查看对应地址处的内存。

返回的数据显示在下面的数据表中，第一列显示地址，0-F每个方框显示一个字节内存数据的十六进制形式，一行显示16个字节的内存数据，最后一列显示每一个字节对应的ASCII值。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/18/v3/YSNAhLk8RzepnOwcpiHCQw/zh-cn_image_0000002810327160.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=D363E36CE8A895338544A65EDD746DB2AB44A5B14B1E6A1DCCBF2B720A748FE2)

支持内存值以十六进制、十进制、二进制展示，下拉框选择**Hexadecimal、Decimal或Binary**，默认为**Hexadecimal**。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/RBzDoXzrTWmhs2vpVm1NjQ/zh-cn_image_0000002810167176.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=9499570378939303E1506D740408EFF3FC876A3BA6E6C24A80A4C0E8A366F8C5)

## 内存修改

可以在内存格上双击，输入想要修改的内存来修改对应地址处的内存值。十六进制可以输入1-2位，十进制可以输入1-3位，二进制可以输入1-8位，输入的值转换为十进制数值范围为0-255（一个字节8位）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/sXPTG8k_Txy7ut_bFFqqsg/zh-cn_image_0000002810327162.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BD36D5B0F1114803A0D1BB8B8302433E24DD2519907F0B7D5974E886342D774)

修改完之后，ASCII码也会同步刷新。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/pqQtIBx2QEurVQLeCXpCkQ/zh-cn_image_0000002810167174.png?HW-CC-KV=V1&HW-CC-Date=20261223T001557Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DA82907BB6636863422FF39841EA4DF24C7725F411844E3D36A461A0650633D)
