---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/async-concurrency-overview
title: 异步并发 (Promise和async/await)
breadcrumb: 指南 > 应用框架 > ArkTS（方舟编程语言） > ArkTS并发 > 异步并发 (Promise和async/await)
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:38+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:a502292e74689145b4a3bf3a11b42795bb93f9424a6b39aec0a660f1cfff7ebe
---

Promise和async/await是标准的JS异步语法，提供异步并发能力。异步代码执行时会被挂起，在异步操作完成后恢复执行，确保同一时间只有一段代码在运行。以下是典型的异步并发使用场景：

* I/O非阻塞操作：网络请求、文件读写、定时器等。
* 任务轻量且无CPU阻塞：单次任务执行时间短。
* 逻辑依赖清晰：任务有明确的顺序或并行关系。

异步并发是一种编程语言的特性，允许程序在执行某些操作时不必等待其完成，可以继续执行其他异步代码。

## Promise

Promise是一种用于处理异步操作的对象，可将异步操作转换为类似同步操作的风格，便于代码编写和维护。Promise通过状态机制管理异步操作的不同阶段，有三种状态：pending（进行中）、fulfilled（已完成，也叫resolved）和rejected（已拒绝）。创建后处于pending状态，异步操作完成后转换为fulfilled或rejected状态。

Promise状态不可逆（pending转换成fulfilled/rejected后不可再变）

Promise提供了then()、catch()、finally()方法来注册回调函数，以处理异步操作的成功或失败结果。当Promise状态改变时，回调函数会被加入微任务队列等待执行。事件循环每执行完一个宏任务，都会先清空微任务队列，再开始执行下一个宏任务。因此微任务总是紧跟其所属宏任务执行，从而保证回调函数被及时、有序地异步调度。

最基本的用法是通过构造函数实例化一个Promise对象，传入一个带有两个参数的函数，称为executor函数。executor函数接收两个参数：resolve和reject，分别表示异步操作成功和失败时的回调函数。

例如，以下代码创建了一个Promise对象并模拟了一个异步操作：

```typescript
const promise: Promise<number> = new Promise((resolve: Function, reject: Function) => {
  setTimeout(() => {
    const randomNumber: number = Math.random();
    if (randomNumber > 0.5) {
      resolve(randomNumber);
    } else {
      reject(new Error('Random number is too small'));
    }
  }, 1000);
})
```

在上述代码中，setTimeout函数模拟了一个异步操作，1秒后生成一个随机数。如果随机数大于0.5，调用resolve回调函数并传递该随机数；否则调用reject回调函数并传递一个错误对象。

Promise还可以使用finally注册回调函数，无论Promise最终状态如何（fulfilled或rejected），都会执行该回调函数。例如：

```typescript
import { BusinessError } from '@kit.BasicServicesKit';

// ...
  /*
   * Promise对象创建后，可以使用then方法和catch方法指定fulfilled状态和rejected状态的回调函数。
   * then方法可接受两个参数，一个处理fulfilled状态的函数，另一个处理rejected状态的函数。
   *
   * 只传一个参数则表示当Promise对象状态变为fulfilled时，then方法会自动调用这个回调函数，并将Promise对象的结果作为参数传递给它。
   * 使用catch方法注册一个回调函数，用于处理“失败”的结果，即捕获Promise的状态改变为rejected状态或操作失败抛出的异常。
   */
  // 使用then方法定义成功和失败的回调
  promise.then((result: number) => {
    console.info(`Succeeded in getting number, number is ${result}`); // 成功时执行
  }, (error: BusinessError) => {
    console.error(`Failed to get number. Code: ${error.code}, message: ${error.message}`); // 失败时执行
  });

  // 使用then方法定义成功的回调，catch方法定义失败的回调，finally方法定义任务结束后的回调
  promise.then((result: number) => {
    console.info(`Succeeded in getting number, number is ${result}`); // 成功时执行
  }).catch((error: BusinessError) => {
    console.error(`Failed to get number. Code: ${error.code}, message: ${error.message}`); // 失败时执行
  }).finally(() => {
    // 无论成功与否，任务结束后执行
    console.info('Promise execution finished.');
  });
```

在上述代码中，then方法的回调函数接收Promise对象的成功结果，并输出至控制台。如果Promise对象进入rejected状态，catch方法的回调函数接收错误对象，并输出至控制台。

**说明** 

当Promise被reject且未通过catch方法处理时，会触发globalUnhandledRejectionDetected事件。可使用[errorManager.on('globalUnhandledRejectionDetected')](../harmonyos-references/js-apis-app-ability-errormanager.md#errormanageronglobalunhandledrejectiondetected18)接口监听该事件，以全局捕获未处理的Promise reject。

## async/await

async/await是用于处理异步操作的Promise语法糖，使编写异步代码更加简单和易读。使用async关键字声明异步函数，并使用await关键字等待Promise的解析（fulfilled或rejected），以同步方式编写异步操作的代码。

async函数返回Promise对象，实现异步操作。函数内部可包含零个或多个await关键字，await会暂停执行，直到关联的Promise完成状态转换（fulfilled或rejected）。若函数执行过程中抛出异常，该异常将直接触发返回的Promise进入rejected状态，错误对象可通过catch方法或then的第二个回调参数捕获。

下面是一个使用async/await的示例，模拟同步方法执行异步操作的场景，3秒后返回一个字符串。

```typescript
async function myAsyncFunction(): Promise<string> {
  const result: string = await new Promise((resolve: Function) => {
    setTimeout(() => {
      resolve('Hello, world!');
    }, 3000);
  });
  console.info(result); // 输出： Hello, world!
  return result;
}

@Entry
@Component
struct PromiseAsyncAwait {
  @State message: string = 'Hello World';

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
          .onClick(async () => {
            let res: string = await myAsyncFunction();
            console.info(`Result is:  ${res}`);
            this.message = 'success';
          })
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

在上述示例代码中，使用await等待Promise解析，并存储在result变量中。

需要注意的是，等待异步操作时，需将操作放在async函数中，并搭配await使用，且await关键字只在async函数内有效（只能在async函数内使用）。同时也可使用try/catch块来捕获异常。

```typescript
async function myAsyncFunction(): Promise<void> {
  try {
     const result: string = await new Promise((resolve: Function) => {
        resolve('Hello, world!');
     });
  } catch (e) {
     console.error(`Get exception: ${e}`);
  }
}
```
