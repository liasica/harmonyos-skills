---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-install
title: 快速入门
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 快速入门
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:51+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4cfcbbfc1c32aef1845272b48af92efe6fefa0432bd11fb8a8ac635476dbb23d
---

## 环境准备（Windows/macOS）

1. DevEco Studio版本要求：DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1、DevEco Studio 26.0.0 Beta2及以上版本。
2. DevEco Code插件依赖CodeGenie，需要在DevEco Studio菜单栏点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Plugins**，搜索和启用CodeGenie插件。CodeGenie插件默认已启用。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/XsBwRVqYQceRsciparBUuQ/zh-cn_image_0000002821743175.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAFF19B14BB9FA4F10E7B98B2A6201BA25837C206E5C4BB03163D187B7992A66)

## 环境准备（鸿蒙电脑）

在**设置** > **隐私和安全** > **高级**，开启**允许来自非应用市场的应用**开关。

若未开启**允许来自非应用市场的应用**开关，会导致DevEco Code新建会话失败，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e8/v3/QBfUawWUSzy--cIKOgaDAg/zh-cn_image_0000002795880980.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC781999E4836FCFCBC508A4C5943A447C1B89019C99ADB50C962248E6AC8CC3)

## 安装和更新

### 一键安装

1. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/cayOyEHCTzyXiWv__Y1adw/zh-cn_image_0000002792863252.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=044BCC18C5EC5391355563B921A85654B39ABF5DCC9D6F3F5B210EF92474551E)图标，打开DevEco Code**。**
2. 点击**Install Now**安装DevEco Code插件。若未登录请先点击**Sign in**，在华为账号登录页面完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/FPM_WVHZQFeo9vI3mI7EkQ/zh-cn_image_0000002821823167.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=5B6CF77F7A8EB2B9536962B2A30D48611C26EFA14F5209B8F5D5A002067D9694)
3. 点击**Installation complete.Restart IDE.**，重启DevEco Studio后开始使用。

**说明** 

* 若Windows/macOS版DevEco Studio的左侧边栏未出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/pTuTXqSjSc20kTqTJU4rfg/zh-cn_image_0000002793023236.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECE699B1846DC63C95748FC23400857ADD78659F8FF2C34477126342A02672B9)图标，需先点击弹窗中的**立即更新**，升级CodeGenie版本后，再安装DevEco Code插件。
* 鸿蒙电脑版DevEco Code插件安装后，无需重启DevEco Studio，即可开始使用。

### 本地安装

鸿蒙电脑版DevEco Code不支持该功能。

可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-code)获取最新的DevEco Code插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

DevEco Code插件版本需与DevEco Studio版本相匹配，具体对应关系如下：

* DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1支持安装DevEco Code Plugin 6.1.1 Release版本。
* DevEco Studio 26.0.0 Beta2及以上版本支持安装DevEco Code Plugin 26.0.1 Beta1及以上版本。

下载完成后，插件安装包无需解压，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings**（macOS为**DevEco Studio > Preferences****/****Settings**）**> Plugins**，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/YXdH5ro_QIyDN9fcPdbl7w/zh-cn_image_0000002821823169.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=818C75C599C4AB1DBD83814910D2D60E594669DBB324B756E5D8EA7FE58BF106) **> Install Plugin from Disk…**安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/g8QC8e_2RImNibFLzqK3gg/zh-cn_image_0000002821823183.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=A734145B34DDE023D3FA8F45BC3AC4C4970194065ACDAB5950953F5E80916C9D)
2. 在弹出的文件选择窗口中，选择**未解压的插件****包**的存放位置，点击**OK**确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/wfbGrbGHQ66mNlEBpKUK0Q/zh-cn_image_0000002821743167.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=ABF2D7896CA1B6FE8D876C51EA5D699405526D6C2E2BAE9945EECEC3415AC602)
3. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/q7cn57_tSQWAk9rsIVfyUg/zh-cn_image_0000002793023232.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=AD1E23164890741861C103D53FC7A0D55E54E74B0AF34ABED5EF623FEFB101BE)图标，登录后开始体验DevEco Code。

### 更新

鸿蒙电脑版DevEco Code不支持该功能。

进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> CodeGenie****> General**页面，勾选**Auto Update**，可以自动升级插件配置。开启自动升级后，若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；若管理台配置的插件不支持静默升级，会有弹框提示用户手动升级。未开启自动升级，也会有弹框提示用户手动升级。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/Z7PQUWL7Rdejyl5m3_eXFA/zh-cn_image_0000002825297763.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C6CD9B93CF37CA0376DE1C61B01FC0C995A7202AD00DF39ED38EB8A295C6791)

## 会话管理

* **新建会话**：点击顶部**New Conversation**，即可创建新会话。
* **重命名会话**：在会话标题上右键，点击**Rename**，即可输入新的会话名称。
* **收藏****会话**：在会话标题上右键，点击**Favorite**，即可收藏或者取消收藏。
* **归档****会话**：在会话标题上右键 ，点击**Archive**，即可归档。鸿蒙电脑版DevEco Code不支持该功能。
* **删除****会话**：在会话标题上点删除图标（鸿蒙电脑版DevEco Code为在会话标题上右键点击**Delete**），即可以删除会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/PYzS3p8TQS-5oNAvb5JAhQ/zh-cn_image_0000002792863254.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=79DE16A6376398087E8EB1B643E70F3A014B3A1A9DE2BABABA70AE43AA26346B "单击放大")

## 会话交互

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d3/v3/DQFpuT8HRcmDLWBVdUIReQ/zh-cn_image_0000002792863262.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=B2CBF224E93BCD998E2D6A530608A73CAF61CC6BF65E6051888EB76EB5E2A001 "单击放大")

* **发送消息**：在输入框需求描述，按**Enter**或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e/v3/Y1NmiDUYQmabutB2_RmY4A/zh-cn_image_0000002821743165.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BF61126E14E0F12C046AE87D76DB301783D87F47CF5B43ADE0607B750271104)按钮发送后，等待回复。
* **停止生成**：内容生成过程中，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/nM2KFHNnRfWGpvfxyLIkFA/zh-cn_image_0000002821823181.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=5873E533982BC0E440B24C7BC7EC8B75E95280C77F9E3CC95A301A9B15DA5533)按钮，即可停止生成。
* **查看历史输入对话**：输入框为空时，通过键盘上/下方向键可浏览已发送的会话，包括附件和文件引用。
* **添加上下文：**为会话添加上下文帮助工具更准确地理解开发者需求，可通过如下方式添加：

  + 方式一：在输入框中输入**@**符号，在弹出的项目文件搜索列表中选择所需文件，所选文件以标签形式显示在输入框上方（如@index.d.ts），问答时将自动读取所选文件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/6aC9qKI5TfSEAX2Y0mMaaQ/zh-cn_image_0000002821823179.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=BDD28FD021A32C8281F052F1A0BF07B6967165D8AFE77342141FEC9BFBEFC3D8)
  + 方式二：点击输入框中**＋**按钮，可以添加文件或图片（格式包括PNG、JPG、GIF、WEBP），问答时将自动读取附件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/ukIOgCF8Qgq_Ij2b6MlSoA/zh-cn_image_0000002793023218.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C462EB7A78EB6195C6CC8E57B78BC3AFB6C030804FB6953F6C85875934D1BF2)
  + 方式三：在编辑器选中代码后右键，选择**DevEco Code > Quick Chat**（鸿蒙电脑版DevEco Code为**Add to** **DevEco Code**），问答时将自动定位和读取所选代码行。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/88/v3/1gfijORYRi2vRj9op8gnvA/zh-cn_image_0000002792863266.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FE00597C85C9320693EBF640162FBE4AF26066B2E14821A6A68FB439FD6071C "单击放大")

## 模型切换

点击底部输入框的模型名称下拉框，即可切换模型；在搜索框输入模型名称快速过滤模型；点击**Add model**配置更多模型，配置模型具体请参考[配置Models](ide-deveco-code-plugin-models.md)。鸿蒙电脑版DevEco Code不支持模型搜索功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/N2flMQcUR0mdUzzIXjQL9Q/zh-cn_image_0000002821743173.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=FFEF6823F67A3942F6B248D96A1201134521F1A596736B271BB8EA9E292E1312)

## Agent模式切换

在底部输入框点击**Build**后的下拉框，可切换不同Agent模式。Agent模式介绍请参考[Agent模式](ide-deveco-code-agent.md)。

鸿蒙电脑版DevEco Code不支持Ask模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/83/v3/umAAaAMbSu-Woxwp7jwTOg/zh-cn_image_0000002825301801.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0F42403246A940AAD85FFD31CB01A7E70CDCAE7A92A43E854EA6971F1D4A2C7)

## 快捷命令

在底部输入框输入"**/**"，即可调用斜杠命令，通过键盘**上/下键**选择不同命令，点击**Enter**确认和点击**Esc**退出命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d1/v3/x6XKPFBWThS7TbqxOOPgVg/zh-cn_image_0000002793023230.png?HW-CC-KV=V1&HW-CC-Date=20261217T232751Z&HW-CC-Expire=31536000000&HW-CC-Sign=4586BB15D6121125D82D52935A4F3E7E2BA3442C6BC0C44BEC5A444D8A79D1D9)
