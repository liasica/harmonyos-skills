---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-arkui-inspector
title: 布局分析
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 编写与调试应用 > 应用调试 > 布局分析
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:52+08:00
doc_updated_at: 2026-12-17
content_hash: sha256:ecec9caf715cd4394fdebc3a7c6496e74ffecb6b0893f4039ca7f61dec7f987f
---

开发者可以使用ArkUI 界面检查器，在鸿蒙电脑DevEco Studio上查看应用在真机上的UI显示效果，并通过查看多次操作后的界面状态，快速分析定位UI界面存在的问题。

ArkUI 检查器支持的功能包括：

* [查看设备上应用的UI显示效果](ide-hmos-arkui-inspector.md#section754645394618)。
* 在组件树上选择组件，UI界面自动框选对应组件，属性列表显示当前组件的属性信息。
* 在UI界面点击选择组件，组件树对应组件变化为选中状态，属性列表显示当前组件的属性信息。
* [UI组件源码跳转](ide-hmos-arkui-inspector.md#section44774145517)，选中UI组件后点击源码跳转按钮即可跳转至源码位置。
* [查看当前页面上所有组件显示区域](ide-hmos-arkui-inspector.md#section141101548183310)。
* 在组件树上选择自定义组件，属性列表显示当前组件配置的[状态变量信息以及影响组件](ide-hmos-arkui-inspector.md#section1267731618213)。

## 使用场景

针对界面较复杂的应用：

* 通过组件树查看组件的父子关系，检查是否存在冗余组件。
* 针对应用在真机上运行出现UI界面显示异常，尤其经过多次界面复杂操作后产生的界面错误以及后台逻辑错误，进行问题分析定位。

## 约束与限制

* 已连接设备并运行应用或启动调试。
* 仅支持全屏应用。
* 不支持应用市场上架的发布签名应用。

## 操作步骤

1. 在DevEco Studio右侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/kE5jEi7IQz-uUokMJ_MU3Q/zh-cn_image_0000002838447093.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0A7D64E2C36AE3AB35B68CC3CBF4FADD7036B5E0F89274D564192C48A43D737 "单击放大")图标展开ArkUI 界面检查器。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/ThU8yUU8TWKjoMjQoDTJFA/zh-cn_image_0000002838447087.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=280A7D839E964F2EE854467D83F0D318CA69B7D49B9AAF68D9F10B79CEB46D7A)
2. 在设备应用列表选择要查看的设备和设备上的进程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/eb/v3/ch7BxF-nQAuXe_8EjCkyLw/zh-cn_image_0000002810167164.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=A526CCC87BDEF4715FC0D9308FB96989748D898D27A49FBE1C47646D5F350B28)
3. ArkUI 界面检查器上方区域显示当前设备的UI界面，左下方区域为当前的组件树结构，右下方区域为选中组件的属性信息。

   可以在左下方区域组件树上或在上方UI界面点击选择组件。当设备上UI发生变化时，可点击右上角![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/R7UqOJnsSvKsioXDsRymNA/zh-cn_image_0000002838367079.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=F3363863ABB8646261A3499573B9834132BBF46206EF25E6710D3D8B18078D10 "单击放大")按钮同步设备上的UI效果。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/IXvGjn40TzCmwvYxuZgHQQ/zh-cn_image_0000002810167170.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD2D44A93A5563DCE3E51DFCD79FF126028DF71C39142C97A17B6A7211BBFE17)
4. 点击右上角的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/APtKWcnuSsygduWijHXJXA/zh-cn_image_0000002810327140.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=70BBBC436EA7FD0F5AF5035A75058F3AFE253C314B7A69ADFA01AA8B297C9F72)按钮，可断开与设备的连接。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/P_bdpjL0SViItVWvDkT2Gg/zh-cn_image_0000002838447099.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=8DC95BB77308F02AB003EA77C470D3267513A03C15D3948620D97A0AA6FEBE40)

## 显示组件信息

* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/f7blFEqbSC2q3QyxKs_pHw/zh-cn_image_0000002810327152.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=0DDA235FAA796A370B9D76D9656AA4DA2441682AA4A6A2116EEB940AB2F15D4A)，勾选**显示统计数据**，可显示组件树组件信息。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/PPxdR0feSIugqWbZaGtSIg/zh-cn_image_0000002838367087.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=D4E03D0A425E268D1F51258E4BE0B456A5FDF60AF01CEE923E4EDC0CF15D2A24)
* 点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ca/v3/XjuTLUNTQzWjuoSCV4yFHA/zh-cn_image_0000002838367077.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=BFA875D8901B1A1BBE1C8645E8C7ED461C9E3AE87EC18142C0CE1A465693F72A)，勾选**显示隐藏组件**，可显示隐藏的组件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/g0CEtNjWTSKgXSa-GL8TsA/zh-cn_image_0000002838447085.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=4A86F6B7AE6B929ECD542E8B13318526BF5E6EAE4D3F8257F21A758D01AA06DC)

## UI组件源码跳转

1. 点击编辑器上方![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/5pVMGENhTeOr8ZAv035SJw/zh-cn_image_0000002838447089.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BCCA2972767318ACD67C6EE22F36310BD7428652910589A8A7EAFC90CFC6830)按钮，在菜单中点击**Application**并选择相应模块，点击右侧编辑![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/T_7wBE8zQrSpay8p-gEIvg/zh-cn_image_0000002838367075.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=B7336CEFDA7F1EAA69BD9644E28E9A165D8371E0D00444DC9E666900EFFE98BD)按钮打开配置界面。在**通用**中，勾选**启用源码行跳转**，重新运行工程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/gi0h55xoSfK1FAwarJEhZA/zh-cn_image_0000002838367071.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=B422328A1B68CAAD03B3A67B905C2ABADF4762C53D7BAD56C18D941BC49780BB)
2. 在ArkUI 检查器中，选中要进行源码跳转的UI组件。点击右下方的源码跳转，即可跳转到UI组件源码位置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/HYUuDJM3TTaKx4J_Pzu30Q/zh-cn_image_0000002810167154.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=1FF8DE9805E244804DEFBEA5B1CE76A1980E570A6113B5E1E42A8E5528FB83E9)

## 显示布局边框

点击组件树上方的![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e4/v3/hIBJ5CqVTtWPv9sq-f2Dtw/zh-cn_image_0000002810327138.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=354F45D25D83CE68531CD6C0B4A51B5AE5048D93F9E6AA0E05FC8BC8C2485AC0 "单击放大")按钮，可显示当前页面组件的布局信息。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/t_JOEg3AT3i7JZ1VjtLaAg/zh-cn_image_0000002810167156.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF201D1AC8CB5A91EDDF0E1FBCE0FAD4D1923DF9CEE80E254D6A52522077BF9C)

## 查看UI组件的状态变量

点击组件，可以查看组件的状态变量，以及状态变量影响的下一层组件

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/7hCkL8CNRVaiqZ6lMrGdCg/zh-cn_image_0000002838367081.png?HW-CC-KV=V1&HW-CC-Date=20261230T011652Z&HW-CC-Expire=31536000000&HW-CC-Sign=780BB8D02ABB133740C7D2D025E9DE424D68E8856991C39E18ED9F779BED241D)
