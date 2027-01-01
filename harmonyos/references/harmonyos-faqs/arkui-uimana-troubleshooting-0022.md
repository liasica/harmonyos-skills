---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-uimana-troubleshooting-0022
title: 软键盘遮挡页面、焦点丢失与滚动位置跳动如何解决
breadcrumb: FAQ > 应用框架开发 > UI框架 > UI界面 > 故障排查 > 软键盘遮挡页面、焦点丢失与滚动位置跳动如何解决
category: harmonyos-faqs
scraped_at: 2027-01-01T09:23:45+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:e620e5b863fcac1627d11eb17ba9c8fe7e40f9eab408b6e44723278d640dc110
---

## 问题现象

拉起软键盘后，软键盘遮挡页面，体验不佳。典型场景为聊天/评论区布局：中部Scroll撑满，底部固定输入栏，点击输入框后软键盘弹出，输入框被遮挡。配置expandSafeArea([SafeAreaType.KEYBOARD], [SafeAreaEdge.BOTTOM])后键盘仍然遮挡，输入框位置无变化。真机上还可能伴随以下现象：上抬模式下顶部标题栏被顶出屏幕且无法回位；压缩模式下列表被压矮、滚动位置跳动；键盘弹出过程中输入框焦点丢失，需重新点击才能继续输入；输入法上方的联想候选栏压住输入框；输入框位于弹窗内时，页面级避让模式设置不生效。同样的代码在模拟器上表现正常。

## 问题定位

1. 检查expandSafeArea配置。确认是否在根容器上设置了expandSafeArea([SafeAreaType.KEYBOARD], [SafeAreaEdge.BOTTOM])。该属性的作用是声明组件不避让键盘，加在根容器上会导致整页不避让，底部输入栏一定被遮挡。
2. 检索关键字customKeyboard，确认键盘是否是自定义键盘。若为自定义键盘，查看是否设置支持避让功能。

   ```ts
   @State supportAvoidance: boolean = false; // 默认值为false，表示不支持避让；true表示支持避让

   TextInput({ controller: this.controller, text: this.inputValue }) // 绑定自定义键盘
     .customKeyboard(this.CustomKeyboardBuilder(), { supportAvoidance: this.supportAvoidance })
     .margin(10)
     .border({ width: 1 })
   ```
3. 若键盘不是自定义键盘，打开EntryAbility文件，检查代码，定位关键词setKeyboardAvoidMode查看应用避让模式。

   ```ts
   // 上抬模式,注意KeyboardAvoidMode需要导包后使用。
   import {KeyboardAvoidMode} from '@kit.ArkUI';
   // ...
   windowStage.getMainWindowSync().getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.OFFSET);
   ```
4. 设置为KeyboardAvoidMode.OFFSET或没有设置，页面避让模式都为上抬模式，只能保证输入框不被遮挡，输入框下方的组件可能就会被软键盘挡住。同时，当输入光标距离屏幕底部的高度大于键盘高度时，page不会抬起，表现为页面不动且无报错。
5. 尝试修改避让模式为压缩模式，核心代码如下。

   ```ts
   // 压缩模式，注意KeyboardAvoidMode需要导包后使用。
   import {KeyboardAvoidMode} from '@kit.ArkUI';
   // ...
   windowStage.getMainWindowSync().getUIContext().setKeyboardAvoidMode(KeyboardAvoidMode.RESIZE);
   ```
6. 使用压缩模式时，中部Scroll必须用[layoutWeight](../harmonyos-references/ts-universal-attributes-size.md)(1)或百分比高度，否则Scroll保持固定大小，压缩只发生在别处，输入栏照样出界。
7. 若输入框为多行TextArea，用户换行或粘贴长文本时光标会在输入框内部移动，只用OFFSET或RESIZE时光标可能被键盘边缘压住。建议使用KeyboardAvoidMode.RESIZE\_WITH\_CARET确保光标始终处于可视区域内。
8. 确认输入栏是否在弹窗容器内。setKeyboardAvoidMode只作用于页面，不作用于弹窗类组件。若输入栏在弹窗中，页面避让模式设置不会生效。
9. 检查是否同时启用了系统避让与手动避让，导致重复生效。在window.on('avoidAreaChange')回调中观察TYPE\_KEYBOARD类型的避让区域，若回调触发时data.area.bottomRect.height已大于0，说明系统已将键盘高度计入避让区域，窗口已完成压缩或位移；此时若再根据同一回调值给布局加padding或margin，页面会被压一次、再垫一次，表现为输入框与键盘之间出现异常空白，或页面整体偏移量远超键盘高度。
10. 真机上输入法候选栏压住输入框时，检查页面避让模式。系统通过keyboardHeightChange和TYPE\_KEYBOARD避让区域返回的键盘高度是输入法面板的整体高度，正常情况下已包含候选栏，不存在单独获取候选栏高度的接口；候选栏仍压住输入框，通常是上抬模式按光标位置避让、上抬量不足导致的，模拟器输入法面板的高度和构成与真机不同，因此模拟器表现正常。
11. 使用压缩模式时，检查列表是否同时设置了固定高度与layoutWeight。layoutWeight生效的前提是父容器高度是弹性的，外层Column用height('100%')没有问题，但List自身不能再设固定height，否则layoutWeight与固定高度冲突，压缩不会落到列表上；列表底部padding会在压缩后参与滚动范围计算，是滚动位置跳动的常见干扰源。
12. 上抬模式下顶部标题栏被顶出屏幕且无法回位时，检查标题栏是否单独设置了expandSafeArea。上抬模式是整页上移，标题栏未单独设置时会跟随页面一起被顶出屏幕，可给标题栏单独设置expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP])，让标题栏保持不动。
13. 检查输入框外层是否为滚动容器。键盘抬起后，只有具有滚动能力的容器组件（Scroll、List、Grid）才会生效键盘避让；输入框直接放在不可滚动的容器里时，避让行为退化为整页上抬，滚动位置跳动更明显。
14. 排查焦点丢失的诱因。避让引起的布局变化可能导致输入框被重建（例如高度变化触发条件渲染分支切换）；自定义键盘场景下，键盘按钮点击会抢走输入框焦点，导致焦点链断裂；避让过程中页面触发路由或弹窗变化也会干扰焦点。
15. 上抬模式下出现滚动位置跳动时，检查系统自动滚动与开发者滚动逻辑是否叠加。系统为保证获焦输入框可见会主动滚动容器，与开发者自己的滚动逻辑叠加后会产生跳动。

## 分析结论

自定义键盘没有设置支持避让功能或系统默认键盘没有根据页面布局选择合适的软键盘避让模式。常见原因还包括：在根容器上设置expandSafeArea([SafeAreaType.KEYBOARD], [SafeAreaEdge.BOTTOM])导致整页声明不避让键盘；上抬模式下光标距离屏幕底部高度大于键盘高度时page不会抬起；压缩模式下Scroll未使用layoutWeight导致输入栏出界。

原因还包括：

* [expandSafeArea](../harmonyos-references/ts-universal-attributes-expand-safe-area.md)的语义是让组件绘制区域延伸进非安全区，将其加在输入框外层等于声明输入框区域延伸进键盘区域，不会产生避让效果。
* 设置KeyboardAvoidMode.RESIZE时，expandSafeArea([SafeAreaType.KEYBOARD], [SafeAreaEdge.BOTTOM])不生效。
* 系统避让与手动避让同时开启会重复生效。
* 上抬模式整页位移导致顶部标题栏被顶出屏幕。
* 列表固定高度与layoutWeight并存时压缩不会落到列表上，列表底部padding参与压缩后的滚动范围计算，导致滚动位置跳动。
* 上抬模式按光标位置避让、上抬量不足时，输入法候选栏仍会压住输入框。
* setKeyboardAvoidMode仅作用于页面、不作用于弹窗类组件，输入框位于弹窗内时页面级避让模式设置不生效。
* 键盘避让仅在具有滚动能力的容器组件（Scroll、List、Grid）内生效，输入框直接放在不可滚动容器中时避让退化为整页上抬，滚动位置跳动更明显。
* 避让引起的布局变化导致输入框被重建（如条件渲染分支切换）、自定义键盘按钮点击抢走焦点、避让过程中触发路由或弹窗变化，都会导致输入框焦点丢失。
* 上抬模式下系统为保证获焦输入框可见会主动滚动容器，与开发者自己的滚动逻辑叠加后产生滚动位置跳动。

## 修改建议

1. 若页面使用的是[自定义键盘避让](../doccenter-capabilities/arkts-customize-keyboard.md#使用系统提供的自定义键盘避让功能)，需要手动设置TextInput组件的customKeyboard属性[supportAvoidance](../harmonyos-references/ts-basic-components-richeditor.md#keyboardoptions12)为true，开启系统提供的自定义键盘避让功能。
2. 若页面使用的是系统默认键盘，建议在拉起软键盘的地方设置[避让模式](../doccenter-feature-dev/bpta-keyboard-layout-adapt.md#软键盘避让模式)为压缩模式，避免遮挡其他组件。
3. 不要在根容器上设置expandSafeArea([SafeAreaType.KEYBOARD], [SafeAreaEdge.BOTTOM])。该属性的正确用法是给不需要被顶走的组件单独设置，例如上抬模式下要保持不动的顶部标题栏。当[setKeyboardAvoidMode](../harmonyos-references/arkts-apis-uicontext-uicontext.md)设置为KeyboardAvoidMode.RESIZE时，expandSafeArea([SafeAreaType.KEYBOARD], [SafeAreaEdge.BOTTOM])不生效，两者叠加不会产生配合效果。
4. 使用压缩模式时，中部Scroll必须用layoutWeight(1)或百分比高度，确保压缩发生在Scroll上。若中部为List，List自身不能再设固定height，否则layoutWeight与固定高度冲突，压缩不会落到列表上；列表内部不要有固定高度的容器把内容撑出可视区，并去掉底部多余padding，避免其参与压缩后的滚动范围计算。列表被压矮后滚动位置重算属于压缩模式的预期行为，若体验不可接受，可在键盘弹出前用[Scroller](../harmonyos-references/ts-container-scroll.md)的currentOffset()记录滚动位置，压缩完成后调用scrollTo恢复。
5. 多行TextArea建议使用KeyboardAvoidMode.RESIZE\_WITH\_CARET，确保光标始终处于可视区域内。在EntryAbility的loadContent回调中设置页面避让模式：

   ```ts
   import { window, KeyboardAvoidMode } from '@kit.ArkUI';
   // ...
   onWindowStageCreate(windowStage: window.WindowStage): void {
     windowStage.loadContent('pages/ChatPage', (err) => {
       windowStage.getMainWindowSync().getUIContext()
         .setKeyboardAvoidMode(KeyboardAvoidMode.RESIZE_WITH_CARET);
     });
   }
   ```
6. 页面布局示例：根容器不设置KEYBOARD扩展，标题栏单独设置SYSTEM扩展，Scroll使用layoutWeight(1)：

   ```ts
   Column() {
     Row() { Text('会话') }.height('56vp').width('100%')
       .expandSafeArea([SafeAreaType.SYSTEM], [SafeAreaEdge.TOP]) // 只扩展至状态栏区域

     Scroll(this.scroller) {
       // 消息列表
     }
     .layoutWeight(1) // 关键：让压缩发生在列表上
     .width('100%')

     Row() {
       TextInput({ placeholder: '说点什么' })
     }.height('56vp').width('100%')
   }
   .width('100%').height('100%')
   ```
7. 若输入栏在弹窗容器中，需要在弹窗侧设置避让模式，页面侧的setKeyboardAvoidMode不会对弹窗生效。从API Version 15开始，[CustomDialogControllerOptions](../harmonyos-references/ts-methods-custom-dialog-box.md)中新增了keyboardAvoidMode和keyboardAvoidDistance两个配置项，可直接在new CustomDialogController({...})构造时传入，无需迁移到openCustomDialog：

   ```screen
   import { LengthMetrics, KeyboardAvoidMode } from '@kit.ArkUI';

   @CustomDialog
   struct CommentInputDialog {
     controller?: CustomDialogController;

     build() {
       Column() {
         TextInput({ placeholder: '说点什么…' })
           .height(48)
           .width('90%')
       }
       .padding(16)
     }
   }

   @Entry
   @Component
   struct DialogHostPage {
     dialogController: CustomDialogController | null = new CustomDialogController({
       builder: CommentInputDialog(),
       alignment: DialogAlignment.Bottom,
       keyboardAvoidMode: KeyboardAvoidMode.DEFAULT, // 弹窗自动避让软键盘
       keyboardAvoidDistance: LengthMetrics.vp(0) // 与键盘间距设为0vp，消除默认16vp空隙
     })

     build() {
       Column() {
         Button('回复')
           .onClick(() => {
             this.dialogController?.open();
           })
       }
       .width('100%').height('100%')
     }
   }
   ```

   弹窗默认与键盘保持16vp的系统间距，这是规格设计而非缺陷，若键盘与输入框之间总有一段空白，将keyboardAvoidDistance设为0即可。若未指定弹窗自身的keyboardAvoidMode，弹窗避让行为会受页面级模式影响，页面设为NONE时弹窗也不避让，页面级和弹窗级需要配套设置。若工程使用的API Version低于15，可监听avoidAreaChange事件动态调整弹窗内容的margin.bottom实现相同效果，参考[自定义弹窗示例8](../harmonyos-references/ts-methods-custom-dialog-box.md)的完整写法。
8. 更多场景、案例参考[软键盘布局适配解决方案](../best-practices/bpta-keyboard-layout-adapt.md)。
