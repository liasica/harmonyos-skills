---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-hmos-faq
title: 鸿蒙电脑版DevEco Code常见问题
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > DevEco Code TUI常见问题 > 鸿蒙电脑版DevEco Code常见问题
category: harmonyos-guides
scraped_at: 2026-12-10T16:48:09+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1a952afa450e1f14bf755f2a1d7cc9c32ebc572f65f9e1d0df89de2c9f89b12a
---

## 在鸿蒙电脑版DevEco Code执行命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/CUz0DcegTje3meFJjhpaQQ/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=2309CF64BCD6FF1AAB577A934CAED23D60E80CBE0C5C08CEA971D6E22D69087D)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/s3Vdb8m7RFWx0wyC9IkKqw/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=8AE7F578677F1AA87E34265D9448EF25F46FABA3507C2F3E37460EC7DD395ECA)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/95/v3/nkSU-1bXSNeX4j7ND1Tcrw/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=873CA776B19488D29F9620A4A1C57A7A35C73581C00FC830AA03F5F19C25B808)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“无法运行来自非应用市场的扩展程序”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示“无法运行来自非应用市场的扩展程序”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/ecasPmcwTf6o4DmDPXHo6Q/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=084C8DFE052C80A5E31FF8148C82146D1F0F6675CFA29106B7E60ACFF01D0F7B)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全**，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/7SiximXFTgOJc75ZeOQvLg/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=9DEC382CF001DECE3D2ACE2973B1758CDBF7099E993AEE4D2C0A6AAEBA9A5964)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“由于网络问题，DevEco Code安装失败，请调整网络后再次尝试”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/WePmHQJQR0WN_V7q6b1_-A/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB55D75CF3A809AE20F6EFFEB61C8732046BC22960ACE6C791BFA7E967126E3E)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/35/v3/rorUwPQGQVerowN4uC5sGA/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=F73F21B1814AD8B289CBE414246C29B3A4B78DE3742A512BF020C5A44E7F3DD0)
* 卸载：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/dSyFw6_RQTWd-nderN5lqA/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=4663F77C188D80296AFD3A580804D0FDEC0297431DF93FD6824BB47A401A0756)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2e/v3/IKoDvHWUSeO5cc96hBmFXw/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=7958670C09389EE12360A3929AA3DC435F18BC0AD2EF780FED33ABA5FDCE9E46 "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/CbjGoo1OQfajXEd7QExEfA/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261210T084809Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE3AFE9B2EFEB3A8C24D4B9884E20F6409B0F531E6DE9D9D59CEA0A89299B579 "单击放大")
