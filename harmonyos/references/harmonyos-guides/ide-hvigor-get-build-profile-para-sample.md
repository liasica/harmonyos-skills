---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-get-build-profile-para-sample
title: 实践说明
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 定制构建 > 获取自定义编译参数 > 实践说明
category: harmonyos-guides
scraped_at: 2026-12-30T09:16:40+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3cce47e84d3c36cb7c83d651da4b74ee34e61fcd4db685552c9280c92c7090da
---

示例：配置工程级和模块级的自定义参数并通过切换product来展示不同的message。

## 新建工程并创建一个har模块

在工程级build-profile.json5使用以下配置，是为了实现在所有模块中都可以使用到productMessage自定义参数。

通过切换不同的product从而使用到对应的productMessage值。

```json5
{
  "app": {
    "products": [
      {
        "name": "default",
        "signingConfig": "default",
        "compatibleSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            // 工程级自定义参数
            "buildProfileFields": {
              "productMessage": 'defaultMessage'
            }
          }
        }
      },
      {
        "name": "mirror",
        "signingConfig": "default",
        "compatibleSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            // 工程级自定义参数
            "buildProfileFields": {
              "productMessage": 'mirrorMessage'
            }
          }
        }
      },
      {
        "name": "product",
        "signingConfig": "default",
        "compatibleSdkVersion": "26.0.1",
        "runtimeOS": "HarmonyOS",
        "buildOption": {
          "arkOptions": {
            // 工程级自定义参数
            "buildProfileFields": {
              "productMessage": 'productMessage'
            }
          }
        }
      }
    ],
    "buildModeSet": [
      {
        "name": "debug",
      },
      {
        "name": "release"
      }
    ]
  },
  "modules": [
    {
      "name": "entry",
      "srcPath": "./entry",
      "targets": [
        {
          "name": "default",
          "applyToProducts": [
            // 关联到多个product
            "default",
            "product",
            "mirror"
          ]
        }
      ]
    },
    {
      "name": "har",
      "srcPath": "./har"
    }
  ]
}
```

在har模块的build-profile.json5使用以下配置。

```json5
{
  "apiType": "stageMode",
  "buildOption": {
    "arkOptions": {
      // har模块的自定义参数
      "buildProfileFields": {
        "targetMessage1": 'this is target buildProfileValue1',
        "targetMessage2": 'this is target buildProfileValue2'
      }
    }
  },
  "buildOptionSet": [
    {
      "name": "release",
      "arkOptions": {
        "obfuscation": {
          "ruleOptions": {
            "enable": true,
            "files": [
              "./obfuscation-rules.txt"
            ]
          },
          "consumerFiles": [
            "./consumer-rules.txt"
          ]
        }
      },
    },
  ],
  "targets": [
    {
      "name": "default"
    }
  ]
}
```

在har模块的MainPage.ets中添加以下代码。

```ts
import BuildProfile from "../../../../BuildProfile"

@Preview
@Component
export struct MainPage {
  // 默认赋值为工程级别BuildProfile自定义参数配置的productMessage
  @State message: string = BuildProfile.productMessage
  build() {
    Row() {
      Column() {
        Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Start, justifyContent: FlexAlign.SpaceAround }) {
          Button("Button 1").width("40%")
            .onClick(() => {
              // 点击展示自定义字段targetMessage1
              this.message = BuildProfile.targetMessage1;
            })
          Button("Button 2").width("40%")
            .onClick(() => {
              // 点击展示自定义字段targetMessage2
              this.message = BuildProfile.targetMessage2;
            })
        }.margin(20)
        .width(315)
        Flex({ direction: FlexDirection.Column, alignItems: ItemAlign.Start, justifyContent: FlexAlign.SpaceBetween }) {
          Text(this.message)
            .textAlign(TextAlign.Start)
            .fontSize(12)
            .border({ width: 1 })
            .padding(10)
            .width('100%')
        }.height(600).width(350).padding({ left: 35, right: 35})
      }
    }
  }
}
```

在hap的oh-package.json5中引用本地的har模块。

```json5
{
  "name": "entry",
  "version": "1.0.0",
  "description": "Please describe the basic information.",
  "main": "",
  "author": "",
  "license": "",
  "dependencies": {
    "har": "file:../har"
  }
}
```

在hap的Index.ets文件中引用该har包并且使用MainPage方法。

```ts
import { MainPage } from "har"

@Entry
@Component
struct Index {
  build() {
    Row() {
      MainPage()
    }
  }
}
```

## 执行预览或签名后推包到设备调试

选中har模块后点击以下按钮。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/xuGszXMET8uCVvErX8Isow/zh-cn_image_0000002792863622.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=D49F722B159F19CCECBCE67958AE2B665E51D6403EB2AAEE7096DAE4BDC4F387)

default模式下初始化的message为defaultMessage。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9/v3/SnCcXAmOSnOCkCEa5rCPAw/zh-cn_image_0000002821743531.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=8BB337B3A3325C357B272F1D01D87F81685641FEE23CD4A95DBB5C07B0857BA5)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/S-hn3irQQPSE4GAPraKzXg/zh-cn_image_0000002821743529.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=A760BE817E9EE9426A228FEFF2A44E5A61C79477A258B1DB4B6C4D0D4B77CE73)

通过切换不同的product，可以使用不同的自定义参数来初始化message。

切换product为mirror。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7/v3/TYRdb1xRQb2CUbm1iQplgw/zh-cn_image_0000002821823527.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=21B1E787D50F7FBAFCEFCE67AD2063C8CE09112E4841707452A4F68D47BAAE85)

可以观察到初始化参数为mirrorMessage：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/Z6GLYwMIRlWQKuHs4Q9bcQ/zh-cn_image_0000002821823539.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=0E7245D032B5B7CED5DF4FCB2B76A897AB7193B31C999F99B5DFA1529CD9B9D5)

点击不同的Button，message会变为对应的自定义参数：

**图1** 点击Button1  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/1cSSNRnrTYOnY7HdLYu5Cw/zh-cn_image_0000002793023594.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=6981259EB95CFA83D24E32A36AE80A4D280E2CC32A311D8DBA2F02E80F97BBEA)

**图2** 点击Button2  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/U3Ofs84vTSi4F1SVm3R-9g/zh-cn_image_0000002792863618.png?HW-CC-KV=V1&HW-CC-Date=20261230T011640Z&HW-CC-Expire=31536000000&HW-CC-Sign=CB3FB73911EE1F84A902BA4E5E69C601C8C7BD3348626312C3052CF42BBF7EF6)
