---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-hmos-faq
title: 鸿蒙电脑版DevEco Code常见问题
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > DevEco Code TUI常见问题 > 鸿蒙电脑版DevEco Code常见问题
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:40+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:287288ee8ab102238c5b51825d0da594e2bf489b0a60842390354865c31dd48a
---

## 在鸿蒙电脑版DevEco Code执行命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/tBFteFz9QlGLVJewKn9Gig/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=7FF2232C11D15F328A663DB24E3AEF42177BA87E73D7FE198F956AA00D95E636)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/gToKiLnySeCX5lmgdoQSpQ/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A9834C324933FAF832DE07FEADFB478AB3018956978AE9F7746F68D1EA93BB8)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dc/v3/JthyhVdFRHSTTj7I_aIpHQ/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=99B3D463090471F939AEBDCB8F73C7608A7B26F6CC85A5CD672ADCCB9AB87548)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“无法运行来自非应用市场的扩展程序”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示“无法运行来自非应用市场的扩展程序”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/3VLFD128Tq28Ycy8Lji0IA/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E1D580CB571424163B58FD86A4F03A5BA63FBC187E1C447E16BA0B2DF1C790F)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全**，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/fZ2gQ_sdRuKjJrRnnA1U8A/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=40C200934B2DF6648B05FF47C4815916D878DB505A68720E075E510CABA2ED97)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“由于网络问题，DevEco Code安装失败，请调整网络后再次尝试”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/taYQ0ymdQo-Twdb_ts4I2Q/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E468CC1334A7D9A1C03C510FDA6F60E3717AE5C69A129997E0B4B1D4AEA0EE4)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/TjWJQNxDQbGcLKYaG5GT3Q/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=287AE03ACF5E2940B62EB235B991DDAB23522954131D7DF754DA51475851F799)
* 卸载：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/WIpZUGinTR6XaVtKse_HbA/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=10EE6CCB7CD0FB505FBEC155745D5FD4429C40862E1E08CCEFDFD654AB80DBB7)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/51/v3/p0b0SNWpRian3Xl3FW6aDg/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=790F39631EC48EDAF2DD0677960C1EDA6A2C259CE440DB24A4C4C9101ECAB96E "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/13/v3/4toMdHO3RY2WfF_J5OWimw/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261209T043940Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6ED685E4452C1608BC3DC1C1114CAEBF873973BB35032210BDF7A63D61CBCAC "单击放大")
