---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-command-line-codelinter
title: ArkTS/TS代码检查工具（codelinter）
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 命令行工具 > ArkTS/TS代码检查工具（codelinter）
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:43+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:0269dec3f373a31fd849ca4c8276bc0506b75f66bea109b5b08ccfd01aa9ae19
---

codelinter同时支持使用命令行执行代码检查与修复，可将codelinter工具集成到门禁或持续集成环境中。

codelinter命令行格式为：

```bash
codelinter [options] [dir]
```

options：可选配置，请参考[表1](ide-command-line-codelinter.md#table25697717185)。

dir：待检查的工程根目录；为可选参数，如不指定，默认为当前上下文目录。

**表1** codelinter命令行配置

| 指令 | 说明 |
| --- | --- |
| --config/-c *<filepath>* | 指定执行codelinter检查的规则配置文件，*<filepath>*指定执行检查的规则配置文件位置。 |
| --fix | 设置codelinter检查同时执行QuickFix。 |
| --format/-f | 设置检查结果的输出格式。目前支持default/json/xml/html四种格式；不指定时，默认是default格式（文本格式）。 |
| --output/-o *<filepath>* | 指定检查结果保存位置，且命令行窗口不展示检查结果。*<filepath>*指定存放代码检查结果的文件路径，支持使用相对/绝对路径。不使用--output指令时，检查结果默认会显示在命令行窗口中。 |
| --version/-v | 查看codelinter版本。 |
| --product/-p *<productName>* | 指定当前生效的product。 <productName> 为生效的product名称。 |
| --incremental/-i | 对Git工程中的增量文件（包含新增/修改/重命名的文件）执行codelinter检查。 |
| --language/-l <language> | 设置codelinter语言为cn或en。默认为en。 |
| --help/-h | 查询codelinter命令行帮助。 |
| --exit-on/-e <levels> | 指定哪些告警级别需要返回非零退出码，告警级别包括：error、warn和suggestion。若需要指定多个告警级别，级别间需要用英文逗号分开。  退出码的计算方式为：用一个3位的二进制数从高到低分别表示error、warn、suggestion告警级别。若在命令行中配置告警级别，并且代码检查结果中也包含该告警级别，则该二进制值为1，否则均为0。将二进制数转换为十进制数，则是退出码。  例如：   * 命令配置为--exit-on error，代码检查结果包括error、warn、suggestion三类告警，则退出码的二进制数为100，十进制数为4。 * 命令配置为--exit-on error，代码检查结果包括warn、suggestion两类告警，则退出码的二进制数为000，十进制数为0。 |

1. 进行codelinter代码检查与修复。若您的工程存在多个product，请使用--product/-p指令，指定生效的product和执行检查的工程根目录。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/ctgyrwWlTF2Oi2zINw_hNQ/zh-cn_image_0000002821823877.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=FF9CDAE1B2E6ED4237C40EF2289AF7A5E27B801BA699277EBBB46AF4BBB1C424)
   * 在工程根目录下使用命令行工具：
     1. 直接执行 **codelinter** 指令。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```bash
        codelinter // 进行codelinter检查
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/_0gu0VV7T928hSgcPceJBg/zh-cn_image_0000002793023930.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=653B0003FE41BA981AEDBC11CCD7461302AA9F30D177BA9A7B05C144F277DEAE "单击放大")
     2. 执行如下命令，指定codelinter检查所使用的code-linter.json5规则配置文件，并进行代码检查。

        ```bash
        codelinter -c filepath // 指定执行检查的规则配置文件位置
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/PxAwtNSDRByHxU-0fbWbng/zh-cn_image_0000002793023928.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=1520B9F9D36E7092678F9DA104C49CD73E38D008D1ACC7E718C0469E6FD3C0F7 "单击放大")
     3. 执行如下命令，对指定工程将根据指定的规则配置文件执行codelinter检查，并对部分支持修复的告警信息进行自动修复。

        ```bash
        codelinter -c filepath --fix // 对工程中的告警进行修复
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/wZ2bvK0gTaalrP1mLQQgYg/zh-cn_image_0000002793023926.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=059B1E34C3D7652F0526F9F517471B53F1A1730858E9A653C483000F397C341C)
   * 在非工程根目录下使用命令行工具：
     1. 执行如下命令，指定需要进行检查的工程目录或文件路径。此时根据默认codelinter检查规则，对该工程中的TS/ArkTS文件进行代码检查。默认的规则清单可在检查完成后，根据命令行提示，查看相应位置的code-linter.json5文件。

        ```bash
        codelinter dir [filepath] [dir1] // 指定执行检查的工程目录或文件路径。支持同时配置多个文件/文件夹路径。 filepath为待检查的文件所在位置，dir、dir1指定待检查的工程目录
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/OUpf74v7SOOPSgfBCk7wYA/zh-cn_image_0000002821823881.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=742B8FF426A595D5EDB0E0269F714D30CFCB2C1F5D4DCC12894E6EBF466F7F47 "单击放大")
     2. 在指定的工程目录下，根据指定的codelinter规则配置文件进行代码检查。

        ```bash
        codelinter -c filepath dir // filepath为指定的规则配置文件所在位置，dir指定执行检查的工程根目录
        ```
     3. 执行如下命令，对指定工程重新执行codelinter检查，并对部分支持修复的告警进行自动修复。

        ```bash
        codelinter -c filepath dir --fix // 对指定工程中的告警进行修复。支持配置同时多个工程路径
        ```

        ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/45/v3/Qv7yDSxtTo-zpro10limzA/zh-cn_image_0000002821823879.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=AB7D358E12663B28359D55F5268C619584CAC8E5CA20809FBA5B1D73FB844AD7 "单击放大")
2. 如需指定检查结果输出格式（以json格式为例），执行如下指令。检查结果将在命令行窗口展示。

   ```bash
   codelinter [dir] -f json  //[dir]为待检查的工程根目录
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/FrFOEB3bT16dhmIKWqyzGw/zh-cn_image_0000002793023932.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=785EECB50B854F8D5CFBEA1574A40ACC3EED2BE19D6E21EA66C92CC91B408B95)
3. 执行如下指令，指定代码检查输出格式及结果保存位置。此时将不在命令行窗口中打印检查结果，可在指定的文件存放路径下查看。

   ```bash
   codelinter [dir] -f json -o filepath2     // [dir]为待检查的工程根目录，filepath2为指定存放代码检查结果的文件路径
   ```

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/ZG-7XcW9S7KY6Vbj9zWm0A/zh-cn_image_0000002792863976.png?HW-CC-KV=V1&HW-CC-Date=20261230T011643Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEA1B96FCB5C6C9F3B466A95206326ED528CA21D1ABEFD873B9B572CCF507792)
