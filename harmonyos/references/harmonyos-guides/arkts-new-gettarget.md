---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-new-gettarget
title: getTarget接口：获取状态管理框架代理前的原始对象
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 学习UI范式状态管理 > 辅助接口 > getTarget接口：获取状态管理框架代理前的原始对象
category: harmonyos-guides
scraped_at: 2026-12-09T12:37:28+08:00
doc_updated_at: 2026-11-13
content_hash: sha256:b734d61b3f3ed80cb3232715ce200a2d24c082901f98e4e503befef71c730a91
---

为了获取状态管理框架代理前的原始对象，开发者可以使用[getTarget接口](../harmonyos-references/js-apis-statemanagement.md#gettarget)。

在阅读本文档前，建议提前阅读：[@Observed](arkts-observed-and-objectlink.md)、[@ObservedV2](arkts-new-observedv2-and-trace.md)。

**说明** 

从API version 12开始，开发者可以使用UIUtils中的getTarget接口获取状态管理框架代理前的原始对象。

## 概述

状态管理框架会对class、Date、Map、Set、Array类型的原始对象添加代理，用于观测属性变化与API调用。这一层代理会使得变量类型改变，在类型判断、NAPI调用等场景，会由于类型并非原始对象的类型产生预料之外的结果。

* 使用getTarget接口需要导入UIUtils工具。

  ```ts
  import { UIUtils } from '@kit.ArkUI';
  ```
* 状态管理V1中，会给@Observed装饰的类对象以及使用状态变量装饰器如[@State](arkts-state.md)装饰的class、Date、Map、Set、Array添加一层代理用于观测一层属性或API调用产生的变化。
* 状态管理V2中，会给使用状态变量装饰器如[@Trace](arkts-new-observedv2-and-trace.md)、[@Local](arkts-new-local.md)装饰的Date、Map、Set、Array添加一层代理用于观测API调用产生的变化。

使用getTarget接口可以获取这些代理对象的原始对象。

## 限制条件

* getTarget仅支持对象类型传参。

  ```ts
  import { UIUtils } from '@kit.ArkUI';
  let resNumber = UIUtils.getTarget(2); // 非对象类型入参，编译时报错
  let resObject = UIUtils.getTarget(2 as Object); // 非对象类型入参，绕过编译拦截，直接返回传入值，错误用法
  ```

  ```typescript
  import { UIUtils } from '@kit.ArkUI';
  @Observed
  class Info {
    public name: string = 'Tom';
  }
  let info: Info = new Info();
  let rawInfo: Info = UIUtils.getTarget(info); // 正确用法
  ```
* 更改getTarget获取的原始对象中的内容不会被观察到变化，也不会触发UI刷新。

  ```typescript
  import { UIUtils } from '@kit.ArkUI';
  @Observed
  class Info {
    public name: string = 'Tom';
  }
  @Entry
  @Component
  struct GetTargetObject {
    @State info: Info = new Info();

    build() {
      Column() {
        Text(`info.name: ${this.info.name}`)
          .fontSize(20)
          .margin(10)
        Button('Change Proxy Object Properties')
          .width(300)
          .margin(10)
          .onClick(() => {
            this.info.name = 'Alice'; // Text组件能够刷新
          })
        Button('Change Original Object Properties')
          .width(300)
          .margin(10)
          .onClick(() => {
            let rawInfo: Info = UIUtils.getTarget(this.info);
            rawInfo.name = 'Bob'; // Text组件不能刷新
          })
      }
      .width('100%')
    }
  }
  ```

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fa/v3/8R-b3BR4SCO2PWm7QqhdwQ/zh-cn_image_0000002829746273.gif?HW-CC-KV=V1&HW-CC-Date=20261209T043728Z&HW-CC-Expire=31536000000&HW-CC-Sign=9A780729212CD856EC699AE115DA79162FDD5483FC8828E59530A10966BB0A34)

## 使用场景

### 获取状态管理V1代理前的原始对象

状态管理V1有两种场景会给对象增加代理：

【1】@Observed装饰的类实例。在创建@Observed装饰的类实例时，会给该实例添加代理。该行为发生在new对象的过程中，以下示例中，没有被@Observed装饰的类是不被代理的。

```typescript
@Observed
class ObservedClass {
  public name: string = 'Tom';
}
class NonObservedClass {
  public name: string = 'Tom';
}
let observedClass: ObservedClass = new ObservedClass(); // 被代理
let nonObservedClass: NonObservedClass = new NonObservedClass(); // 不被代理
```

【2】状态变量装饰器装饰的复杂类型对象。使用@State、[@Prop](arkts-prop.md)等状态变量装饰器装饰class、Map、Set、Date、Array时，会添加代理。若该对象已经是代理对象，则不会重复创建代理。

```typescript
@Observed
class ObservedClassOne {
  public name: string = 'Tom';
}
class NonObservedClassOne {
  public name: string = 'Tom';
}
let observedClass: ObservedClassOne = new ObservedClassOne(); // 被代理
let nonObservedClass: NonObservedClassOne = new NonObservedClassOne(); // 不被代理
@Entry
@Component
struct GetTargetNoChange {
  @State observedObject: ObservedClassOne = observedClass; // 已被代理数据不会重复创建代理
  @State nonObservedObject: NonObservedClassOne = nonObservedClass; // 创建代理
  @State numberList: number[] = [1, 2, 3]; // Array类型创建代理
  @State sampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // Map类型创建代理
  @State sampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // Set类型创建代理
  @State sampleDate: Date = new Date(); // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === observedClass: ${this.observedObject === observedClass}`) // true
        .fontSize(20)
        .margin(10)
      Text(`this.nonObservedObject === nonObservedClass: ${this.nonObservedObject === nonObservedClass}`) // false
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c1/v3/DJmWopp_STGUqHUNBpSiyw/zh-cn_image_0000002801306418.png?HW-CC-KV=V1&HW-CC-Date=20261209T043728Z&HW-CC-Expire=31536000000&HW-CC-Sign=687F5D5FB0B45A80E173411C92588EA288CE728C07A7596788BFD0BA31151ADD)

使用UIUtils.getTarget接口可以获取代理前的原始对象。

```typescript
import { UIUtils } from '@kit.ArkUI';
@Observed
class ObservedClass {
  public name: string = 'Tom';
}
class NonObservedClass {
  public name: string = 'Tom';
}
let observedClass: ObservedClass = new ObservedClass(); // 被代理
let nonObservedClass: NonObservedClass = new NonObservedClass(); // 不被代理
let globalNumberList: number[] = [1, 2, 3]; // 不被代理
let globalSampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // 不被代理
let globalSampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // 不被代理
let globalSampleDate: Date = new Date(); // 不被代理
@Entry
@Component
struct GetTargetAgent {
  @State observedObject: ObservedClass = observedClass; // 已被代理数据不会重复创建代理
  @State nonObservedObject: NonObservedClass = nonObservedClass; // 创建代理
  @State numberList: number[] = globalNumberList; // Array类型创建代理
  @State sampleMap: Map<number, string> = globalSampleMap; // Map类型创建代理
  @State sampleSet: Set<number> = globalSampleSet; // Set类型创建代理
  @State sampleDate: Date = globalSampleDate; // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === observedClass: ${this.observedObject ===
        observedClass}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.nonObservedObject) === nonObservedClass: ${UIUtils.getTarget(this.nonObservedObject) ===
        nonObservedClass}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.numberList) === globalNumberList: ${UIUtils.getTarget(this.numberList) ===
        globalNumberList}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleMap) === globalSampleMap: ${UIUtils.getTarget(this.sampleMap) ===
        globalSampleMap}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleSet) === globalSampleSet: ${UIUtils.getTarget(this.sampleSet) ===
        globalSampleSet}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleDate) === globalSampleDate: ${UIUtils.getTarget(this.sampleDate) ===
        globalSampleDate}`) // true
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/53/v3/Bd5uMXy1SZCcrOOHR5KDrg/zh-cn_image_0000002801146476.png?HW-CC-KV=V1&HW-CC-Date=20261209T043728Z&HW-CC-Expire=31536000000&HW-CC-Sign=46831CC89B715C789BC58E4143209B41E5D990127FE6EC99130A1EE3524A096C)

### 获取状态管理V2代理前的原始对象

状态管理V2会给状态变量装饰器如@Trace、@Local装饰的Map、Set、Date、Array添加一层代理。和V1不同的是，状态管理V2不会对类对象实例进行代理。

```typescript
@ObservedV2
class ObservedClassTwo {
  @Trace public name: string = 'Tom';
}
let globalObservedObject: ObservedClassTwo = new ObservedClassTwo(); // 不被代理
let globalNumberList: number[] = [1, 2, 3]; // 不被代理
let globalSampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // 不被代理
let globalSampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // 不被代理
let globalSampleDate: Date = new Date(); // 不被代理
@Entry
@ComponentV2
struct GetAgentObject {
  @Local observedObject: ObservedClassTwo = globalObservedObject; // V2中对象不被代理
  @Local numberList: number[] = globalNumberList; // Array类型创建代理
  @Local sampleMap: Map<number, string> = globalSampleMap; // Map类型创建代理
  @Local sampleSet: Set<number> = globalSampleSet; // Set类型创建代理
  @Local sampleDate: Date = globalSampleDate; // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === globalObservedObject ${this.observedObject === globalObservedObject}`) // true
        .fontSize(20)
        .margin(10)
      Text(`this.numberList === globalNumberList ${this.numberList === globalNumberList}`) // false
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/etBprJyMRtuDiSMph8LIKA/zh-cn_image_0000002829706333.png?HW-CC-KV=V1&HW-CC-Date=20261209T043728Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F209FD09137077462F97083597B6D4A41C6E63FFF53721E1D74F32A03970EE7)

使用UIUtils.getTarget接口可以获取代理前的原始对象。

```typescript
import { UIUtils } from '@kit.ArkUI';
@ObservedV2
class ObservedClassThree {
  @Trace public name: string = 'Tom';
}
let globalObservedObject: ObservedClassThree = new ObservedClassThree(); // 不被代理
let globalNumberList: number[] = [1, 2, 3]; // 不被代理
let globalSampleMap: Map<number, string> = new Map([[0, 'a'], [1, 'b'], [3, 'c']]); // 不被代理
let globalSampleSet: Set<number> = new Set([0, 1, 2, 3, 4]); // 不被代理
let globalSampleDate: Date = new Date(); // 不被代理
@Entry
@ComponentV2
struct GetBeforeAgent {
  @Local observedObject: ObservedClassThree = globalObservedObject; // V2中对象不被代理
  @Local numberList: number[] = globalNumberList; // Array类型创建代理
  @Local sampleMap: Map<number, string> = globalSampleMap; // Map类型创建代理
  @Local sampleSet: Set<number> = globalSampleSet; // Set类型创建代理
  @Local sampleDate: Date = globalSampleDate; // Date类型创建代理

  build() {
    Column() {
      Text(`this.observedObject === globalObservedObject ${this.observedObject ===
        globalObservedObject}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.numberList) === globalNumberList: ${UIUtils.getTarget(this.numberList) ===
        globalNumberList}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleMap) === globalSampleMap: ${UIUtils.getTarget(this.sampleMap) ===
        globalSampleMap}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleSet) === globalSampleSet: ${UIUtils.getTarget(this.sampleSet) ===
        globalSampleSet}`) // true
        .fontSize(20)
        .margin(10)
      Text(`UIUtils.getTarget(this.sampleDate) === globalSampleDate: ${UIUtils.getTarget(this.sampleDate) ===
        globalSampleDate}`) // true
        .fontSize(20)
        .margin(10)
    }
    .width('100%')
  }
}
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/KfX3QDMXRj-n50FUOuksLw/zh-cn_image_0000002829746275.png?HW-CC-KV=V1&HW-CC-Date=20261209T043728Z&HW-CC-Expire=31536000000&HW-CC-Sign=593B63C751AD478C46748E5F57EE2279B92D1B038A0B5BEBC852696D3FFD5AF4)

状态管理V2装饰器会为装饰的变量生成getter和setter方法，同时为原有变量名添加"\_\_ob\_"的前缀。出于性能考虑，getTarget接口不会对V2装饰器生成的前缀进行处理，因此向getTarget接口传入@ObservedV2装饰的类对象实例时，返回的对象依旧为对象本身，且被@Trace装饰的属性名仍有"\_\_ob\_"前缀。

该前缀会导致某些NAPI接口无法按预期处理对象的属性，以下面的对象为例，目前已知影响的NAPI接口如下：

```typescript
@ObservedV2
class Info {
  @Trace public name: string = 'Tom';
  @Trace public age: number = 24;
}
let info: Info = new Info(); // NAPI接口传入info实例
```

| 影响接口名 | 影响结果 |
| --- | --- |
| [napi\_get\_property\_names](use-napi-about-property.md#napi_get_property_names) | 返回值为"\_\_ob\_name"，"\_\_ob\_age"。 |
| [napi\_set\_property](use-napi-about-property.md#napi_set_property) | 使用"name"，"\_\_ob\_name"均能赋值成功。 |
| [napi\_get\_property](use-napi-about-property.md#napi_get_property) | 使用"name"，"\_\_ob\_name"均能获取到值。 |
| [napi\_has\_property](use-napi-about-property.md#napi_has_property) | 使用"name"，"\_\_ob\_name"均返回true。 |
| [napi\_delete\_property](use-napi-about-property.md#napi_delete_property) | 删除属性时需要加上"\_\_ob\_"前缀才能删除成功。 |
| [napi\_has\_own\_property](use-napi-about-property.md#napi_has_own_property) | 使用"name"，"\_\_ob\_name"均返回true。 |
| [napi\_set\_named\_property](use-napi-about-property.md#napi_set_named_property) | 使用"name"，"\_\_ob\_name"均能赋值成功。 |
| [napi\_get\_named\_property](use-napi-about-property.md#napi_get_named_property) | 使用"name"，"\_\_ob\_name"均能获取到值。 |
| [napi\_has\_named\_property](use-napi-about-property.md#napi_has_named_property) | 使用"name"，"\_\_ob\_name"均返回true。 |
