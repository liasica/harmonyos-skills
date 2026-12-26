---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-high-performance-programming
title: ArkTS高性能编程实践
breadcrumb: 指南 > 基础入门 > 学习ArkTS语言 > ArkTS高性能编程实践
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:32+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:5188dfe7a0c228302a162598ecb81ce0a5e373cf73d079f07d8760addf62f005
---

## 概述

本文提供应用性能敏感场景下的高性能编程建议，帮助开发者编写高性能应用。高性能编程实践是在开发过程中总结的一些高性能写法和建议。在实现业务功能时，应同步思考并理解高性能写法的原理，并将其应用于代码逻辑中。关于ArkTS编程规范，请参考[ArkTS编程规范](arkts-coding-style-guide.md)。

## 声明与表达式

### 使用const声明不变的变量

不变的变量推荐使用const声明。

```typescript
const index = 10000; // 该变量在后续过程中未发生改变，建议声明成常量
```

### number类型变量避免整型和浮点型混用

针对number类型，运行时在优化时会区分整型和浮点型数据。建议避免在初始化后改变数据类型。

```typescript
let intNum = 1;
intNum = 1.1;  // 该变量在声明时为整型数据，建议后续不要赋值浮点型数据

let doubleNum = 1.1;
doubleNum = 1;  // 该变量在声明时为浮点型数据，建议后续不要赋值整型数据
```

### 数值计算避免溢出

常见的可能导致溢出的数值计算包括如下场景，溢出之后，会导致引擎走入慢速的溢出逻辑分支处理，影响后续的性能。

* 针对加法、减法、乘法、指数运算等运算操作，应避免数值大于INT32\_MAX（2147483647）或小于INT32\_MIN（-2147483648）。
* 针对&（and）、>>>（无符号右移）等运算操作，应避免数值大于INT32\_MAX。

### 循环中常量提取，减少属性访问次数

如果常量在循环中不会改变，可以将其提取到循环外部，减少访问次数。

```typescript
class Time {
  static start: number = 0;
  static info: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12];
}

function getNum(num: number): number {
  let total: number = 348;
  for (let index: number = 0x8000; index > 0x8; index >>= 1) {
    // 此处会多次对Time的info及start进行查找，并且每次查找出来的值是相同的
    total += ((Time.info[num - Time.start] & index) !== 0) ? 1 : 0;
  }
  return total;
}
```

优化后的代码如下，可以将Time.info[num - Time.start]提取为常量，这样可以显著减少属性访问次数，提升性能。

```typescript
class TimeBetter {
  static start: number = 0;
  static info: number[] = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12];
}

function getNumBetter(num: number): number {
  let total: number = 348;
  const info = TimeBetter.info[num - TimeBetter.start];  // 从循环中提取不变量
  for (let index: number = 0x8000; index > 0x8; index >>= 1) {
    if ((info & index) != 0) {
      total++;
    }
  }
  return total;
}
```

### 减少使用ESObject

ESObject主要用于在ArkTS和TS/JS跨语言调用的场景中作为类型标注，在非跨语言场景中使用ESObject标注类型，会引入不必要的跨语言调用，造成额外的性能开销，建议在非跨语言调用的场景下，避免使用ESObject，引入明确的类型进行标注。

优化前的代码示例：

```typescript
// lib.ets
interface TestA {
  sum: number
}

export function getObject(value: number): TestA {
  let obj: TestA = { sum: value };
  return obj;
}

// app.ets
import { getObject } from 'lib';
let obj:ESObject = getObject(123); // Define the accepted type through ESObject.
```

优化后的代码示例：

1. 导出对应的接口类型和方法。

   ```typescript
   export interface TestA {
     sum: number
   }

   export function getObject(value: number): TestA {
     let obj: TestA = { sum: value };
     return obj;
   }
   ```
2. 在使用该方法的文件中引入对应的类型。

   ```typescript
   import { getObject, TestA } from './segment';

   let obj: TestA = getObject(123); // Explicitly introduce the label type
   ```

## 函数

### 建议使用参数传递函数外的变量

使用闭包会造成额外的开销。在性能敏感场景中，建议使用参数传递函数外的变量替代。

```typescript
let arr = [0, 1, 2];

function fooWithout(): number {
  return arr[0] + arr[1];
}

fooWithout();
```

建议使用参数传递函数外部的变量，以替代使用闭包。

```typescript
let arr_ = [0, 1, 2];

function fooWithArray(array: number[]): number {
  return array[0] + array[1];
}

fooWithArray(arr_);
```

### 避免使用可选参数

函数的可选参数表示参数可能为undefined，在函数内部使用该参数时，需要进行非空值的判断，造成额外的开销。

```typescript
function add(left?: number, right?: number): number | undefined {
  if (left != undefined && right != undefined) {
    return left + right;
  }
  return undefined;
}
```

根据业务需求，将函数参数声明为必选参数。考虑使用默认参数。

```typescript
function addWithParams(left: number = 0, right: number = 0): number {
  return left + right;
}
```

## 数组

### 数值数组推荐使用TypedArray

涉及纯数值计算时，推荐使用TypedArray数据结构。

优化前的代码示例：

```typescript
const arr1 = new Array<number>(1, 2, 3);
const arr2 = new Array<number>(4, 5, 6);
let res = new Array<number>(3);
for (let i = 0; i < 3; i++) {
  res[i] = arr1[i] + arr2[i];
}
```

优化后的代码示例：

```typescript
const typedArray1 = Int8Array.from([1, 2, 3]);
const typedArray2 = Int8Array.from([4, 5, 6]);
let res1 = new Array<number>(3);
for (let i = 0; i < 3; i++) {
  res1[i] = typedArray1[i] + typedArray2[i];
}
```

### 避免使用稀疏数组

运行时在分配超过1024大小的数组或稀疏数组时，会采用hash表来存储元素。在该模式下，访问数组元素速度较慢。代码开发时应避免数组变成稀疏数组。

```typescript
// 直接分配100000大小的数组，运行时会处理成用hash表来存储元素
let count = 100000;
let res: number[] = new Array(count).fill(0);

// 创建数组后，直接在9999处赋值，会变成稀疏数组
let result: number[] = [];
result[9999] = 0;
```

### 避免使用联合类型数组

避免使用联合类型数组。避免在数值数组中混合使用整型数据和浮点型数据。

```typescript
let arrNum: number[] = [1, 1.1, 2]; // 数值数组中混合使用整型数据和浮点型数据
let arrUnion: (number | string)[] = [1, 'hello']; // 联合类型数组
```

根据业务需求，将相同类型的数据放在同一数组中。

```typescript
let arrInt: number[] = [1, 2, 3];
let arrDouble: number[] = [0.1, 0.2, 0.3];
let arrString: string[] = ['hello', 'world'];
```

## 模块

### 减少多层间接导出方式

优化前的代码示例：在使用export导出方法时，开发者会使用export ... from 'xxx' 的写法进行变量间接导出。特别地，会有开发者在Index文件中，加载非直接导出的文件。

```typescript
// main: Hap import har file
import { one } from '@har/Index';

// har/Index.ets （one level）
export * from './InnerIndex';
export * from './Utils';
export * from './Logs';
export * from './Service';
export * from './Common';
export * from './Feature';

// InnerIndex.ets (two level)
export * from './ThirdIndex';
export { two } from 'Temp';
export * from './Utils';
export * from './Logs';
export * from './Service';

// ...more level

// LastIndex.ets (N level)
export * from './Utils';
export { three } from 'Temp';
export * from './Numbers';

// Numbers.ets
export const one: number = 1;
```

Numbers文件导出变量one，最终在Index.ets中暴露出去，但例子的实际查找过程为：'@har/Index' -> 'InnerIndex' -> ... -> 'LastIndex' -> 'Numbers'，这些中间层的连接查找都是额外耗时。

推荐写法：在Index.ets等暴露接口的文件中，依赖直接导出变量的文件。

优化后的代码示例：去掉多层的间接export，即在Index.ets中直接export \* from './Numbers'。

```typescript
// main: Hap import har file
import { one } from '@har/Index';

// har/Index.ets
export * from './Numbers'; // only one level

// Numbers.ets
export const one: number = 1;
```

此时，实际查找过程为：'@har/Index' -> 'Numbers'。在解析变量导入导出时，ArkTS模块化会进行两步操作：1.通过模块名查找对应的模块；2.在对应模块中查找原始的导出变量。因此，如果中间层增加，会花费更多的时间查找每个模块，增加依赖解析阶段的耗时。

**注意** 

跳过的中间文件如果有顶层代码等写法，可能会对其他文件的执行产生影响，需修改。具体可参考：[模块加载副作用及优化](../harmonyos-guides-V5/arkts-module-side-effects-V5.md)。

### 减少同文件大量export \*导出方式

export \*对于开发者而言是非常简便的导出方式，尤其在Index文件中使用间接导出时，export \*方式可以让开发者减少维护成本，只需要修改导出和导入文件即可，无需修改间接导出层。

对应地，这种写法在性能上会劣化于具名导出方式，因此，在应用对性能要求较高时，推荐使用具名导出方式。

优化前的代码示例：Index.ets中使用“export \* from '../Numbers'”。

```typescript
// main.ets
import { one } from '@har/Index';

// @har/Index.ets
export * from './Numbers';
export * from './Utils';
export * from './Logs';
export * from './Service';
export * from './Common';
export * from './Feature';

// Numbers.ets
export const one : number = 1;
```

在解析命名空间变量导出时，ArkTS模块化会根据变量名one，去Index文件查找对应的导出名，查找过程为：'main -> @har/Index -> Numbers'，在Numbers中找到导出名为one的变量后，记录这条信息。根据ECMA规范，解析命名空间导出不会在此时退出，而是会返回遍历其他导出，确认不存在非同文件的同名导出，因此，整个查找流程为：'main -> @har/Index -> Numbers -> Utils -> Logs -> Service -> Common -> Feature'，确认没有非同文件的同名导出后，才会判定Numbers的导出是正确的记录。

推荐写法：在Index.ets等暴露接口的文件中，依赖直接导出变量的文件。

优化后的代码示例：Index.ets中使用“export { one } from '.../Numbers'”。

```typescript
// main.ets
import { one } from '@har/Index';

// @har/Index.ets
export { one }  from '../Numbers';  // use named export
export * from './Utils';
export * from './Logs';
export * from './Service';
export * from './Common';
export * from './Feature';

// Numbers.ets
export const one: number = 1;
```

修改为具名导出后，整体查找流程为：'main -> @har/Index -> Numbers'，不再会去继续向下查找，减少耗时。同理，@har/Index.ets文件下其他export \*导出也推荐改用具名导出。

## 异常

### 避免频繁抛出异常

创建异常时会构造异常的栈帧，造成性能损耗。在性能敏感场景下，如for循环语句中，应避免频繁抛出异常。

优化前的代码示例：

```typescript
function div(a: number, b: number): number {
  if (a <= 0 || b <= 0) {
    throw new Error('Invalid numbers.');
  }
  return a / b;
}

function sum(num: number): number {
  let sum = 0;
  try {
    for (let t = 1; t < 100; t++) {
      sum += div(t, num);
    }
  } catch (e) {
    console.info(e.message);
  }
  return sum;
}
```

优化后的代码示例：

```typescript
function divBetter(a: number, b: number): number {
  if (a <= 0 || b <= 0) {
    return NaN;
  }
  return a / b;
}

function sumBetter(num: number): number {
  let sum = 0;
  for (let t = 1; t < 100; t++) {
    // 直接拦截异常场景，避免频繁抛出异常
    if (num <= 0) {
      console.info('Invalid numbers.');
    }
    sum += divBetter(t, num);
  }
  return sum;
}
```
