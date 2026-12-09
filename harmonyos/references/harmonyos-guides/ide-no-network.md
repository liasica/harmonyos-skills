---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-no-network
title: 离线环境配置指导
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 离线环境配置指导
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:09+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:d4ba643d94761ef4fcde93de9cabbadec5ed05e16f0aa99cf22b44c0d0e39839
---

如果开发者所使用的电脑处于完全无网络的离线环境中，需要先在一台可访问网络的电脑上准备好以下文件，将这些文件拷贝到无网络电脑中。

## 安装hypium

工程模板的工程级oh-package.json5文件中默认配置了hypium依赖，因此需要安装hypium，如果配置了其他依赖，也可参考以下步骤安装。

在可访问网络的电脑上创建一个空文件夹（如命名为third\_library），在文件夹中创建一个oh-package.json5文件，配置hypium依赖，配置如下：

```screen
{
  "dependencies": {
    "@ohos/hypium": "1.0.18"
  }
}
```

[配置环境变量并打开命令行工具](ide-commandline-get.md#section17776863449)，执行ohpm install命令，会生成oh\_modules文件夹和oh-package-lock.json5文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/pLsgo08_T8GDtLkMjIYoHA/zh-cn_image_0000002821743869.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A54C45F9E6C46A75039F7DE492EE8B9720072B3E88D0120722C0B5ED665DB24)

将oh\_modules文件夹和oh-package-lock.json5文件拷贝到无网络电脑的工程根目录下。

**说明** 

有网环境和无网环境下使用的ohpm版本需保持一致，否则可能导致oh-package-lock.json5文件不生效。

## 安装三方库

通过如下两种方式使用三方库：

* 方式一：使用[ohpm-repo](ide-ohpm-repo.md)搭建私仓，将需要依赖的三方包发布至私仓中，并将[.ohpmrc文件](ide-ohpmrc.md#section11112159104)中的registry配置项的值替换为该私仓地址，以此从私仓中获取依赖。
* 方式二：在可访问网络的电脑上创建一个空文件夹（如命名为third\_library），在文件夹中创建一个oh-package.json5文件，设置三方包依赖，配置示例如下：

  ```screen
  {
    "dependencies": {
      "@ohos/hypium": "1.0.17",
      "@ohos/lottie": "^2.0.0" 
    }
  }
  ```

  打开命令行工具，执行ohpm install命令，会生成oh\_modules文件夹和oh-package-lock.json5文件。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/BlQyynY1QzKWcZOPSNEX8Q/zh-cn_image_0000002821823875.png?HW-CC-KV=V1&HW-CC-Date=20261209T043909Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0F45E8EB3D1658B223FD1D23E087219F3A4E2CC075F8E4C0FDECDD4C7DF0F28)

  将oh\_modules文件夹和oh-package-lock.json5文件拷贝到无网络电脑的工程根目录下。

  **注意** 

  使用方法二时，需要确保可访问网络的电脑与无网络电脑中ohpm版本是一致的，以避免因oh-package-lock.json5文件版本不匹配而导致oh-package-lock.json5文件失效的问题。

## 部署模拟器

请参考[离线部署模拟器](ide-emulator-no-network.md)。
