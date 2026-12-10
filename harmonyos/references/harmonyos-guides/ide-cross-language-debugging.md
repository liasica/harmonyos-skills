---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-debugging
title: 跨语言调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > 跨语言调试
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:48+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:aaebb4af9cc3f3e4c624d630dee6f2c12c5bab660169effec199569171fa379b
---

DevEco Studio支持C++和ArkTS的跨语言调试，可以同时调试这两种语言。整体操作体验与单一语言调试一致，无需额外在对应语言添加断点，提升了使用两种语言混合开发的调试效率。

1. 将DevEco Studio与设备进行连接。如果使用真机设备，请先对应用/元服务进行签名，具体请参考[为应用/元服务进行签名](ide-signing.md)。
2. 在菜单栏单击**Run > Edit Configurations**，选择**Application**下的模块名（如entry），然后在右侧窗口中选择**Debugger**，将**Debug type**设置为“Dual(ArkTS/JS + Native)”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/g0wEywzMQX-e1rhF3wrjIg/zh-cn_image_0000002821823677.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=9145DE313C7EB7BE4906920323EA9FB6196EA057320C9E41F6732C1616F136B8)
3. 代码调试执行到ArkTS调用C++方法处，点击Step Into可以进入到对应的C++方法的第一行代码处。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5c/v3/l2Rih4VPSWKqcgDcfV2E8A/zh-cn_image_0000002793023728.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=D1300C59A6020DA638946DF6EDA97BB8E4A52D81F8701818FEEAF5ADF0978794)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/38MPAcJbTQiOCVWNPOhKOQ/zh-cn_image_0000002793023724.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A0B1FB279B7E244DE8C096BFB756C2B1B6B0FDBADE3330C096166B5A7A238D3)
4. 进入到C++代码后，可以从左下角Frames区域查看C++的调用栈，如需查看对应的ArkTS调用栈，在Frames区域中单击鼠标右键，勾选**Show ArkTS Stack Frame。**点击调用栈可以跳转到对应的代码行。

   **说明** 

   从DevEco Studio 6.0.0 Beta3版本开始，支持查看ArkTS变量，其他变量相关的操作暂不支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/nlkgz6ukQtGqq7-3NDnmGQ/zh-cn_image_0000002792863766.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=4286F9EF80956006A0C9CED22D1D0CC5C4D6CD8595F7219F24419C3C291B75C2)
5. ArkTS调用C++方法之后的代码存在断点时，点击Resume可以回到下一个ArkTS断点处，继续进行ArkTS代码调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/9GcYxS3bSde8D2LUREM7Yw/zh-cn_image_0000002821823675.png?HW-CC-KV=V1&HW-CC-Date=20261210T084747Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4794503D8D025184ABDDAF20909AB2F6D01922BEA39C87B2BE4F48E55019ACA)
