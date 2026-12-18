---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-language-guide-advanced-operators
title: 高级运算符
breadcrumb: 指南 > 基础入门 > 学习ArkTS语言 > ArkTS语法 > 高级运算符
category: harmonyos-guides
scraped_at: 2026-12-19T07:26:57+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:b3815e9d53473880071bde9c141f7dfdd49f6b1eaeca1983b493a45ccbd62a09
---

在[基本运算符](arkts-language-guide-basic-operators.md)一章中介绍了赋值、算术、比较、逻辑等常用运算符。本章进一步介绍位运算符、复合赋值运算符（算术类与位运算类）、逻辑赋值运算符、类型判断运算符、展开与剩余运算符，以及运算符的优先级和结合性。

## 位运算符

位运算符直接操作整数的二进制位，常用于权限标志位管理、数据压缩、加密解密和性能敏感的数学计算。例如，用按位或组合权限（READ | WRITE）、用按位与检查权限（flags & READ）、用按位异或切换标志（flags ^ TOGGLE）。位运算在底层开发和系统编程中广泛使用，日常业务逻辑中较少直接使用。

### 按位与运算符 (&)

按位与运算符对两个整数的每一位执行逻辑与操作，仅当对应位都为1时结果为1。

```typescript
let a: number = 5;   // 二进制: 0101
let b: number = 3;   // 二进制: 0011
let bitAndResult: number = a & b;  // 二进制: 0001 (十进制: 1)

// 使用场景：检查标志位
const READ: number = 0b001;
const WRITE: number = 0b010;
const EXECUTE: number = 0b100;

let permission: number = 0b110;  // 可写可执行

let canRead: boolean = (permission & READ) !== 0;
let canWrite: boolean = (permission & WRITE) !== 0;
let canExecute: boolean = (permission & EXECUTE) !== 0;

console.info(`读取: ${canRead}`);      // false
console.info(`写入: ${canWrite}`);     // true
console.info(`执行: ${canExecute}`);   // true

// 清除标志位
permission = permission & ~WRITE;  // 清除写入权限
```

### 按位或运算符 (|)

按位或运算符对两个整数的每一位执行逻辑或操作，只要对应位有1则结果为1。

```typescript
let bitOrA: number = 5;   // 二进制: 0101
let bitOrB: number = 3;   // 二进制: 0011
let bitOrResult: number = bitOrA | bitOrB;  // 二进制: 0111 (十进制: 7)

// 使用场景：设置标志位
const BOLD: number = 0b001;
const ITALIC: number = 0b010;
const UNDERLINE: number = 0b100;

let style: number = 0;
style = style | BOLD | ITALIC;  // 设置加粗和斜体

// 组合多个标志
let fullStyle: number = BOLD | ITALIC | UNDERLINE;  // 0b111
```

### 按位异或运算符 (^)

按位异或运算符对两个整数的每一位执行异或操作，对应位不同时结果为1。

```typescript
let bitXorA: number = 5;   // 二进制: 0101
let bitXorB: number = 3;   // 二进制: 0011
let bitXorResult: number = bitXorA ^ bitXorB;  // 二进制: 0110 (十进制: 6)

// 使用场景：切换标志位
let bitXorFlags: number = 0b101;
bitXorFlags = bitXorFlags ^ 0b001;  // 切换第0位: 0b100
bitXorFlags = bitXorFlags ^ 0b001;  // 再次切换第0位: 0b101

// 简单加密
let data: number = 42;
let key: number = 123;
let encrypted: number = data ^ key;
let decrypted: number = encrypted ^ key;
console.info(`${decrypted === data}`);  // true
```

### 按位非运算符 (~)

按位非运算符对整数的每一位执行取反操作，将0变为1、将1变为0。

```typescript
let bitNotA: number = 5;   // 二进制: 0101
let bitNotResult: number = ~bitNotA;  // 二进制: ...11111010 (十进制: -6)

// 公式: ~x = -(x + 1)
console.info(`${~5}`);   // -6
console.info(`${~(-6)}`); // 5

// 使用场景：清除标志位
const FLAG: number = 0b010;
let bitNotValue: number = 0b111;
bitNotValue = bitNotValue & ~FLAG;  // 清除第1位: 0b101
```

### 左移运算符 (<<)

左移运算符将整数的二进制位向左移动指定位数，相当于乘以2的幂次。位运算先将操作数按ToInt32规则转为32位有符号整数，且移位数按32取模（如x << 32等同于x << 0），上述等价关系仅在该前提下成立。

```typescript
let lshiftA: number = 5;   // 二进制: 0101
let lshiftResult: number = lshiftA << 2;  // 二进制: 010100 (十进制: 20)

// 左移n位相当于乘以2^n
console.info(`${5 << 1}`);  // 10 (5 * 2)
console.info(`${5 << 2}`);  // 20 (5 * 4)
console.info(`${5 << 3}`);  // 40 (5 * 8)

// 使用场景：快速乘法
let base: number = 10;
let doubled: number = base << 1;   // 20
let quadrupled: number = base << 2;  // 40
```

### 右移运算符 (>>)

右移运算符将整数的二进制位向右移动指定位数，相当于除以2的幂次。与左移相同，操作数先按ToInt32规则转为32位有符号整数，移位数按32取模；在该前提下，右移n位相当于除以2^n并向负无穷取整。

```typescript
let rshiftA: number = 20;  // 二进制: 010100
let rshiftResult: number = rshiftA >> 2;  // 二进制: 0101 (十进制: 5)

// 右移n位相当于除以2^n（向下取整）
console.info(`${20 >> 1}`);  // 10
console.info(`${20 >> 2}`);  // 5
console.info(`${20 >> 3}`);  // 2

// 负数右移
let neg: number = -20;
console.info(`${neg >> 2}`);  // -5

// 使用场景：快速除法
let total: number = 100;
let half: number = total >> 1;  // 50
let quarter: number = total >> 2;  // 25
```

### 无符号右移运算符 (>>>)

无符号右移运算符将整数二进制位向右移动，左侧补零。与>>的区别：>>保留符号位（负数左侧补1），>>>无论正负左侧都补零。常见用途是通过>>> 0将浮点数按ToUint32取模转为32位无符号整数值，结果仍为number类型。

```typescript
let rshiftA2: number = 20;  // 二进制: 010100
let rshiftResult2: number = rshiftA2 >>> 2;  // 二进制: 0101 (十进制: 5)

// 对正数与 >> 效果相同
console.info(`${20 >> 2}`);   // 5
console.info(`${20 >>> 2}`);  // 5

// 对负数的处理不同
let rshiftNeg: number = -20;  // 二进制: ...11101100
console.info(`${rshiftNeg >> 2}`);    // -5（保留符号位）
console.info(`${rshiftNeg >>> 2}`);   // 1073741819（符号位变成0）

// 使用场景：转换为无符号整数
function toUnsigned(value: number): number {
  return value >>> 0;
}
```

## 复合赋值运算符

复合赋值运算符将二元运算与赋值合并为单步操作，等价于variable = variable op expression的简写，涵盖算术类（+=、-=、\*=、/=、%=、\*\*=）与位运算类（&=、|=、^=、<<=、>>=、>>>=）。

### 算术复合赋值

算术复合赋值将算术运算与赋值合并，常用于累计、拼接等场景。

```typescript
// 加法赋值
let total: number = 100;
total += 50;  // 150

// 字符串拼接赋值
let compoundMessage: string = 'Hello';
compoundMessage += ' World';  // 'Hello World'

// 减法赋值
let balance: number = 1000;
balance -= 200;  // 800

// 乘法赋值
let price: number = 10;
price *= 2;  // 20

// 除法赋值
let amount: number = 100;
amount /= 4;  // 25

// 取模赋值
let compoundValue: number = 17;
compoundValue %= 5;  // 2

// 指数赋值
let compoundBase: number = 2;
compoundBase **= 4;  // 16
```

### 位运算复合赋值

位运算复合赋值包括&=（按位与赋值）、|=（按位或赋值）、^=（按位异或赋值）、<<=（左移赋值）、>>=（右移赋值）、>>>=（无符号右移赋值），将位运算结果直接赋值给左操作数。

```typescript
let compoundFlags: number = 0b1010;

// 按位与赋值
compoundFlags &= 0b1100;  // compoundFlags = compoundFlags & 0b1100 = 0b1000

// 按位或赋值
compoundFlags |= 0b0011;  // compoundFlags = compoundFlags | 0b0011 = 0b1011

// 按位异或赋值
compoundFlags ^= 0b0001;  // compoundFlags = compoundFlags ^ 0b0001 = 0b1010

// 左移赋值
let compoundValue: number = 5;
compoundValue <<= 2;  // compoundValue = compoundValue << 2 = 20

// 右移赋值
compoundValue >>= 1;  // compoundValue = compoundValue >> 1 = 10

// 无符号右移赋值
compoundValue >>>= 1;  // compoundValue = compoundValue >>> 1 = 5
```

## 逻辑赋值运算符

逻辑赋值运算符（??=、||=、&&=）将逻辑运算与赋值合并，语义与对应的??、||、&&一致，并保留其短路特性——右侧表达式仅在需要赋值时才会求值。其求值沿袭JavaScript的truthy/falsy概念：false、0、-0、NaN、''（空字符串）、null、undefined在布尔上下文中被视为falsy值，其余值均为truthy值，[基本运算符](arkts-language-guide-basic-operators.md)中的逻辑运算符与空值合并运算符同样以此为基础。

* a ??= b：仅当a为null或undefined时，才将b赋给a。
* a ||= b：仅当a为falsy值时，才将b赋给a。
* a &&= b：仅当a为truthy值时，才将b赋给a。

```typescript
// ??= 仅在左侧为null或undefined时赋值
let configValue: string | null = null;
configValue ??= 'default';  // "default"（原值为null，执行赋值）

let timeout: number | null = 0;
timeout ??= 3000;  // 0（0是有效值，不执行赋值）

// ||= 仅在左侧为falsy值时赋值
let label: string = '';
label ||= 'unnamed';  // "unnamed"（''是falsy值，执行赋值）

// &&= 仅在左侧为truthy值时赋值
let logicalCount: number = 10;
logicalCount &&= logicalCount * 2;  // 20（10是truthy值，执行赋值）

// 短路特性：左侧条件不满足时，右侧表达式不会执行
let cache: string | null = 'cached';
function loadFromDisk(): string {
  console.info('执行磁盘读取');
  return 'loaded';
}
cache ??= loadFromDisk();  // "cached"（不为null，loadFromDisk不执行）
```

## 类型判断运算符

类型判断运算符typeof和instanceof在运行时检查值的实际类型，常用于构成类型守卫，在条件分支中将联合类型收窄为具体类型：

* typeof value === 'string'：判断value是否为string类型（同理可判断number、boolean等基本类型）。
* pet instanceof Dog：判断pet是否为Dog类的实例。

类型判断与类型守卫的详细用法见[类型系统](arkts-language-guide-types.md#类型守卫)。

## 展开与剩余运算符

同一个...记号按出现位置分为两种运算符：出现在数组字面量或调用实参中是展开运算符，出现在函数形参末位是剩余参数运算符。

### 数组展开运算符

数组展开运算符（...）把数组元素就地铺开到数组字面量或实参列表中，常用于复制、合并数组和向剩余参数传参。ArkTS只支持展开数组、Array子类与TypedArray，且仅用于传给剩余参数、复制数组到数组字面量两类场景，不支持对象展开。

```typescript
// 展开数组元素
let spreadArr1: number[] = [1, 2, 3];
let spreadArr2: number[] = [4, 5, 6];

// 合并数组
let merged: number[] = [...spreadArr1, ...spreadArr2];
console.info(`${merged.join(', ')}`);  // 1, 2, 3, 4, 5, 6

// 在任意位置插入
let inserted: number[] = [0, ...spreadArr1, 4];
console.info(`${inserted.join(', ')}`);  // 0, 1, 2, 3, 4

// 复制数组
let spreadCopied: number[] = [...spreadArr1];
console.info(`${spreadCopied.join(', ')}`);  // 1, 2, 3

// 作为函数参数：被展开数组应传给剩余参数
function spreadSum(...values: number[]): number {
  let spreadTotal: number = 0;
  for (let value of values) {
    spreadTotal += value;
  }
  return spreadTotal;
}

let numbers: number[] = [1, 2, 3];
let spreadTotal: number = spreadSum(...numbers);  // 6

// 展开与数组方法结合
let spreadMax: number = Math.max(...spreadArr1);  // 3
let min: number = Math.min(...spreadArr2);  // 4
```

### 剩余参数运算符

剩余参数运算符（...）用于处理不定数量的参数。ArkTS不支持解构赋值（包括数组/对象解构），无法通过解构配合剩余元素的方式提取数组元素。需要用下标访问与slice()方法手动提取，写法见下方示例。

```typescript
// 函数参数中的剩余参数
function sumAll(...numbers: number[]): number {
  let total: number = 0;
  for (const num of numbers) {
    total += num;
  }
  return total;
}

console.info(`${sumAll(1, 2, 3, 4, 5)}`);  // 15

// 与固定参数结合
function greet(greeting: string, ...names: string[]): string {
  return `${greeting}, ${names.join(', ')}!`;
}

console.info(`${greet('Hello', 'Alice', 'Bob', 'Charlie')}`);  // Hello, Alice, Bob, Charlie!

// 数组解构剩余元素的限制与替代写法
let arr: number[] = [1, 2, 3, 4, 5];
// ArkTS不支持解构赋值（包括数组/对象解构），需要手动提取
let first: number = arr[0] ?? 0;
let rest: number[] = arr.slice(1);
console.info(`${first}`);  // 1
console.info(`${rest.join(', ')}`);   // 2, 3, 4, 5

// 函数参数收集
function restProcess(first: string, second: string, ...remaining: string[]): void {
  console.info(`First: ${first}`);
  console.info(`Second: ${second}`);
  console.info(`Remaining: ${remaining.join(', ')}`);
}

restProcess('a', 'b', 'c', 'd', 'e');
// First: a
// Second: b
// Remaining: c, d, e
```

## 运算符的优先级和结合性

运算符优先级决定不同运算符的求值顺序，结合性决定同级运算符的求值方向（从左到右或从右到左）。下表汇总了ArkTS常见运算符的优先级与结合性，自上而下优先级由高到低。表中涵盖本章介绍的位运算符、类型判断运算符、复合赋值运算符、逻辑赋值运算符，以及[基本运算符](arkts-language-guide-basic-operators.md)中介绍的常用运算符：

| 优先级 | 运算符 | 说明 | 结合性 |
| --- | --- | --- | --- |
| 1 | () | 括号分组 | — |
| 2 | .、[]、?. | 成员访问、可选链 | 从左到右 |
| 3 | ++、--（后置）、!（后置） | 后置递增、后置递减、非空断言 | — |
| 4 | !、~、typeof、+、-（一元）、++、--（前置） | 一元运算符 | 从右到左 |
| 5 | \*\* | 指数 | 从右到左 |
| 6 | \*、/、% | 乘法、除法、取余 | 从左到右 |
| 7 | +、- | 加法、减法 | 从左到右 |
| 8 | <<、>>、>>> | 位移 | 从左到右 |
| 9 | <、<=、>、>=、instanceof | 关系比较、instanceof类型判断 | 从左到右 |
| 10 | ===、!==、==、!= | 相等比较 | 从左到右 |
| 11 | & | 按位与 | 从左到右 |
| 12 | ^ | 按位异或 | 从左到右 |
| 13 | | | 按位或 | 从左到右 |
| 14 | && | 逻辑与 | 从左到右 |
| 15 | ||、?? | 逻辑或、空值合并 | 从左到右 |
| 16 | ?: | 三元条件 | 从右到左 |
| 17 | =、+=、-=、\*=、/=、%=、\*\*=、&=、|=、^=、<<=、>>=、>>>=、??=、||=、&&= | 赋值、复合赋值 | 从右到左 |

同级运算符按结合性确定求值方向，例如10 - 5 - 2从左到右计算，等价于(10 - 5) - 2。本章新介绍的按位运算符&、^、|位于相等比较与逻辑运算符之间，且优先级依次降低，例如flags & MASK !== 0会解析为flags & (MASK !== 0)，检查标志位时应写成(flags & MASK) !== 0。??不能与&&、||直接混用，必须使用括号分组。复杂表达式建议使用括号明确优先级，避免依赖默认规则导致歧义：

```typescript
let precA: number = 5;
let precB: number = 3;
let precC: number = 10;
let precD: number = 2;
let precInput: string | null = 'hello';
// 使用括号明确优先级
let precResult: number = (precA + precB) * (precC - precD);
let valid: boolean = (precA > precB) && (precC < precD);
let precValue: string = (precInput ?? 'default') + ' suffix';
```
