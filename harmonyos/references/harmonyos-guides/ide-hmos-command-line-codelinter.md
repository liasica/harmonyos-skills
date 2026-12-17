---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-command-line-codelinter
title: 代码检查工具（codelinter）
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 命令行工具 > 代码检查工具（codelinter）
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:50+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:65d0aeccc3682242fa5cc9001f62bbf09699027e0f849ff82a67332e8d417409
---

codelinter同时支持使用命令行执行代码检查与修复，可将codelinter工具集成到门禁或持续集成环境中。

执行命令前，需要先[配置环境变量](ide-hmos-commandline-get.md#section14891106103319)。

codelinter命令行格式为：

```screen
codelinter [options] [dir]
```

options：可选配置，请参考[codelinter命令行配置](ide-hmos-command-line-codelinter.md#table25697717185)。

dir：待检查的工程根目录；为可选参数，如不指定，默认为当前上下文目录。

**表1** codelinter命令行配置

| 指令 | 说明 |
| --- | --- |
| --config/-c *<configPath>* | 指定执行codelinter检查的规则配置文件，*<configPath>*指定执行检查的规则配置文件位置。 |
| --fix | 设置codelinter检查同时执行QuickFix。 |
| --format/-f <outputFormat> | 设置检查结果的输出格式。<outputFormat>：必须参数，指定输出格式，支持值：default（文本，默认）、json、xml、html。 |
| --output/-o *<reportFile>* | 指定检查结果保存位置，且命令行窗口不展示检查结果。*<reportFile>*指定存放代码检查结果的文件路径，支持使用相对/绝对路径。不使用--output指令时，检查结果默认会保存在命令行工具的result文件夹下。 |
| --version/-v | 查看codelinter版本。 |
| --product/-p *<productName>* | 当项目中存在多个product时，使用-p指定当前生效的product。 <productName> 为生效的product名称。 |
| --help/-h | 查询codelinter命令行帮助。 |

1. 进行codelinter代码检查与修复。若您的工程存在多个product，请使用--product/-p指令，指定生效的product和执行检查的工程根目录。
   * 在工程根目录下使用命令行工具：
     1. 直接执行 **codelinter** 指令。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```screen
        codelinter // 进行codelinter检查
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/59/v3/za65sQt8T-qiUsKmAz7D7Q/zh-cn_image_0000002810166990.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=5BF133A66444A361DC2F8C106058A5BD58B442D86C19F5E7611B9C726A69A95F "单击放大")
     2. 执行如下命令，指定codelinter检查所使用的code-linter.json5规则配置文件，并进行代码检查。

        ```screen
        codelinter -c filepath // 指定执行检查的规则配置文件位置
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/0lR_cO3FTF2H_BNh_6gQlA/zh-cn_image_0000002810326974.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=73F0C8C14AC381E31DA1E65EF675F7BE3F7A7B5CE7BFC1796D887C18F18E044B "单击放大")
     3. 执行如下命令，对指定工程将根据指定的规则配置文件执行codelinter检查，并对部分支持修复的告警信息进行自动修复。

        ```screen
        codelinter -c filepath --fix // 对工程中的告警进行修复
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fe/v3/ZwvE-0JFT3qB_UhiNgLJLA/zh-cn_image_0000002838366907.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D0C85243CB693E2A8CE2C4767AC0AFB5D9371A6B2BA1A4A5BF6989950B5D751 "单击放大")
   * 在非工程根目录下使用命令行工具：
     1. 执行如下命令，指定需要进行检查的工程目录或文件路径。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```screen
        codelinter dir [filepath] [dir1] // 指定执行检查的工程目录或文件路径。支持同时配置多个文件/文件夹路径。 filepath为待检查的文件所在位置，dir、dir1指定待检查的工程目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/_x7k2ePJS4WWs7PdeYzjPw/zh-cn_image_0000002838446917.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAAE37B114DEDFC9AFF82FE1C1E21FD70BE700E1DDBDB335F174F4E1809DD3A5 "单击放大")
     2. 在指定的工程目录下，根据指定的codelinter规则配置文件进行代码检查。

        ```screen
        codelinter -c filepath dir // filepath为指定的规则配置文件所在位置，dir指定执行检查的工程根目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/IqQRxNnxTTeQ-ea5ts3DTQ/zh-cn_image_0000002810166988.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2E1D8960A2940414DBF8D404B2E464B480BF2C10DA7D9A436C2FDFB1B9CCA75 "单击放大")
     3. 执行如下命令，对指定工程重新执行codelinter检查，并对部分支持修复的告警进行自动修复。

        ```screen
        codelinter -c filepath dir --fix // 对指定工程中的告警进行修复。支持配置同时多个工程路径
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/5QWMYYdfSeqs1Nnb-JWvoA/zh-cn_image_0000002810326976.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F2367DA82A02642022597A916A09D8D32070F11A104DE36F26E9FA473DA734E "单击放大")
2. 如需指定检查结果输出格式（以json格式为例），执行如下指令。检查结果将在命令行窗口展示。

   ```screen
   codelinter [dir] -f json  //[dir]为待检查的工程根目录
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/_TZzBP8LSAGr1ngQm9EQSQ/zh-cn_image_0000002810166986.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCD75F0775AF9ADEF6718F00E69DE9016D44E9D8CAFCB542BE9F587C31C40351 "单击放大")
3. 执行如下指令，指定代码检查输出格式及结果保存位置。检查结果不在命令行窗口打印，可在指定的文件存放路径下查看。

   ```screen
   codelinter [dir] -f json -o filepath2     // [dir]为待检查的工程根目录，filepath2为指定存放代码检查结果的文件路径
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/RGft3z38T8yOQlXXn9h4Xg/zh-cn_image_0000002810326972.png?HW-CC-KV=V1&HW-CC-Date=20261217T232749Z&HW-CC-Expire=31536000000&HW-CC-Sign=03EF26438682A4D9AF4108A4FC794AC5CD4CC76ADF889EDEBD233283973375B9 "单击放大")
