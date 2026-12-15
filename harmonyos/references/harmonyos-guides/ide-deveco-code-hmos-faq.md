---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-hmos-faq
title: 鸿蒙电脑版DevEco Code常见问题
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > DevEco Code TUI常见问题 > 鸿蒙电脑版DevEco Code常见问题
category: harmonyos-guides
scraped_at: 2026-12-15T22:59:08+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:eaa53143f9f88ac3f91e4c025e3ffd1d57d501c87f8ef4bac9838d6a6bd17ba3
---

## 在鸿蒙电脑版DevEco Code执行命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/Sfd3mb-7QF2Hs31-Hz3gmQ/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=CDF7F03A4D8113ED67B2ACD084315F5456C89480AD0988AC5DF0E98304227613)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/sYSlDhlqQvOlNPiLR-FgyQ/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=D5DAD8D13D17C27DF7CB0C1F99E448E47C6E3412D8A9BDA24D3042DB1AC5614E)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/Gu2J319ASkWDCjKGZVhBMw/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=771D982D017E624EFF66E925613E4FE23D6EB938CA4F2BD0ADD17F8D527DFB3F)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“无法运行来自非应用市场的扩展程序”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示“无法运行来自非应用市场的扩展程序”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/1yT1dauYTlq-u3fgzB2aHg/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=AED62C119B4E4CCFF348E0DA30AD07F2966FBBF940356C9DE36295DEBC2537E5)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全**，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/idmz_t2nQtCAroRLHqezvw/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=C2A30D5D155B8EC3CEAF5D5BD4C2EE33CD6661DAA2A1EE3ADC9386D3C928D0D3)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“由于网络问题，DevEco Code安装失败，请调整网络后再次尝试”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a7/v3/nYsQ3DShR4GtKZITu3Dr4w/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=36B4DD88ED34577C8FE5B7A657B612BDC40908212264A5156F97D52316CAE091)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/2xCZV9wyRi6VhpZpQKV8eg/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=844A52BDC76ACBDFB38CB44AFB3725C09A8ADB899A2C761DDF8DDD5AC3E88BCC)
* 卸载：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/eTUNOMw6TC6HJFXs5o4xPA/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=1035A24E882DBA711A3E4FE93A620D6DF1AC380D1581078FBA439F5D311B187D)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d2/v3/ZXvHNFRuT2ivGyZp0r5j4Q/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=A65903C8C09C0DC1D5A9DF159DF133EFEF2032FAA7108483F30AD5A6F4C64E7A "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/pr1K6vgRTSSm_vzvoOg0JQ/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261215T145908Z&HW-CC-Expire=31536000000&HW-CC-Sign=16A7534498339FDA66ACDD3F92B07FE8B0394A31BDFDEEE1DF39A14910E1F20A "单击放大")
