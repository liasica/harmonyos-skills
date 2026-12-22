---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/basic-services-kit-troubleshooting-0002
title: Emitter订阅与UI刷新问题定位
breadcrumb: FAQ > 系统开发 > 基础功能 > 基础服务（Basics Service） > 故障排查 > Emitter订阅与UI刷新问题定位
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:40+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:c7d032545100b04a76be1a76cd73b720372dcb8bc2319a92868f7c8b0333a673
---

## Emitter事件订阅卡顿问题定位

### 问题现象

在页面中存在一个按钮组件，其点击事件触发调用emitter的emit方法以发送事件，随后跳转至新页面并通过emitter.on()方法监听该事件完成页面交互。经多次重复执行该流程后，发现事件监听与响应存在延迟现象。

### 定位过程

1. 在页面上多次重复执行发送事件并监听事件的步骤。
2. 查阅日志发现目标页的监听会重复监听：

   ```screen
   emitter/JSAPP  com.examp...nemitter  I     MyPageOne aboutToAppear
   emitter/JSAPP  com.examp...nemitter  I     receive
   emitter/JSAPP  com.examp...nemitter  I     MyPageOne aboutToAppear
   emitter/JSAPP  com.examp...nemitter  I     receive
   emitter/JSAPP  com.examp...nemitter  I     receive
   emitter/JSAPP  com.examp...nemitter  I     MyPageOne aboutToAppear
   emitter/JSAPP  com.examp...nemitter  I     receive
   emitter/JSAPP  com.examp...nemitter  I     receive
   emitter/JSAPP  com.examp...nemitter  I     receive
   ```
3. 通过设置页面销毁时移除监听或监听单次事件，查看日志发现监听触发多次监听的问题已不存在。

### 分析结论

事件监听延迟的核心原因是**重复订阅事件或未及时移除监听器**，导致同一事件触发时执行了过多冗余的回调函数。具体原因为：

* **监听器未清理**：页面跳转时未在组件卸载生命周期中调用emitter.off()，导致旧监听器残留。多次操作后，相同事件会触发所有历史监听器，回调堆积导致延迟。
* **单次事件误用多次监听**：若事件为一次性操作（如页面初始化数据加载），但监听器未设置为单次触发emitter.once()，则每次跳转都会新增监听器，形成冗余。

### 修改建议

针对一次性操作，使用一次性监听emitter.once()代替emitter.on()，并在页面销毁时执行emitter.off()。

## Emitter刷新UI失败问题

### 问题现象

在使用Emitter的过程中，将Emitter的订阅和取消都封装在class中，通过new实例来调用。Emitter订阅callback后，发送Emitter事件，参数会发生变化，但是ui并没有实际刷新。代码如下：

```ts
import { emitter } from '@kit.BasicServicesKit'

export class BaseA {
  static MESSAGE_ONE = "1"
  static MESSAGE_TWO = "2"
  number1: number = 0
  number2: number = 0
  register1() {
    emitter.on(BaseA.MESSAGE_ONE, this.callback1)
  }
  register2() {
    emitter.on(BaseA.MESSAGE_TWO, () => this.callback2())
  }
  private callback1 = () => {
    this.number1 += 1
  }
  private callback2() {
    this.number2 += 1
  }
}

@Entry
@Component
struct EmitterTestPage {
  viewModel: BaseA = new BaseA()

  build() {
    Column({ space: 10 }) {
      Text("callback1:" + this.viewModel.number1.toString())
        .fontSize(18)
        .fontColor('#f00')
        .margin({ top: 20 })
      Text("callback2:" + this.viewModel.number2.toString())
        .fontSize(18)
        .fontColor('#0f0')
        .margin({ top: 20 })
      Button('发送消息，直接更新').onClick(() => {
        this.viewModel.number1 += 1
        this.viewModel.number2 += 1
      })
      Button('在viewmodel订阅消息第一种方式').onClick(() => {
        this.viewModel.register1()
      })
      Button('在viewmodel订阅消息第二种方式').onClick(() => {
        this.viewModel.register2()
      })
      Button('发送消息，更新MessageOne')
        .onClick(() => {
          emitter.emit(BaseA.MESSAGE_ONE)
        })
      Button('发送消息，更新MessageTwo')
        .onClick(() => {
          emitter.emit(BaseA.MESSAGE_TWO)
        })
    }.margin({ top: 20 })
  }
}
```

### 定位过程

1. 判断箭头函数中的this指向是否正确。
2. 分析变量在改变时是否有状态代理。

### 分析结论

因为箭头函数的写法本质上是变量，而变量赋值的时机是构造器刚执行的时机，@Provide将变量包装成状态变量的时机是构造器执行完毕之后，所以箭头函数里拿到的是个裸对象，不具备状态管理的能力。

### 修改建议

* 让箭头函数赋值的逻辑晚于构造器执行逻辑，即在BaseA类中声明一个箭头函数重新赋值的方法registerCallback1，之后在@Provide("BaseA") viewModel: BaseA = new BaseA()执行之后（例如aboutToAppear回调里）调用这个registerCallback1给箭头函数重新赋值。参考demo：

  ```ts
  import { emitter } from "@kit.BasicServicesKit";

  export class BaseA {
    static MESSAGE_ONE = "1";
    static MESSAGE_TWO = "2";
    number1: number = 0;
    number2: number = 0;
    private callback1 = () => {
      this.number1 += 1;
    };

    public registerCallback1() {
      this.callback1 = () => {
        this.number1 += 1;
      };
    };

    register1() {
      emitter.on(BaseA.MESSAGE_ONE, this.callback1);
    };

    register2() {
      emitter.on(BaseA.MESSAGE_TWO, () => this.callback2());
    };

    private callback2() {
      this.number2 += 1;
    };
  };

  @Entry
  @Component
  struct EmitterTestPage {
    @Provide viewModel: BaseA = new BaseA();

    aboutToAppear(): void {
      this.viewModel.registerCallback1();
    }

    build() {
      Column({ space: 10 }) {
        Text("callback1:" + this.viewModel.number1.toString())
          .fontSize(18)
          .fontColor('#f00')
          .margin({ top: 20 })
        Text("callback2:" + this.viewModel.number2.toString())
          .fontSize(18)
          .fontColor('#0f0')
          .margin({ top: 20 })
        Button('发送消息，直接更新')
          .onClick(() => {
            this.viewModel.number1 += 1;
            this.viewModel.number2 += 1;
          })
        Button('在viewmodel订阅消息第一种方式')
          .onClick(() => {
            this.viewModel.register1();
          })
        Button('在viewmodel订阅消息第二种方式')
          .onClick(() => {
            this.viewModel.register2();
          })
        Button('发送消息，更新MessageOne')
          .onClick(() => {
            emitter.emit(BaseA.MESSAGE_ONE);
          })
        Button('发送消息，更新MessageTwo')
          .onClick(() => {
            emitter.emit(BaseA.MESSAGE_TWO);
          })
      }
      .margin({ top: 20 })
      .alignItems(HorizontalAlign.Center)
      .width('100%')
    }
  }
  ```
* 使用@ObservedV2和@Trace将number1包装成状态变量，这样当number1赋值时会直接被包装成状态变量，之后对number1的修改就都能触发状态管理。参考demo：

  ```ts
  import { emitter } from "@kit.BasicServicesKit";

  @ObservedV2
  export class BaseA {
    static MESSAGE_ONE = "1";
    static MESSAGE_TWO = "2";
    @Trace number1: number = 0;
    @Trace number2: number = 0;
    private callback1 = () => {
      this.number1 += 1;
    };

    register1() {
      emitter.on(BaseA.MESSAGE_ONE, this.callback1);
    };

    register2() {
      emitter.on(BaseA.MESSAGE_TWO, () => this.callback2());
    };

    private callback2() {
      this.number2 += 1;
    };
  };

  @Entry
  @Component
  struct EmitterTestPage {
    viewModel: BaseA = new BaseA();

    build() {
      Column({ space: 10 }) {
        Text("callback1:" + this.viewModel.number1.toString())
          .fontSize(18)
          .fontColor('#f00')
          .margin({ top: 20 })
        Text("callback2:" + this.viewModel.number2.toString())
          .fontSize(18)
          .fontColor('#0f0')
          .margin({ top: 20 })
        Button('发送消息，直接更新')
          .onClick(() => {
            this.viewModel.number1 += 1;
            this.viewModel.number2 += 1;
          })
        Button('在viewmodel订阅消息第一种方式')
          .onClick(() => {
            this.viewModel.register1();
          })
        Button('在viewmodel订阅消息第二种方式')
          .onClick(() => {
            this.viewModel.register2();
          })
        Button('发送消息，更新MessageOne')
          .onClick(() => {
            emitter.emit(BaseA.MESSAGE_ONE);
          })
        Button('发送消息，更新MessageTwo')
          .onClick(() => {
            emitter.emit(BaseA.MESSAGE_TWO);
          })
      }
      .margin({ top: 20 })
      .alignItems(HorizontalAlign.Center)
      .width('100%')
    }
  }
  ```
