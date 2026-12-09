---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ui-generator
title: 应用UI生成
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 使用AI智能辅助编程（不推荐） > 应用UI生成
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:28+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:09a580ef32a16840e31a30e887852cb87976f8b7932f65b5914625563e9420a7
---

UI Generator用于快速生成可编译、可运行的HarmonyOS UI工程，支持基于已有UI布局文件（XML），快速生成对应的HarmonyOS UI代码，其中包含HarmonyOS基础工程、页面布局、组件及属性和资源文件等。

## 使用约束

建议使用DevEco Studio 5.0.3.700及以上版本。

## 启用插件

1. 在DevEco Studio菜单栏，点击**File > Setting****s...**（macOS为**DevEco Studio > Preferences****/Settings**）**> Plugins**，在Installed列表中找到UI Generator插件，点击**Enable**启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/xGVUGdTGTYKoQC6QB4KaDw/zh-cn_image_0000002793023884.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=08A79A131149D467AFA93FE70FA462003C8E0FA7BDBD190A81157ADDC1B93856)
2. 单击OK并关闭设置窗口，插件启用成功。

## 开始使用

1. 在DevEco Studio菜单栏点击**Tools > Generate Project From...**打开UI Generator工具，首次使用需要阅读并确认用户协议，确认后可继续使用。
2. 输入待配置项路径，点击**Next**进入下一步。

   | 待配置项 | 说明 |
   | --- | --- |
   | Installation package path | 待转换的APK应用包的路径，请提供未混淆的Debug版本应用包。 |
   | SDK path | 等于或高于编译应用包所使用版本的SDK路径。 |
   | Git Bash path | Git Bash工具存放路径。若本地已下载安装Git Bash，插件将自动获取其路径。 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/iCGnAdjOS8GMVbOkogRaFA/zh-cn_image_0000002821823833.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=007A53AB73BDAE85713A59B65858FE7838F6236F82C5B7885D16D02134F378B4)
3. 选择将要生成的XML页面（可在搜索框进行搜索），勾选后点击向右箭头将选中的XML导入至右侧。点击**Next**开始生成。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/cwcqkhuxT4ikZRxwEPORYA/zh-cn_image_0000002793023880.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB8ECE6539C40D9A6B0D9ADAE3E02416F9F3721A610934717347432BE2F386A0)
4. 配置输出工程待配置项，点击**Finish**进行生成。

   | 待配置项 | 说明 |
   | --- | --- |
   | Destination Path | 生成新工程的保存路径（默认生成到用户目录下UIGenerationProjects，用户可根据需要自行更改） |
   | Compatible SDK | 生成的新工程所使用的SDK版本 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/YCwjIMjkTrq5_5-taX41pA/zh-cn_image_0000002792863924.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A1A1385E4D946AE8E4E43FFD54AAD97847CF0A2A8D6E48370F4E2F25C31F73C)
5. （可选）如果所选XML无有效根节点，需要选择根节点信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/h7DQb1muRPmnFYrBzqxUWA/zh-cn_image_0000002821743827.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=630319A900698047C754173B180BA03E2222244467D7D1EF8B812043261C454A)
6. 点击**Finish**，在弹窗中点击确认，打开新工程。

   生成的页面位于entry > src > main > ets > pages目录下，可以点击Previewer查看页面预览效果。不支持生成的组件、属性会以注释的形式给出，方便后续定位修改。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/so0hxtp-TaKVi8I6kKMkng/zh-cn_image_0000002821823835.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=ADF33777507286203EE9A1A82AF26C787136A2D67A37B1101ABC78201454377A)
7. 生成的新工程内的entry > src > main > resources目录包含文本、图像、颜色资源。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/7So1S0GqSeazn-UFCjADsw/zh-cn_image_0000002793023882.png?HW-CC-KV=V1&HW-CC-Date=20261209T043928Z&HW-CC-Expire=31536000000&HW-CC-Sign=D7C06DBF355F29AC5AEADA3CE58C5FAE7E75034EE6ADAFD186E8D571860EBC57 "单击放大")

   更多操作指导，请参考视频课程：[毕方HarmonyOS UI代码生成工具](https://developer.huawei.com/consumer/cn/training/course/live/C101731322888995220)。
