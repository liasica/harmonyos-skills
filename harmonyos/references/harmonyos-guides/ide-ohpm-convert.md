---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-convert
title: ohpm convert
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 命令行工具 > 三方依赖管理工具（ohpm） > 常用命令 > ohpm convert
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:55+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:69869ee7bd09116b38f5ff646956420085cb0bfb8452b40b3ac1c59640b03aa5
---

将npm三方库转换为ohpm三方库。因为语法差异，转换时仅对文件进行格式转换，不修改原npm包的代码逻辑。若HAR包在转换后出现代码不兼容的报错，开发者需修改原npm包的代码做适配。

## 命令格式

```screen
ohpm convert [[<@group>/]<pkg>[@<version> | @tag:<tag>]] --registry <string> [--publish]
ohpm convert <node_modules_path> [--publish]
```

**说明** 

* @group：三方库的命名空间，可选。
* pkg：三方库名称，必选。
* version：三方库的版本号，可选。
* tag：三方库的标签，标签会标记三方库的某个版本号，可选。

## 功能描述

将指定npm仓库中的某个包或者本地node\_modules目录下的包转换成满足ohpm格式要求的HAR包，并保存至当前工作目录，转换后的包将支持上传至ohpm-repo私仓或OpenHarmony三方库中心仓。

* ohpm convert @group/pkg@version --registry <npm仓库地址>

  下载指定仓库中的某个包及其所有依赖项，并且将该包及其依赖转换为满足ohpm格式要求的HAR包。
* ohpm convert <node\_modules\_path>

  转换本地node\_modules中的所有包为满足ohpm格式要求的HAR包，<node\_modules\_path>必须为npm执行install命令后生成的node\_modules目录。

  示例：

  ```screen
  ohpm convert ./xxxx/node_modules
  ```

**说明** 

ohpm convert命令仅保留npm包中package.json配置文件中的name、version、main、types、license、description、author、keywords、homepage、repository、artifactType、dependencies、devDependencies、dynamicDependencies、overrides、scripts、hooks，module、packageType、typesVersions、exports和jsnext:main字段，具体字段说明请参考[oh-package.json5 字段说明](ide-oh-package-json5.md)。

## Options

### registry

* 默认值：无
* 类型：URL

可以在convert命令后面配置 --registry <registry> 参数，指定仓库地址。如果指定了--registry，convert命令将从远程仓库地址下载指定的包及其依赖后，进行转换处理。如果没有指定--registry，convert命令将从本地node\_modules目录进行转换处理。

### publish

* 默认值：false
* 类型：boolean

可以在 convert命令后面配置 --publish 参数 ，若指定该参数，执行convert命令前请确认.ohpmrc推包相关配置无误，当所有包转换完成后将根据.ohpmrc中的配置依次进行推包。

### log\_level

* 默认值：无
* 类型：string

从ohpm 6.0.2.636版本开始，可以在convert命令后配置--log\_level <string>参数，指定执行当前命令的日志级别（info、debug、warn、error），如果未指定该值则日志级别为.ohpmrc中配置的log\_level的级别。

### debug

* 默认值：false
* 类型：boolean

从ohpm 6.0.2.636版本开始，可以在命令后配置--debug参数，指定执行当前命令的日志级别为debug，该配置仅在当前命令行生效，不修改.ohpmrc中的日志级别，如果未指定该值则日志级别为.ohpmrc中配置的log\_level的级别。

## 示例

**转换远程npm三方库中的包**

转换npm三方库中的axios包，执行以下命令：

```screen
ohpm convert axios --registry https://registry.npmjs.org/
```

结果示例：

```screen
PS C:\Users\xxxxx\Desktop> ohpm convert axios --registry https://registry.npmjs.org
...
ohpm INFO: > start convert package: asynckit@0.4.0
ohpm INFO: > start convert package: axios@1.6.8
ohpm INFO: > start convert package: combined-stream@1.0.8
...
ohpm INFO: A total of 9 packets are converted successfully.
ohpm INFO: Converted packages are saved to the "C:\Users\xxxxx\Desktop\convert_1712127991590" directory.
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/W0JNtuUYSC2TTglAWHwKzA/zh-cn_image_0000002821823867.png?HW-CC-KV=V1&HW-CC-Date=20261210T084755Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB979A2ACE175FFA359CB47CA26E3A03C2BE6CB18D28C36528E7F04130F28C79 "单击放大")

**转换本地node\_modules目录中的包**

执行npm install uuid后，转换本地node\_modules目录中的包，执行以下命令：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/riXynaCuSzq4457pnj_xFg/zh-cn_image_0000002793023918.png?HW-CC-KV=V1&HW-CC-Date=20261210T084755Z&HW-CC-Expire=31536000000&HW-CC-Sign=63CA8F823AA26C5BC6D6BAACAAF36AF489D9436D12579B3E9A0C5847E3AC1EE7)

```screen
ohpm convert C:\Users\xxxxx\Desktop\uuidInstallDir\node_modules
```

结果示例：

```screen
PS C:\Users\xxxxx\Desktop> ohpm convert C:\Users\xxxxx\Desktop\uuidInstallDir\node_modules
ohpm INFO: > start convert package: uuid
...
ohpm INFO: A total of 1 package(s) are converted successfully.
ohpm INFO: Converted packages are saved to the "C:\Users\xxxxx\Desktop\convert_1712128912583" directory.
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/31/v3/H8W3gYo-SmWGmjsPC3UJeQ/zh-cn_image_0000002793023916.png?HW-CC-KV=V1&HW-CC-Date=20261210T084755Z&HW-CC-Expire=31536000000&HW-CC-Sign=60C05E59F6C6005B106DCAE971C1BF21E1A93E7639688083299ECCB945FB81D6)
