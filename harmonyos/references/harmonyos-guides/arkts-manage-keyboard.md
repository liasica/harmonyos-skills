---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-manage-keyboard
title: 管理软键盘
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 使用文本 > 管理软键盘
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:46+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:3c3cc2f14246445bbd36b705b01c874b207ad749601e93621b512b970a2b18f3
---

软键盘是用户交互的重要途径，提供文本输入功能。本文介绍在使用系统输入框组件（[TextInput](../harmonyos-references/ts-basic-components-textinput.md)、[TextArea](../harmonyos-references/ts-basic-components-textarea.md)、[Search](../harmonyos-references/ts-basic-components-search.md)、[RichEditor](../harmonyos-references/ts-basic-components-richeditor.md)）时，如何控制软键盘的弹出和收起。

## 弹出软键盘

默认情况下，当焦点转移到输入框时，软键盘将自动弹出。

焦点转移到输入框的方法主要有：

1. 人机交互获得焦点，例如：单击、双击、长按输入框。
2. 通过代码设置焦点，例如：使用[requestFocus](../harmonyos-references/arkts-apis-uicontext-focuscontroller.md#requestfocus12)方法或[defaultFocus](../harmonyos-references/ts-universal-attributes-focus.md#defaultfocus9)属性，将焦点转移到输入框。
3. 使用外接键盘的按键走焦，例如：Tab键、Shift+Tab键、方向键，按下后可以转移焦点。外接键盘时输入框获焦，不会弹出系统软键盘，会显示物理键盘悬浮栏。

软键盘分为系统软键盘和自定义键盘。输入框的[enableKeyboardOnFocus](../harmonyos-references/ts-basic-components-textarea.md#enablekeyboardonfocus10)属性会影响系统软键盘弹出。当enableKeyboardOnFocus属性设置为false时，只有通过点击、按键走焦才能弹出系统软键盘。enableKeyboardOnFocus属性对自定义键盘的弹出无影响。外接物理键盘会阻止弹出系统软键盘，对自定义键盘无影响。

### 人机交互获得焦点

以下示例展示了单击、双击和长按输入框时，软键盘弹出效果。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/Vqsw6UjPRJaH-m_FmNvVXw/zh-cn_image_0000002815577670.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=ACD2951DBEA9C008972C13A6BE95B0A6ACBA97E4C931CED8CAD3797671066B41)

### 通过代码请求焦点

可以通过代码控制将焦点转移到输入框，包括使用[defaultFocus](../harmonyos-references/ts-universal-attributes-focus.md#defaultfocus9)属性和[requestFocus](../harmonyos-references/arkts-apis-uicontext-focuscontroller.md#requestfocus12)方法。更多细节请参见[支持焦点处理](arkts-common-events-focus-event.md)。

以下示例展示了点击按钮时，焦点转移到输入框并弹出软键盘的方法。

```typescript
struct RequestFocusShowKeyboard {
  controller: TextInputController = new TextInputController();
  @State inputValue: string = '';

  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Button('输入框请求焦点').onClick(() => {
          this.getUIContext().getFocusController().requestFocus('textInput1')
        })
        TextInput({ controller: this.controller, text: this.inputValue })
          .id('textInput1')
      }
      .height('100%')
      .width('80%')
      .margin('10%')
      .justifyContent(FlexAlign.Center)
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/25/v3/5mnaJA-8Q0KYNyY5vENF4Q/zh-cn_image_0000002843857413.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E4FCF91DBDBE62190DE71C9FDE6B79D299833E2D0E7BB4FF6000169E4A7CC7A)

### 使用外接键盘的按键走焦

外接物理键盘时，按下物理键盘的Tab键、Shift+Tab键、方向键可以转移焦点。按键走焦到输入框时，显示物理键盘悬浮栏。更多细节请参见[支持焦点处理](arkts-common-events-focus-event.md#走焦规范)。

以下示例展示了外接键盘时，多次按下Tab键，焦点转移到TextInput并显示物理键盘悬浮栏的场景。当按下Tab键时，焦点在页面中的三个组件之间转移，可以从Text的蓝色边框或者TextInput中闪烁的光标观察到焦点转移。当TextInput获焦时，显示光标，同时显示物理键盘悬浮栏。

```typescript
struct TabKeyFocusShowKeyboard {
  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('Text.focusable(true)')
          .focusable(true)

        TextInput({ placeholder: 'TextInput' })

        TextInput({ placeholder: 'TextInput' })
      }
      .height('100%')
      .width('80%')
      .margin('10%')
      .justifyContent(FlexAlign.Center)
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/CLWKc6ygS3KPha9mUMkZDg/zh-cn_image_0000002843777431.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=05F2EE3F5703B92546E4D60373709A178E8AA23D37FC42494A1E00F1ED972F5F)

## 收起软键盘

当输入框获得焦点时，软键盘会弹出；然而，当输入框失焦时，软键盘不会自动收起，而是由下一个获得焦点的组件决定是否收起软键盘。如果该组件需要使用软键盘，软键盘将继续显示；如果该组件不需要软键盘，则软键盘将被收起。通常情况下，除输入框外的其他组件不需要软键盘。

收起软键盘的常见场景如下所示，下列场景都会将焦点转移到不需要软键盘的组件上并收起软键盘。

1. 用户主动点击软键盘的关闭按钮。
2. 用户正在拖拽文本。
3. 输入框接收到了侧滑手势。
4. 页面发生切换。
5. 通过输入框的[TextInputController](../harmonyos-references/ts-basic-components-textinput.md#textinputcontroller8)退出编辑态。
6. 焦点从输入框转移到另一个不需要软键盘的组件。

### 点击软键盘的关闭按钮

软键盘自带关闭按钮，用户点击该按钮时，软键盘将被收起。

以下示例展示了用户主动点击软键盘关闭按钮的场景。

```typescript
struct CloseButtonClickKeyboard {
  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Blank()
          .height(350)
        Flex({ direction: FlexDirection.Row }) {
          TextInput({ placeholder: 'TextInput' })
        }
        .width(250)
      }
      .height('100%')
      .width('90%')
      .padding('5%')
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c6/v3/vYUREXE0T7CxamBj-00VNA/zh-cn_image_0000002815737642.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A313554D902559132C248BC35133677FFB1858D2BCE4B3BDACE02F5CC91B663)

### 拖拽文本

用户主动拖拽输入框的文本，开始拖拽时，软键盘将收起。更多细节请参见[支持统一拖拽](arkts-common-events-drag-event.md)。

以下示例展示了用户主动拖拽文本时，软键盘被收起的场景。

```typescript
struct DragTextCloseKeyboard {
  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Blank()
          .height(350)
        Flex({ direction: FlexDirection.Row }) {
          TextInput({ text: '用户主动拖拽文本' })
            .selectAll(true)
            .defaultFocus(true)
        }
        .width(250)
      }
      .height('100%')
      .width('90%')
      .padding('5%')
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/82/v3/9Z9Covi-QDWtXgLCWNKUBw/zh-cn_image_0000002815577672.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=A892F0EADC5C36BDD6861FD8CB3C7F12784D3F7B48E5E9F8962AE9080CEF527C)

### 接收侧滑手势

下面的动图展示了“用户侧滑时软键盘收起”的场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/ow-g5wZETt25GXm-3vdTjA/zh-cn_image_0000002843857415.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=21E38B6762F0C1CF8AD6502507969EF557A32445AB5824A7AC53A763DBAA453B)

### 页面发生切换

以下示例展示了页面切换过程中，软键盘收起的场景。

页面跳转写法请参考[Navigation页面路由](arkts-navigation-jump.md)。

跳转前的页面

```typescript
struct PageChangeSource {
  // 创建一个导航控制器对象并传入Navigation
  pathStack: NavPathStack = new NavPathStack()

  build() {
    NavDestination() {
      Navigation(this.pathStack) {
        Column({ space: 30 }) {
          Blank().height(150)
          TextInput({ placeholder: 'TextInput' })
          Button('跳转到下一个页面')
            .onClick(() => {
              this.pathStack.pushPath({ name: 'pageChangeDestination' })
            })
        }
        .height('100%')
        .width('80%')
        .margin('10%')
      }
      .title('用Navigation实现页面跳转')
      .navDestination(pageChangeNavDestination)
    }
  }
}
```

跳转后的页面

```typescript
@Builder
export function pageChangeDestinationBuilder() {
  PageChangeDestination()
}

@Component
struct PageChangeDestination {
  pathStack: NavPathStack = new NavPathStack()
  // 跳转后的页面
  build() {
    NavDestination() {
      Column({ space: 20 }) {
        Text('跳转后的页面没有需要键盘的组件')
      }
      .width('100%')
      .height('100%')
      .justifyContent(FlexAlign.Center)
    }
    .onReady((context: NavDestinationContext) => {
      this.pathStack = context.pathStack
    })
  }
}
```

系统路由表配置

在跳转目标模块的配置文件module.json5添加路由表配置

```json5
{
  "module": {
    // ...
    "routerMap": "$profile:route_map",
    // ...
  }
}
```

在工程resources/base/profile中创建route\_map.json文件。添加如下配置信息。

```json5
// route_map.json
{
  "routerMap": [
    {
      "name": "pageChangeDestination",
      "pageSourceFile": "src/main/ets/pages/PageChangeDestination.ets",
      "buildFunction": "pageChangeDestinationBuilder"
    }
  ]
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/oe9jF41JQMmvc6TwU_Pl4Q/zh-cn_image_0000002843777433.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=344ECECF9950BEAE8607CE11B08B5CC55C56367D98E92FD472004B0ABEE8F2E3)

### 通过输入框的TextInputController退出编辑态

通过输入框的[TextInputController](../harmonyos-references/ts-basic-components-textinput.md#textinputcontroller8)调用[stopEditing](../harmonyos-references/ts-basic-components-textinput.md#stopediting10)方法后，软键盘会自动收起。

以下示例展示了如何通过[TextInputController](../harmonyos-references/ts-basic-components-textinput.md#textinputcontroller8)收起软键盘。

```typescript
struct TextInputControllerCloseKeyboard {
  controller: TextInputController = new TextInputController();
  @State inputValue: string = '';

  build() {
    NavDestination() {
    Column({ space: 30 }) {
      // 请将$r('app.string.close_keyboard')替换为实际资源文件，在本示例中该资源文件的value值为"close keyboard"
      Button($r('app.string.close_keyboard')).onClick(() => {
        this.controller.stopEditing()
      })
      TextInput({ controller: this.controller, text: this.inputValue })
    }
    .width('80%')
    .height('100%')
    .margin('10%')
    .justifyContent(FlexAlign.Center)
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2c/v3/IwpLa__USB6K0fF96gy0XQ/zh-cn_image_0000002815737644.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=2C154C0E68BAC2A5F0B6B1AED2238015EE9C06534E5B5804F1A3725B7B3E3E82)

### 焦点转移到不需要软键盘的组件

焦点转移到不需要软键盘的组件时，软键盘会自动收起。

代码控制焦点转移的方法，包括[requestFocus](../harmonyos-references/arkts-apis-uicontext-focuscontroller.md#requestfocus12)、[clearFocus](../harmonyos-references/arkts-apis-uicontext-focuscontroller.md#clearfocus12)。更多细节请参见[支持焦点处理](arkts-common-events-focus-event.md)。

与通过输入框的controller退出编辑态方法相比，焦点转移到不需要软键盘的组件方法的优势在于，页面包含多个输入框时，开发者无需为每个输入框设置controller、再通过controller收起软键盘。

以下示例展示了点击按钮时，调用[requestFocus](../harmonyos-references/ts-universal-attributes-focus.md#requestfocus9)方法，焦点从输入框转移到按钮上，软键盘收起的场景。

```typescript
struct RequestFocusCloseKeyBoard {
  controller: TextInputController = new TextInputController();
  @State inputValue: string = '';

  build() {
    NavDestination() {
    Column({ space: 20 }) {
      // 请将$r('app.string.button_get_focus')替换为实际资源文件，在本示例中该资源文件的value值为"按钮获得焦点"
      Button($r('app.string.button_get_focus')).onClick(() => {
        this.getUIContext().getFocusController().requestFocus('button')
      }).id('button')
      TextInput({ controller: this.controller, text: this.inputValue })
    }
    .justifyContent(FlexAlign.Center)
    .height('100%')
    .width('80%')
    .margin('10%')
  }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/33/v3/3FyVb5NWQXG8uICk4unZkQ/zh-cn_image_0000002815577674.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=5068B90A87F82EAFB103D349E9A2D3035E015186DC8C2C258C4E754706071B54)

以下示例展示了滚动容器在开始滚动时收起键盘的场景。[List](../harmonyos-references/ts-container-list.md)开始滚动时，调用[clearFocus](../harmonyos-references/arkts-apis-uicontext-focuscontroller.md#clearfocus12)方法清理焦点，焦点转移到页面根容器节点，页面根容器节点不需要软键盘，从而收起软键盘。

```typescript
struct ListScrollClearFocus {
  private arr: number[] = Array.from<number, number>(
    { length: 100 } as ArrayLike<number>,
    (_, i: number) => i + 1
  );

  build() {
    NavDestination() {
      Column() {
        List({ space: 20, initialIndex: 0 }) {
          ForEach(this.arr, (item: number, index?: number) => {
            ListItem() {
              Flex({ direction: FlexDirection.Row, alignItems: ItemAlign.Center }) {
                TextInput({ placeholder: 'TextInput ' + item })
              }
            }
          }, (item: string) => item)
        }
        .onScrollStart(() => {
          // List开始滚动时清理焦点，达成收起键盘的目的
          this.getUIContext().getFocusController().clearFocus()
        })
        .width('80%')
        .height('80%')
        .margin('10%')
      }
      .justifyContent(FlexAlign.Center)
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/RTA3bTjQTv6c6nzXqh3Xew/zh-cn_image_0000002843857417.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EEEAB275EE587CAF09D974AC2468B79D07D881D7DABB6509159F9FC6FE2DF61)

## 常见问题

在软键盘的实际应用中，开发者可能会遇到一些特殊的使用场景或个性化需求。本节将针对这些常见问题提供相应的解决方案，帮助开发者更好地控制软键盘的行为。

### 获得焦点时阻止弹出软键盘

**问题现象**

如何实现点击输入框时，不弹出软键盘？

**原因分析**

默认情况下，点击输入框后，输入框获得焦点，会自动弹出系统软键盘。通过[customKeyboard](../harmonyos-references/ts-basic-components-textinput.md#customkeyboard10)设置自定义键盘之后，输入框获焦时不会弹出系统软键盘，改为弹出自定义键盘。

**解决措施**

设置自定义键盘后，系统键盘不会弹出。利用此特性，设置一个空的自定义键盘，实现“点击输入框时不显示软键盘”的效果。

示例如下，单击输入框，拉起空的自定义键盘。

```typescript
struct EmptyCustomKeyboard {
  controller: TextInputController = new TextInputController();
  @State inputValue: string = '';

  // 自定义键盘组件
  @Builder
  CustomKeyboardBuilder() {
    Column() {
    }
  }

  build() {
    NavDestination() {
      Column() {
        TextInput({ placeholder: 'TextInput', controller: this.controller, text: this.inputValue })// 绑定自定义键盘
          .customKeyboard(this.CustomKeyboardBuilder())
      }
      .justifyContent(FlexAlign.Center)
      .width('80%')
      .margin('10%')
      .height('100%')
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/YIaaVt2yTRm9n_iSjC6OVA/zh-cn_image_0000002843777435.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=CC857D0D39DE1DA9E1253122B40A7EBE768349F5A39E6CF5F33DF3DFF2D4AF7A)

### 点击发送按钮后不收起键盘

**问题现象**

如何实现点击软键盘发送按钮之后，软键盘不收起？

**原因分析**

软键盘的[enterKeyType](../harmonyos-references/ts-basic-components-textarea.md#enterkeytype11)可以设置输入法回车键类型，包括发送样式。按下发送按钮实际上是按下回车键，非TV设备按下回车键时，输入框默认会失焦并且收起键盘。

**解决措施**

软键盘的[enterKeyType](../harmonyos-references/ts-basic-components-textarea.md#enterkeytype11)可以设置输入法回车键类型。除EnterKeyType.NEW\_LINE外，enterKeyType设置其他的枚举值时，按下软键盘输入法回车键都会触发[onSubmit](../harmonyos-references/ts-basic-components-textarea.md#onsubmit14)事件。可以在TextArea的onSubmit回调中，通过调用[keepEditableState](../harmonyos-references/ts-basic-components-textinput.md#keepeditablestate11)接口保持输入框编辑态，使得点击回车键后不收起键盘。

示例如下，软键盘的回车键显示为发送样式。按下发送之后，键盘不会收起。

```typescript
struct KeepEditableStateOnSubmit {
  build() {
    NavDestination() {
      Column({ space: 20 }) {
        TextArea({ placeholder: '点击发送收起键盘' })
          .enterKeyType(EnterKeyType.Send)

        TextArea({ placeholder: 'onSubmit中设置keepEditableState，点击发送不收起键盘' })
          .enterKeyType(EnterKeyType.Send)
          .onSubmit((enterKey: EnterKeyType, event: SubmitEvent) => {
            // 调用keepEditableState方法，输入框保持编辑态
            event.keepEditableState();
          })
      }
      .justifyContent(FlexAlign.Center)
      .height('100%')
      .width('80%')
      .margin('10%')
    }
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/Oo3rD34JRDOD_R66FIV8MA/zh-cn_image_0000002815737646.gif?HW-CC-KV=V1&HW-CC-Date=20261226T232746Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC2A7949346BA958A90F185131B0650C4889DC10A718A0C75B0EB8877E7E76E1)
