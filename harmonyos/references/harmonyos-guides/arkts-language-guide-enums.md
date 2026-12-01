---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-language-guide-enums
title: 枚举
breadcrumb: 指南 > 基础入门 > 学习ArkTS语言 > ArkTS语法 > 枚举
category: harmonyos-guides
scraped_at: 2026-12-01T17:18:58+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:c9b3475720e65ffed83155cfa6a03e369a106f075ad6d7d2b9f88974d220c1f5
---

枚举（Enum）是一种用户自定义类型，包含一组有限的、命名的常量值。枚举的主要用途是将魔术数字或字符串替换为有意义的名字，使代码更清晰可读、更易维护。

## 枚举的定义和使用

ArkTS支持数值枚举和字符串枚举两种形式。

### 简单枚举的定义

枚举通过enum关键字定义，例如：

```typescript
// 枚举定义
enum Direction {
  Up,
  Down,
  Left,
  Right
}
let direction: Direction = Direction.Up;
```

这里定义了枚举类型Direction，它包含四个枚举成员Up、Down、Left和Right。

这些枚举成员通过限定名访问，如Direction.Up。

枚举的使用方式如下：

```typescript
// 枚举作为函数参数
function declarationMove(direction: Direction): void {
  switch (direction) {
    case Direction.Up:
      console.info('向上');
      break;
    case Direction.Down:
      console.info('向下');
      break;
    case Direction.Left:
      console.info('向左');
      break;
    case Direction.Right:
      console.info('向右');
      break;
  }
}

declarationMove(Direction.Up);  // 向上
```

## 带关联值的枚举

枚举成员可显式指定数值或字符串作为关联值，用于序列化、持久化或与外部接口对接。

### 数值枚举

未显式赋值的成员会自动获得递增的数值，从0开始或从上一个显式值继续递增。

```typescript
// 数值枚举自动递增
enum AutoNumberEnum {
  First,    // 0（自动）
  Second,   // 1（自动）
  Third,    // 2（自动）
  Custom = 10,
  Fourth,   // 11（从Custom继续）
  Fifth     // 12
}
```

### 字符串枚举

字符串枚举必须对每一个枚举成员显式指定关联值。相比数值枚举，字符串枚举的成员值以可读的字符串表示，适用于日志输出、数据序列化等场景。

```typescript
enum StringEnum {
  A = 'A',
  B = 'B',
  C = 'C'
}
```

### 关联值类型约束

在同一枚举中，所有枚举成员的关联值类型必须保持一致，混用字符串与数值会导致编译错误。

```typescript
enum Mixed {
  No = 0,
  Yes = 'YES'  // 编译错误：关联值类型不一致
}
```

### 关联值与枚举成员的映射

数值枚举支持通过关联值获取枚举成员的名称，而字符串枚举不支持这种使用方式。

```typescript
enum BiUserRole {
  Admin = 100,
  Moderator = 200,
  User = 300
}

let biRole: BiUserRole = BiUserRole.Admin;     // 100
let biRoleName: string = BiUserRole[100];      // 'Admin'

function getBiRoleName(roleId: number): string | undefined {
  return BiUserRole[roleId];
}

console.info(`${getBiRoleName(100)}`);  // 'Admin'
console.info(`${getBiRoleName(200)}`);  // 'Moderator'
```

### 枚举成员作为字面量类型使用

枚举成员是一种字面量类型，可用于将变量或参数的取值限定为某个具体的枚举成员，不同成员的字面量类型互不兼容；也可以通过联合类型组合多个成员，限定取值范围。

```typescript
// 枚举成员是一种字面量类型
enum LitDirection {
  Left,
  Right,
  Up,
  Down
}

// 将变量取值限定为具体的枚举成员
let litUp: LitDirection.Up = LitDirection.Up;
console.info(`${litUp}`);  // 2

// 不同成员的字面量类型互不兼容
let litDown: LitDirection.Down = LitDirection.Down;
// litUp = litDown;  // 编译错误：类型不匹配

// 枚举成员联合类型，限定参数取值范围
type LitHorizontal = LitDirection.Left | LitDirection.Right;

function moveLitHorizontal(dir: LitHorizontal): void {
  console.info(`水平移动: ${dir}`);
}

moveLitHorizontal(LitDirection.Left);  // 水平移动: 0
// moveLitHorizontal(LitDirection.Up);  // 编译错误：类型不匹配
```

## const enum

const enum在编译时内联成员值，不生成运行时枚举对象。ArkTS支持const enum。但需注意：跨项目共享时（通过.d.ts文件）存在版本依赖风险，const enum的成员值在编译时被内联到消费方的代码中，若源定义变更，消费方需重新编译才能获取新值。推荐项目内部使用const enum，跨项目共享时使用普通枚举。

```typescript
const enum CeConstDirection {
  Up,
  Down
}

let constDir: CeConstDirection = CeConstDirection.Up;
console.info(`${constDir}`); // 0
```

使用普通枚举替代const enum，可避免跨项目陷阱：

```typescript
enum CeDirection {
  Up = 0,
  Down = 1
}

let dir: CeDirection = CeDirection.Up;
console.info(`${dir}`);  // 0
```

## 枚举的使用场景

使用枚举替代魔术字符串/数值，提升代码可读性和可维护性。

```typescript
// 反例：使用魔术字符串
function getStatusLabel(status: string): string {
  if (status === 'pending') {
    return '待处理';
  } else if (status === 'active') {
    return '激活';
  } else if (status === 'completed') {
    return '已完成';
  }
  return '未知';
}

// 推荐：使用枚举
enum OrderStatus {
  Pending = 'pending',
  Active = 'active',
  Completed = 'completed'
}

function getStatusLabelEnum(status: OrderStatus): string {
  switch (status) {
    case OrderStatus.Pending:
      return '待处理';
    case OrderStatus.Active:
      return '激活';
    case OrderStatus.Completed:
      return '已完成';
    default:
      return '未知';
  }
}

// 反例：使用魔术数值
function getErrorCode(code: number): string {
  if (code === 404) {
    return 'Not Found';
  } else if (code === 401) {
    return 'Unauthorized';
  }
  return 'Unknown';
}

// 推荐：使用枚举
enum HttpErrorCode {
  NotFound = 404,
  Unauthorized = 401
}

function getErrorCodeEnum(code: HttpErrorCode): string {
  switch (code) {
    case HttpErrorCode.NotFound:
      return 'Not Found';
    case HttpErrorCode.Unauthorized:
      return 'Unauthorized';
    default:
      return 'Unknown';
  }
}
```
