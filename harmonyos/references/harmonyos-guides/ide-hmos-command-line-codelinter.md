---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hmos-command-line-codelinter
title: 代码检查工具（codelinter）
breadcrumb: 指南 > DevEco Studio（鸿蒙电脑版） > 命令行工具 > 代码检查工具（codelinter）
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:39+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:a086ccecc750a7870c0a60235e91dd6cc5be02a86620c4785003f0446c27c178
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

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/stDbPdn4RluLk9-wdtNQug/zh-cn_image_0000002798751018.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C7FF7CAA4990CEFDBB4E8ABAC4D91B60CE9848631305A22FBC137A9F06CEBB9 "单击放大")
     2. 执行如下命令，指定codelinter检查所使用的code-linter.json5规则配置文件，并进行代码检查。

        ```screen
        codelinter -c filepath // 指定执行检查的规则配置文件位置
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/ZuZtwz94SaydzRJnorINjw/zh-cn_image_0000002827190941.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BDCEFECFB58B74C5F73CAFC91A714F0D4965F55EF58AC990AC25DEFD4A0C4CA "单击放大")
     3. 执行如下命令，对指定工程将根据指定的规则配置文件执行codelinter检查，并对部分支持修复的告警信息进行自动修复。

        ```screen
        codelinter -c filepath --fix // 对工程中的告警进行修复
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/N0OQTEFdSuS_69g9II0Lmg/zh-cn_image_0000002827030985.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=41BD727B3DAE9083E453F8BA6E3DD472FC7007AAFB96D0A9219C6DCB0CB804F1 "单击放大")
   * 在非工程根目录下使用命令行工具：
     1. 执行如下命令，指定需要进行检查的工程目录或文件路径。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```screen
        codelinter dir [filepath] [dir1] // 指定执行检查的工程目录或文件路径。支持同时配置多个文件/文件夹路径。 filepath为待检查的文件所在位置，dir、dir1指定待检查的工程目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/tkznLhdMSx-_sDcpjydWew/zh-cn_image_0000002798591098.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A5D520F70E50357F2FA815ABA79CEF54479D2468957F592876E020FC1ACB768 "单击放大")
     2. 在指定的工程目录下，根据指定的codelinter规则配置文件进行代码检查。

        ```screen
        codelinter -c filepath dir // filepath为指定的规则配置文件所在位置，dir指定执行检查的工程根目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/DDdBJRGRQ964LKMRTK5axg/zh-cn_image_0000002798591096.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=2B8D4ABCA18D9AA5C3309BCA7A99E8679A2196F0D0E1F3E84EE3CF045BBF24CA "单击放大")
     3. 执行如下命令，对指定工程重新执行codelinter检查，并对部分支持修复的告警进行自动修复。

        ```screen
        codelinter -c filepath dir --fix // 对指定工程中的告警进行修复。支持配置同时多个工程路径
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/39/v3/i9RDaMX8QNm0PGQQ9CgssQ/zh-cn_image_0000002827030989.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=E0509661BD43BE683F97F29C44190CD32A30F26E20CB9C811AE649DB555FF3FD "单击放大")
2. 如需指定检查结果输出格式（以json格式为例），执行如下指令。检查结果将在命令行窗口展示。

   ```screen
   codelinter [dir] -f json  //[dir]为待检查的工程根目录
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/nEi_IU6ySuihSrL2QxkeBw/zh-cn_image_0000002798751016.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DEC23F167CFD591C587202CE277724E78347F376FBCD78365BE83C63E97487D "单击放大")
3. 执行如下指令，指定代码检查输出格式及结果保存位置。检查结果不在命令行窗口打印，可在指定的文件存放路径下查看。

   ```screen
   codelinter [dir] -f json -o filepath2     // [dir]为待检查的工程根目录，filepath2为指定存放代码检查结果的文件路径
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0b/v3/-JA9iJtdQESbODD_62UGSw/zh-cn_image_0000002827190945.png?HW-CC-KV=V1&HW-CC-Date=20261209T043938Z&HW-CC-Expire=31536000000&HW-CC-Sign=547FDE9706F62231A80515B58DBBBC0CC3BD9C0CE79AFAD8FC5C7DB24E61B98C "单击放大")
