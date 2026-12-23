---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-cross-language-debugging
title: 跨语言调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > 跨语言调试
category: harmonyos-guides
scraped_at: 2026-12-23T08:15:44+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:cfaffce8e192de47b0340574c31b8635178500813223c2891f080c9ff57dc4f1
---

DevEco Studio支持C++和ArkTS的跨语言调试，可以同时调试这两种语言。整体操作体验与单一语言调试一致，无需额外在对应语言添加断点，提升了使用两种语言混合开发的调试效率。

1. 将DevEco Studio与设备进行连接。如果使用真机设备，请先对应用/元服务进行签名，具体请参考[为应用/元服务进行签名](ide-signing.md)。
2. 在菜单栏单击**Run > Edit Configurations**，选择**Application**下的模块名（如entry），然后在右侧窗口中选择**Debugger**，将**Debug type**设置为“Dual(ArkTS/JS + Native)”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/WNpOfXiPQ8-8esXa2Nih4Q/zh-cn_image_0000002810431108.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=639D27A029DB6543617478A0B12857C2C5A0206C50101F6A1E616502147EDA60)
3. 代码调试执行到ArkTS调用C++方法处，点击Step Into可以进入到对应的C++方法的第一行代码处。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/X795sBXnQ-GMU-ULE-_Img/zh-cn_image_0000002838591017.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=1ADE4E7397C33C3F964A96646D4C9E989247E3C01BB8ED99E86B900FE6263C40)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/0GIfcFy2SS2Bh8Oda6iSjQ/zh-cn_image_0000002810431112.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3DD871B1421AC18E4F7D4FF3605C84BB1DFA3631BE8E696858C2B208D625BAE)
4. 进入到C++代码后，可以从左下角Frames区域查看C++的调用栈，如需查看对应的ArkTS调用栈，在Frames区域中单击鼠标右键，勾选**Show ArkTS Stack Frame。**点击调用栈可以跳转到对应的代码行。

   **说明** 

   从DevEco Studio 6.0.0 Beta3版本开始，支持查看ArkTS变量，其他变量相关的操作暂不支持。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/dHQv3uFIR5CkKzLOK9vzgA/zh-cn_image_0000002810431116.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0850738198F286FF6B26A49FAF5B5566B6FC346FB84CB672E036ABDCC2BA3F2)
5. ArkTS调用C++方法之后的代码存在断点时，点击Resume可以回到下一个ArkTS断点处，继续进行ArkTS代码调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/bKwD913XS9ygkdSCuncc-g/zh-cn_image_0000002810591108.png?HW-CC-KV=V1&HW-CC-Date=20261223T001544Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F976A26DFC486BB5A14D431F9A8585501F7C9BCEF18FE9B8A9AA2C67266D33A)
