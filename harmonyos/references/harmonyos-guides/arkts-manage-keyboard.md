---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-manage-keyboard
title: 管理软键盘
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 使用文本 > 管理软键盘
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:32+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:9c86289bcd71b4eab43320b1ee6356f015a93965c58d39d3be3e0e9ff306e633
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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c5/v3/zE_DyrguTv6rpGzrdHbgIA/zh-cn_image_0000002829746585.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=38193160F075D6670B0C7EADC4A075CD8E540A79090629B233766238873F76A7)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f9/v3/5xG90Z4FQNKN1S5bafZIBg/zh-cn_image_0000002801306730.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D2E946E69087540CC08DE76E9DB61ACF7100E470EABCE73E292500D85329D4B)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/GpO6CudMSZqP6NxlhvZLeQ/zh-cn_image_0000002801146788.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBE7B8EADD32C71F6A00828C4E2451432F23AF0B3E4CD0EDA7E094C58F70156A)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d8/v3/cVlOrUpbT0mRm3gzzQ88eA/zh-cn_image_0000002829706643.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=BCE4EC776305CC8103788905AF4235768D859BFF48A9016EF2E8D69695283E0C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/gHIJOgEwSLOYTvXxQ5zeRQ/zh-cn_image_0000002829746587.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A7543022B09DECA8B9C0A2F03A9F7BB5257DE262B81372AF8C5B42394CFB6E52)

### 接收侧滑手势

下面的动图展示了“用户侧滑时软键盘收起”的场景。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/71/v3/HQOZM9oVSXW5C980hi7t6Q/zh-cn_image_0000002801306732.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=6E1FEE293C196AFE17EBB2F3448A44990859129D88CC019F82139BAD0B49FFAD)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/0VldOOzqR9OqjtacEMxzhQ/zh-cn_image_0000002801146790.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDD11DC48B00791B4D319EC275B16774545FA109BEEF69F1E0520FCAA789CA89)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/Fl9dCKWxQ3uUJBgsF-ZHIQ/zh-cn_image_0000002829706645.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B657EE6E8EB4CAAEF5FFFC9C019E4AE5C9D938217095703AC38E18A379C07E1F)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/VHX6KWVsQs2W4PwAY8vXFQ/zh-cn_image_0000002829746589.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A99C5932745CC0039C7D361C2E63C77C14D7C1BA7249D153F9BB49E494E8169C)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c8/v3/kh4nKBk_RJu2d8oSnmllGA/zh-cn_image_0000002801306734.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=A289DDCAADDD1972C11EB53C95498F5058FEE3900B2C4E09B9B424D6789D0906)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/JpvEPZewT9ej7uIRmnUudg/zh-cn_image_0000002801146792.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=21E7BD9239E26449BB4C9B3A5B4ACD4B48F4D438C1D3BEF306F634A62D2629EB)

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

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/bLupKbByThuNNtn-jOzQ7g/zh-cn_image_0000002829706647.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043731Z&HW-CC-Expire=31536000000&HW-CC-Sign=B62E70A94CB62D7FFB5676F8A9D197AAB0CD7727E8E33738398689E984EC4216)
