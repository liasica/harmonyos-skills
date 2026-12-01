---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-hmos-faq
title: 鸿蒙电脑版DevEco Code常见问题
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > DevEco Code TUI常见问题 > 鸿蒙电脑版DevEco Code常见问题
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:42+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4d3ce141437156cb0bc5f2ed78368e3a2cffbdc840d33ed6ddf5ac176d434e5b
---

## 在鸿蒙电脑版DevEco Code执行命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/MXkcYd4jSuCH2zLy0IQCgQ/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0D51C278E5FA67A8D63EFB06B139208F1479A0C3F8F5CF84E31D3F8426234C1)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c7/v3/DRIwBz6ISNSRMgM2klrzsQ/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=8B1B8B3CF010436BBF5C14FB5AC95D4E1413CCE467F02ECDC90D74B18139C7A5)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/GhVQFdtCTYi6HASbV64K3w/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=34F076CC7D40EE8BBC02B8DEEEB050285A1F05398003672690B6253068D93DD7)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“无法运行来自非应用市场的扩展程序”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示“无法运行来自非应用市场的扩展程序”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/3LQnQz4rQ2S-RYLgkyhLPA/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=42B89F4F3420175F293911B0C5B0BD226DF7D2EDA3FA29ECD319F8BB6BA3693E)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全**，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/Ud76Lny7S0axii2k75oaNQ/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=71F8AEC3B6F6E014856EBA39D185AAAE58EEBBF9CB953E7E17BFED85E8C97307)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“由于网络问题，DevEco Code安装失败，请调整网络后再次尝试”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/HEf0XAU4SyC4h3v9rHkj_A/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=2814DF5D4D66B2B9B45684341BF70DB5CA45F8BD184A40D71ED9F8BD608AC84D)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/_IN0Tq6UQLmKaEftOqxivw/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DF929FB44EC71DA812D5833CCCCB41FAD5B944516C9F502BB37D500FE0D7A34)
* 卸载：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/78/v3/O3EN1BWjTCSx_LxkZc_Cqw/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA3084E3AAF5B6630E2C4773561E8A9EEAE64A868909E6E467471D781F492C8B)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/2dKrpWuUR7WdtZDuyyWe1A/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD7969F6BAEC259BD01DE22A3FFA555AF4D0041F9E8C23D7EC9D0AE5A28280C4 "点击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/1XbdHD7zRfy38Bp_o59eww/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261201T092141Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE75409B69F19ADF5240FA2382742211E7A75A612F5900C2A9EDB39F70E81DED "点击放大")
