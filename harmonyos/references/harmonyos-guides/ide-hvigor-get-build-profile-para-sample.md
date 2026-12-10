---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-hvigor-get-build-profile-para-sample
title: 实践说明
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 构建应用 > 定制构建 > 获取自定义编译参数 > 实践说明
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:51+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:6081daec94bddcfffd07de3c01608eadc40d7d9775fb825ee2c7e9bb6fda95b5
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/BT8_kKtOQumZ9ViHWXAfvw/zh-cn_image_0000002792863622.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F025DF9184709513F0D236D3340B4D30E5363942C4DC60D4151ADA175354FEA)

default模式下初始化的message为defaultMessage。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f7/v3/Qcg5wpH2QHmYOoV06ezUjw/zh-cn_image_0000002821743531.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0D01E0948523E9385DBAF726AA4B3B1F8F695EF7442B39D4E1BFB75D2D1F2A8)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/-UcVWXh7QgaXodzmLwvjsg/zh-cn_image_0000002821743529.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=34352A6CE492B1E701FBA4FC485A0BBB6AC2AE0A9FA24AAC9108A883F086726A)

通过切换不同的product，可以使用不同的自定义参数来初始化message。

切换product为mirror。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/2BKbajvhQH6ccuHys4IqCA/zh-cn_image_0000002821823527.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=ED7FF33D79D251549B4090FAF4E21DDCE95AEFD6343AE1B814049D4BE7EE06DF)

可以观察到初始化参数为mirrorMessage：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/27/v3/o_7FQtIuTsSSMB8FUvP4OA/zh-cn_image_0000002821823539.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=333C04F13FD31D2B83861A8B69EE1F682C9AEA0E2E89C61C9C9A9E219FE6E996)

点击不同的Button，message会变为对应的自定义参数：

**图1** 点击Button1  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/Ce1--b8lTzmJMGajyexyTg/zh-cn_image_0000002793023594.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=65BE99DF2B7BC95D9C0999994CC82A66BF022A3071530A50E7FAF39C0231C67B)

**图2** 点击Button2  
![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/Ril-NMQnTBmXsnr3iuCMxQ/zh-cn_image_0000002792863618.png?HW-CC-KV=V1&HW-CC-Date=20261210T084751Z&HW-CC-Expire=31536000000&HW-CC-Sign=6C41247FFC50192C29C1669FA0A204A9E73FBCEC76729BB6BB813558BA668D96)
