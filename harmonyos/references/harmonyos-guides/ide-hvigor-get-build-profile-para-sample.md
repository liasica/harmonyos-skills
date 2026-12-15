---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-get-build-profile-para-sample
title: 实践说明
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 定制构建 > 获取自定义编译参数 > 实践说明
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:50+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:dfb33dd90c5a85f966b7bc67933205ed6fb2da56e02539bd3dfbb418244dee8c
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/nO-htDu8Shqc7cNQ08NPUg/zh-cn_image_0000002792863622.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=D54B4B6AD5F45BE91DC16F83AA67A4C0267A15D24A3852D4A96E327880579D89)

default模式下初始化的message为defaultMessage。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/ipWF3o4NSx-x99YD7uLphg/zh-cn_image_0000002821743531.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB4AF4FD4AA58B3EFD2107D5CED1C510D66E4E537AA17B7ED8E24975186260A7)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/tmyaLG70T9yd-DDPdWnuDA/zh-cn_image_0000002821743529.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D8E97B4C17035C4116DCAF34A2CEB228FC9BA18B3E2A2047C3B1C1143229B9)

通过切换不同的product，可以使用不同的自定义参数来初始化message。

切换product为mirror。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b/v3/cXLah8b_RluJYqrNlpO05A/zh-cn_image_0000002821823527.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A602BB8A7E7805C7EA05784FEDE0F69E61F17AE9AB99FF49B2DE1BDC17A95AF)

可以观察到初始化参数为mirrorMessage：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f0/v3/c5aNeS_RQVeBQndklLWeEA/zh-cn_image_0000002821823539.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=656AAF319F8EFA86EF53A396BBBF4B5E7A907AC09CCE8D6AA8E357F76CF24DA9)

点击不同的Button，message会变为对应的自定义参数：

**图1** 点击Button1  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f3/v3/ZtNdVk3gSpqPBZhcGlLJYA/zh-cn_image_0000002793023594.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=525704D03AC5E5E4496AC37FC3C06EA266299D792B1D8996E651197CE0510F27)

**图2** 点击Button2  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/56/v3/XWC6Q5FRS7S7_F6Jt0w_Zg/zh-cn_image_0000002792863618.png?HW-CC-KV=V1&HW-CC-Date=20261215T145849Z&HW-CC-Expire=31536000000&HW-CC-Sign=0BA9247016181F46411C25AF79C7A36B4C6B3EA27B50D643CFDCEE7F780B0D31)
