---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/switch-inputmethod-guide
title: 切换输入法应用
breadcrumb: 指南 > 应用框架 > IME Kit（输入法开发服务） > 切换输入法应用
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:33+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:5d32e67a7d33162787795ebea21e3a0a8feb828ab97557146ab4978669c223e3
---

输入法框架服务提供了切换输入法应用的API，支持切换输入法、切换输入法和子类型、切换当前输入法的子类型。

**说明** 

1. 以下接口的使用仅允许在当前输入法应用中调用。
2. 本示例假设已经在输入法应用中执行，如何实现一个输入法应用，请参考[实现一个输入法应用](inputmethod-application-guide.md)开发指导。

## 切换当前输入法子类型

1. 在已完成一个输入法应用的基础上，当输入法应用是当前输入法时，在输入法应用中使用[switchCurrentInputMethodSubtype](../harmonyos-references/js-apis-inputmethod.md#inputmethodswitchcurrentinputmethodsubtype9)接口，传入当前输入法的子类型[InputMethodSubtype](../harmonyos-references/js-apis-inputmethod-subtype.md#inputmethodsubtype)作为参数即可切换当前输入法子类型。

   ```typescript
   async switchCurrentInputMethodSubtype(item: InputMethodSubtype) {
     try {
       let isSuccess = await inputMethod.switchCurrentInputMethodSubtype(item);
       if (isSuccess) {
         this.currentInputMethodSubtype = inputMethod.getCurrentInputMethodSubtype().id;
       }
     } catch (err) {
       let error: BusinessError = err as BusinessError;
       console.error(`SwitchCurrentInputMethodSubtype error: ${error.code} ${error.message}`);
     }
   }
   ```
2. 输入法应用中注册子类型变化事件，根据不同子类型加载不同的输入界面。

   ```typescript
   // 设置监听子类型事件，改变输入法应用界面
   inputMethodAbility.on('setSubtype', (inputMethodSubtype: InputMethodSubtype) => {
     if (inputMethodSubtype.id === 'InputMethodExtAbility') {
       AppStorage.setOrCreate('subtypeChange', CustomInputMethodSubtype.english);
     }
     if (inputMethodSubtype.id === 'InputMethodExtAbility1') {
       AppStorage.setOrCreate('subtypeChange', CustomInputMethodSubtype.chinese);
     }
   });
   ```

## 切换输入法应用

在已完成一个输入法应用的基础上，当输入法应用是当前输入法时，在输入法应用中使用[switchInputMethod](../harmonyos-references/js-apis-inputmethod.md#inputmethodswitchinputmethod9)接口，传入目标输入法的[InputMethodProperty](../harmonyos-references/js-apis-inputmethod.md#inputmethodproperty8)信息，即可切换输入法到目标输入法。

```typescript
async switchInputMethod(item: string) {
  try {
    this.inputMethods = await inputMethod.getSetting().getInputMethods(true); // 获取已使能的输入法列表
    let currentInputMethod = inputMethod.getCurrentInputMethod(); // 获取当前输入法
    for (let i = 0; i < this.inputMethods.length; i++) {
      if (this.inputMethods[i].name === item && item != currentInputMethod.name) { // 判断是目标输入法且不是当前输入法时，切换到该输入法
        await inputMethod.switchInputMethod(this.inputMethods[i]);
        this.currentInputMethodName = inputMethod.getCurrentInputMethod().name; // 更新当前输入法
        this.currentInputMethodSubtype = inputMethod.getCurrentInputMethodSubtype().id; // 更新当前子类型
      }
    }
  } catch (err) {
    let error = err as BusinessError;
    console.error(`switchInputMethod catch error: ${error.code} ${error.message}`);
  }
}
```

## 切换输入法应用和子类型

在已完成一个输入法应用的基础上，当输入法应用是当前输入法时，在输入法应用中使用[switchCurrentInputMethodAndSubtype](../harmonyos-references/js-apis-inputmethod.md#inputmethodswitchcurrentinputmethodandsubtype9)接口，传入目标输入法的[InputMethodProperty](../harmonyos-references/js-apis-inputmethod.md#inputmethodproperty8)，目标输入法的子类型[InputMethodSubtype](../harmonyos-references/js-apis-inputmethod-subtype.md#inputmethodsubtype)信息，即可切换输入法到目标输入法的指定子类型。

```typescript
async switchInputMethodAndSubtype(targetProperty: inputMethod.InputMethodProperty, subtype: InputMethodSubtype) {
  try {
    let isSuccess = await inputMethod.switchCurrentInputMethodAndSubtype(targetProperty, subtype); // 切换到目标输入法的指定子类型
    if (isSuccess) {
      this.currentInputMethodName = inputMethod.getCurrentInputMethod().name; // 更新当前输入法
      this.currentInputMethodSubtype = inputMethod.getCurrentInputMethodSubtype().id; // 更新当前子类型
    }
  } catch (err) {
    let error: BusinessError = err as BusinessError;
    console.error(`Failed to switchInputMethodAndSubtype, code: ${error.code}, message: ${error.message}`);
  }
}
```
