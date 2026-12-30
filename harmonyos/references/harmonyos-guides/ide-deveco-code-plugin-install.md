---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-plugin-install
title: 快速入门
breadcrumb: 指南 > DevEco Code > DevEco Code Plugin > 快速入门
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:56+08:00
doc_updated_at: 2026-12-29
content_hash: sha256:1bbc04acfad2cdb66fce32a0670c922588d4a2605c5d19d782fb607eac88b8dd
---

## 环境准备（Windows/macOS）

DevEco Studio版本要求：DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1或DevEco Studio 26.0.0 Beta2及以上版本。

* DevEco Studio 6.0和DevEco Studio 6.1版本：需要在DevEco Studio菜单栏点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Plugins**，搜索和启用CodeGenie插件。CodeGenie插件默认已启用。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d5/v3/o73QX72jQmaAROyAtH5Nmw/zh-cn_image_0000002810816046.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=4843174160D82FCBAD75EFF92E94F33A1D8B0431A59663627DC50C9C1B80509E)
* DevEco Studio 26.0.0 Beta2及以上版本：需要在DevEco Studio菜单栏点击**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**）**> Plugins**，搜索并启用DevEco Code Plugin、DevEco Code。默认已启用。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fd/v3/a-KDszl6TAiroWY0Yn2BdQ/zh-cn_image_0000002838775975.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F02FCAB66A898B4E7A77D2FC3ABFE8C2D4ACDFD8825807DBD4DDEBB9C7B4335 "单击放大")

## 环境准备（鸿蒙电脑）

在**设置** > **隐私和安全** > **高级**，开启**允许来自非应用市场的应用**开关。

若未开启**允许来自非应用市场的应用**开关，会导致DevEco Code新建会话失败，需要重启DevEco Studio。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/RDulX745RPKsGQ34TGfN0Q/zh-cn_image_0000002795880980.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=B8D5CDBD7C6081EA204B0E9A4E639C2CA7AA5558095869FED00542373BB62A21)

## 安装和更新

### 一键安装

1. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/juCnP89LQjGWLNrvE-5VjA/zh-cn_image_0000002792863252.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=63EEE336B9573A8EE61E0D1E706B98FCDCD2F46E62F421306C75E0BEEC32F2A1)图标，打开DevEco Code**。**
2. 点击**Install Now**安装DevEco Code插件。若未登录请先点击**Sign in**，在华为账号登录页面完成登录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/CTo2moG5RNq9-nZ0BHIPpQ/zh-cn_image_0000002821823167.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=737DBF9AC9A11C51B70CA90660A7E99F430429E76F77F33779D841EF9C998DA2)
3. 点击**Installation complete.Restart IDE.**，重启DevEco Studio后开始使用。

**说明** 

* 若Windows/macOS版DevEco Studio的左侧边栏未出现![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/h1dlmQY7RIqy1yx0UBsP_w/zh-cn_image_0000002793023236.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=20A01AD8BC562720D3BEBCA686B9803971B15B9F8D74B42A06E7457E46110B93)图标，需先点击弹窗中的**立即更新**，升级CodeGenie版本后，再安装DevEco Code插件。
* 鸿蒙电脑版DevEco Code插件安装后，无需重启DevEco Studio，即可开始使用。

### 本地安装

鸿蒙电脑版DevEco Code不支持该功能。

可通过[下载中心](https://developer.huawei.com/consumer/cn/download/deveco-code)获取最新的DevEco Code插件版本，并根据下载中心页面**工具完整性**指导进行完整性校验。插件安装包的存放路径不能包含中文字符。

DevEco Code插件版本需与DevEco Studio版本相匹配，具体对应关系如下：

* DevEco Studio 6.0.0、DevEco Studio 6.0.1、DevEco Studio 6.0.2、DevEco Studio 6.1.0、DevEco Studio 6.1.1支持安装DevEco Code Plugin 6.1.1 Release版本。
* DevEco Studio 26.0.0 Beta2及以上版本支持安装DevEco Code Plugin 26.0.1 Beta1及以上版本。

下载完成后，插件安装包无需解压，依照下方步骤进行安装：

1. 在DevEco Studio菜单栏，点击**File > Settings**（macOS为**DevEco Studio > Preferences****/****Settings**）**> Plugins**，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/wqg8Q4NdQXyK6CaXSVAHqQ/zh-cn_image_0000002821823169.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=F24D04CEBF329DFF0E38AA5FE57B0859EC9D53E198183C3CBCEC2564403A913F) **> Install Plugin from Disk…**安装本地插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/K2WwtH81Qpyyy6RSCoBLXw/zh-cn_image_0000002821823183.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D577040BB648CD3F350F76F30B57903491314A36350095C31BD747254F17FF5E)
2. 在弹出的文件选择窗口中，选择**未解压的插件****包**的存放位置，点击**OK**确认安装插件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/c28urP-tRuO5fOpOdGyRlg/zh-cn_image_0000002821743167.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5205602B33E18FCD9D639D543CF98607AD0D4595D8F59DE9E74500E70457910)
3. 在DevEco Studio左侧边栏点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/Oi5OJY79SFaZlAANyjV-tw/zh-cn_image_0000002793023232.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=467EAB64105978436A99EDBF8D7FBFDD78D6967ED0F283A43A7E4D56A27FE952)图标，登录后开始体验DevEco Code。

### 更新

鸿蒙电脑版DevEco Code不支持该功能。

进入**File > Settings**（macOS为**DevEco Studio > Preferences/Settings**） **> AI****> General**页面，勾选**Auto Update**，可以自动升级插件配置。开启自动升级后，若管理台配置的插件可以静默升级，且系统检测到插件需要更新时，插件会自动升级；若管理台配置的插件不支持静默升级，会有弹框提示用户手动升级。未开启自动升级，也会有弹框提示用户手动升级。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/Rj2HJNhgTge0gxs7zjuYhA/zh-cn_image_0000002838895969.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B46C7C72FC7B4FEB039B900B927A7515A7F5D222A9FB49E39439E48AD84BF8E "单击放大")

## 会话管理

* **新建会话**：点击顶部**New Conversation**，即可创建新会话。
* **重命名会话**：在会话标题上右键，点击**Rename**，即可输入新的会话名称。
* **收藏****会话**：在会话标题上右键，点击**Favorite**，即可收藏或者取消收藏。
* **归档****会话**：在会话标题上右键 ，点击**Archive**，即可归档。鸿蒙电脑版DevEco Code不支持该功能。
* **删除****会话**：在会话标题上点删除图标（鸿蒙电脑版DevEco Code为在会话标题上右键点击**Delete**），即可以删除会话。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/lzIFXgvlSpexKEjwtBMm_w/zh-cn_image_0000002792863254.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=032E1A78647027691875B9AFCA96E6518CD105509952A950F588BB7C33E5C370 "单击放大")

## 会话交互

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/jfiNmIHyRdiihR7ymMvCmQ/zh-cn_image_0000002839474439.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=2EEF83CA6C53F194EE6E834342DF72F6B15315945619A6E877FD90571BDD511B)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/lthQecutRHO717NQUkFy1w/zh-cn_image_0000002839354455.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=5DEF973C93D25E43B55316285E524D7E10348F9BBDCEB8E88C09FC375F5ECDDB)

* **发送消息**：在输入框需求描述，按**Enter**或点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/Ebd2__TdQEmclioyXq9-bw/zh-cn_image_0000002821743165.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=41DC141BC12447FFDB9147BF2739129ED0AE5711BA7E72CF4248AF365E518EF6)按钮发送后，等待回复。
* **停止生成**：内容生成过程中，点击![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/44/v3/gJevTBPBS_efHB-m5_7wXw/zh-cn_image_0000002821823181.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=74C3CD7BFFE5624EB16B20B73D57D6C616B40E02D5578620752B7C5EF9F68BF7)按钮，即可停止生成。
* **查看历史输入对话**：输入框为空时，通过键盘上/下方向键可浏览已发送的会话，包括附件和文件引用。
* **添加上下文：**为会话添加上下文帮助工具更准确地理解开发者需求，可通过如下方式添加：

  + 方式一：在输入框中输入**@**符号，在弹出的项目文件搜索列表中选择所需文件，所选文件以标签形式显示在输入框上方（如@index.d.ts），问答时将自动读取所选文件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/8SEGXdGtSF-CwgM7BL_ITw/zh-cn_image_0000002811274626.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=D0103DD361148A035D88272BED69D316EACA38BFB0A1086F47642BD334366EB6)
  + 方式二：点击输入框中**＋**按钮，可以添加文件或图片（格式包括PNG、JPG、GIF、WEBP），问答时将自动读取附件内容。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/zMuib7ilSJ2I7ZCmaZjKCQ/zh-cn_image_0000002839474529.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=F994A57F84FD511FF26B2396AAEE6879541E5725A335AED3D272CEF04FB32083)
  + 方式三：在编辑器选中代码后右键，选择**DevEco Code > Quick Chat**（鸿蒙电脑版DevEco Code为**Add to** **DevEco Code**），问答时将自动定位和读取所选代码行。

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/01/v3/7HC2AcoMR9-Ms5VWWVYEKw/zh-cn_image_0000002792863266.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=0F81ABCA610D6054BE218FDDE2FFA7382D7945C1F5A39C7DD56893D7DEBCE856 "单击放大")

## 模型切换

点击底部输入框的模型名称下拉框，即可切换模型；在搜索框输入模型名称快速过滤模型；点击**Add model**配置更多模型，配置模型具体请参考[配置Models](ide-deveco-code-plugin-models.md)。鸿蒙电脑版DevEco Code不支持模型搜索功能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/nYlIVAwEQpOsSKqrQ065Pw/zh-cn_image_0000002811274680.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=19CCBC3F12D7815A76FE8C888110706B588A2852234356BBA12BCA953EFE264A)

## Agent模式切换

在底部输入框点击**Build**后的下拉框，可切换不同Agent模式。Agent模式介绍请参考[Agent模式](ide-deveco-code-agent.md)。

鸿蒙电脑版DevEco Code不支持Ask模式。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5d/v3/gmkdVzH8SDyd7Hb7IAqPVg/zh-cn_image_0000002811114698.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA664D2A8504C77956B59D149B4F2D1842C6E76AF14D83F3C0498FDDA942C1FB)

## 快捷命令

在底部输入框输入"**/**"，即可调用斜杠命令，通过键盘**上/下键**选择不同命令，点击**Enter**确认和点击**Esc**退出命令。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/RRsse_FGQUuQh-mFuGQ78g/zh-cn_image_0000002811114748.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF3ED1952D7E3052E86B2983ED8F10249668514436833FA1BE6AB49DA91509B4)
