---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-hmos-faq
title: 鸿蒙电脑版DevEco Code常见问题
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > DevEco Code TUI常见问题 > 鸿蒙电脑版DevEco Code常见问题
category: harmonyos-guides
scraped_at: 2026-12-23T08:16:01+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:2837eed88124ee3970c8b3777c49d747081334fee1a9d1e807a2221e4bcc5b3d
---

## 在鸿蒙电脑版DevEco Code执行命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/89/v3/Hkk6A1XLRs23T0PXHF9wRg/zh-cn_image_0000002810591714.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=448E6FE5A084E8B82F658D43C3559E0CFB2F725E8C8BE148E3086BC208BD4FE3)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/ou2l4UcZR1qEO2FRxDJEsg/zh-cn_image_0000002838711653.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB91F951A0B36BEF9F995766565AA6F67A72E3C5440E3B40BD9C7694E6421D13)

**可能原因**

在鸿蒙电脑终端Shell和DevEco Studio中使用DevEco Code时，登录信息独立存放。

当终端Shell和DevEco Studio交叉使用DevEco Code时，在一个平台登录，需先清除另一个平台的登录信息。

**解决措施**

1. 在终端中执行以下命令清除登录信息。

   ```screen
   deveco auth reset
   ```
2. 打开环境变量配置文件。

   ```screen
   vim ~/.zshrc
   ```
3. 添加XDG\_CONFIG\_HOME环境变量，使鸿蒙电脑终端Shell和DevEco Studio中的DevEco Code的登录信息存放到同一个位置。

   ```shell
   export XDG_CONFIG_HOME=~/.config    # ~/.config用户可自定义为其它路径
   ```

## 在鸿蒙电脑执行npm install -g @deveco/deveco-code@stable命令报错

**问题现象**

在鸿蒙电脑上执行npm install -g @deveco/deveco-code@stable命令安装DevEco Code时，有报错提示。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/GzcjtmQNT82UEWB-xcXHDA/zh-cn_image_0000002838711655.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=3D0BC29E54089BB4B89E9D69F3A6585464F4187BBA76F652F3394ABB75FF9FA7)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“无法运行来自非应用市场的扩展程序”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示“无法运行来自非应用市场的扩展程序”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ec/v3/C8bR0OmWQVmVtiF71UaQqg/zh-cn_image_0000002838591631.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF7F11B8E74F3795B3803BBDE8FA41B2C5AA9141A76AAC57D2794E361AB619F1)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全**，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7d/v3/dOVFZ5srQGuqM2TKf2Ai1w/zh-cn_image_0000002810591718.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=421241D6F7B00EFFA633F1F39A92C63ED1FE2C22C4ED376ED89971E93F50FBB0)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“由于网络问题，DevEco Code安装失败，请调整网络后再次尝试”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/ZTZVN03ZT1aDGh7lmyYv2A/zh-cn_image_0000002838711649.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE237401F4513C55827A622C1081B0FDCF9E8B22434C3D3D2925AE23CB043070)

**可能原因**

原因一：安装时，使用npm官方源或淘宝镜像源外的其他镜像源，导致安装失败。

原因二：安装时使用npm官方源，由于国内网络访问npm官方仓库速度较慢，导致安装失败。

**解决措施**

方式一：安装时使用淘宝镜像源，提升访问npm仓库速度。

```screen
npm install -g @deveco/deveco-code --registry=https://registry.npmmirror.com
```

方式二：将全局替换为淘宝镜像后，再执行安装命令，提升访问npm仓库速度。

```screen
npm config set registry https://registry.npmmirror.com
npm install -g @deveco/deveco-code
```

## 在鸿蒙电脑DevEco Studio中升级或卸载DevEco Code失败

**问题现象**

在鸿蒙电脑DevEco Studio中升级或卸载DevEco Code失败，显示method为unknown。

* 升级：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/BNm1GxupQH6r6Vcvc1Uf4g/zh-cn_image_0000002810431720.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=661CF6F5FD172FE66D70FB86F15D90CB415A54CC4CF4EB04E6684811EE9BDEDC)
* 卸载：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/iBtUDV_ySfW7oCLhmHUPWA/zh-cn_image_0000002838711647.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCA2B8A601DECCD3B97D81304CFE3E7DFC60A5D0881EFE49AF78C859116246C9)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/1NPCpetuQ2ax64L058annw/zh-cn_image_0000002810591722.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5E25154F4AF00C1E14BD3DC6DBA7C7E3D160E38B4B9C74DE3E38081CD86591A "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/vph3gZTNSbiho8n1OvLnbg/zh-cn_image_0000002810591720.png?HW-CC-KV=V1&HW-CC-Date=20261223T001600Z&HW-CC-Expire=31536000000&HW-CC-Sign=2832076A31B344503E406C60771E742A37D043DC0615E0C73A261B7CADD4A33B "单击放大")
