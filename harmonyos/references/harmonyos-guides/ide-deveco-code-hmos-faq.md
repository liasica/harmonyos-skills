---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-deveco-code-hmos-faq
title: 鸿蒙电脑版DevEco Code常见问题
breadcrumb: 指南 > DevEco Code > DevEco Code TUI > DevEco Code TUI常见问题 > 鸿蒙电脑版DevEco Code常见问题
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:56+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:1bac587dc3fb33f01e6256fa7ebcf9ffdfeef915dfd2f79c5c53d2b06b9af2c3
---

## 在鸿蒙电脑版DevEco Code执行命令时，提示“Permission denied：node”

**问题现象**

执行安装命令或检验环境搭建等命令时，提示没有node权限。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/41/v3/VefKupU6TvaxLR4Pj35Rgw/zh-cn_image_0000002821822629.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=99EEA5E295FD1B5118CD40658654F16318BDB4BC8A9246C3EA9631CCB598D284)

**可能原因**

配置环境变量时，未使用命令行解压命令行工具commandline-tools-harmonyos-xxx.tar.gz，而是直接鼠标右键解压，导致压缩包中的文件执行权限和软链接丢失，Node.js环境变量添加失败。

**解决措施**

在终端中执行以下命令，对命令行工具解压。更多请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

```shell
tar -zxvf commandline-tools-harmonyos-xxx.tar.gz
```

## 启动鸿蒙电脑版DevEco Code时，提示"Local credentials are corrupted"

**问题现象**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/DUNJdCSeR9-bwUf8-W7mjQ/zh-cn_image_0000002821822625.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=191AC4EA3EDD7FA4CD401D86330FF3A64C45977C4BF83761E76B1F21680396B9)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c3/v3/m4IIzcrVTf-zWdiBlgQKBw/zh-cn_image_0000002821742627.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=DCAE5184ED63ED2F2CFAD8CF1DE8AFCFA115A2F11420EED05A2827A115549E04)

**可能原因**

鸿蒙电脑版DevEco Code只发布了尝鲜版，未发布稳定版。

**解决措施**

通过npm install -g @deveco/deveco-code命令安装尝鲜版。

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“无法运行来自非应用市场的扩展程序”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，弹窗提示“无法运行来自非应用市场的扩展程序”。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/90/v3/X-AqjEXERbOy-Wth_ovKkQ/zh-cn_image_0000002793022688.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBE5C8541DB1E314A6CEC46DAABA5E7421CA2CF063B65C69739BFE471A4E5413)

**可能原因**

鸿蒙电脑的安全策略与防护机制，导致无法直接运行非应用市场的扩展程序。

**解决措施**

点击弹窗中的**去设置 >** **隐私和安全**，开启**运行来自非应用市场的扩展程序**后，重新安装DevEco Code。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/NJHeJfd0Qd2FPHgo9IZxcg/zh-cn_image_0000002821742631.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DB6CE007C0B99D7AD0F413C26AC9F58205D4E58C7A8E5654CB165AA3382AF96)

## 在鸿蒙电脑DevEco Studio中安装DevEco Code时，提示“由于网络问题，DevEco Code安装失败，请调整网络后再次尝试”

**问题现象**

在鸿蒙电脑DevEco Studio中安装DevEco Code时，报安装失败。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/76/v3/E-xiJHMvTay_GNnTjAo81g/zh-cn_image_0000002792862714.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=234D061C60343ECC1A6AFD451C3671AF0BF88D097FBF8EDAE8E27B1AC836B487)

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

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9a/v3/7h8CuGX1R5-Ux98rkHxZiw/zh-cn_image_0000002793022684.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=6955CB79C5C93FF7246EDE4992299B16B9C7466BC63F5D8ED4CF6C176B5F4BE9)
* 卸载：

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/0tNyef4YTQC5PVE6IL7CTw/zh-cn_image_0000002792862718.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=14EA8DC61E0F1B6492094BC4B3B38C00096518AB4FB7E992A582C9A1303AB101)

**可能原因**

使用其他来源（如DevNode-OH）的node，未使用DevEco Studio或Command Line Tools中自带的node。

**解决措施**

重新配置环境变量，具体请参考[搭建环境（鸿蒙电脑）](ide-deveco-code-install.md#section193914295163)。

## 在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证

**问题现象**

在鸿蒙电脑DevEco Code中，实名后依然无法通过实名制验证, 登录已经实名的账号后，界面依然进入到实名制界面。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/BCQSkda6TpiNR7ZQBTztCA/zh-cn_image_0000002792862720.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=750083B0A422193E623567E113FE347D118492245C745D96BDAB2207FC90A38B "单击放大")

**可能原因**

本地缓存的认证信息已经过期，需要重置刷新。

**解决措施**

在终端中输入deveco auth reset重置认证信息后，重新登录。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/17/v3/wepPagMNRdG-ybGWMvlU2Q/zh-cn_image_0000002793022690.png?HW-CC-KV=V1&HW-CC-Date=20261230T011656Z&HW-CC-Expire=31536000000&HW-CC-Sign=854EF6D81A0665475257CEA02B5AC3998EFABD9FEE67F7D97A3A53CDCA3AAF55 "单击放大")
