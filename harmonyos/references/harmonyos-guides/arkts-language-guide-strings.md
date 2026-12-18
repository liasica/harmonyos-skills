---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-language-guide-strings
title: 字符串
breadcrumb: 指南 > 基础入门 > 学习ArkTS语言 > ArkTS语法 > 字符串
category: harmonyos-guides
scraped_at: 2026-12-19T07:26:57+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:84a678d33726086725fb017f203bcf7dc94263b90c4a2d794252e7d6428e5ab9
---

字符串是表示文本数据的基本类型。ArkTS提供丰富的字符串操作方法，支持模板字符串、Unicode处理等功能。

## 字符串字面量

字符串字面量是表示文本数据的基本方式。ArkTS支持三种字符串字面量形式：单引号、双引号和模板字符串，用于表示文本内容（如用户输入、消息、配置值）、定义标识符和名称（如文件路径、API端点）、构建输出信息（如日志、错误消息）以及存储和传递文本数据。

### 字符串声明

字符串可以使用单引号、双引号或反引号声明，推荐使用单引号与本文示例风格保持一致。

```typescript
let single: string = 'Hello';
let double: string = "World";
let template: string = `ArkTS`;
```

单引号是最常用形式，双引号与单引号功能完全相同，仅风格差异，双引号主要用于JSON数据或包含单引号的字符串；模板字符串（反引号）支持插值和多行等更多功能。

### 字符串字面量的特殊字符

特殊字符需要使用转义符表示，包括换行符\n、制表符\t、引号等。

```typescript
let newline: string = 'Line1\nLine2';
let tab: string = 'Column1\tColumn2';
let quote: string = 'It\'s a test';
let backslash: string = 'Path: C:\\Users';
let mixed: string = 'Hello\n\tWorld';
```

### 模板字符串

模板字符串（反引号）是功能最丰富的字符串字面量形式，能够保留原始格式（换行、空格），支持通过${}插入变量和表达式，适合存储长文本（如邮件内容、HTML片段）、编写代码片段（如SQL查询）、格式化报表与文档输出以及构建动态文本（如日志、错误消息）。

模板字符串天然支持多行文本，无需使用转义字符：

```typescript
let multiLine: string = `Line 1
Line 2
Line 3`;

let paragraph: string = `这是一段
跨越多行的
文本内容`;
```

反引号内的换行、缩进和空格都会被保留，格式与显示效果一致，便于阅读和维护。

模板字符串使用${}插入变量和表达式，表达式结果自动转换为字符串：

```typescript
let name: string = 'Alice';
let age: number = 25;

// 变量插值
let interpMessage: string = `Hello, ${name}`;
console.info(`${interpMessage}`);  // 'Hello, Alice'

// 表达式插值
let info: string = `Name: ${name}, Age: ${age}`;
let nextAge: string = `Next year: ${age + 1}`;

// 对象属性插值
interface User {
  name: string;
  email: string;
}

let user: User = { name: 'Bob', email: 'bob@example.com' };
let profile: string = `User: ${user.name} (${user.email})`;
```

插值表达式必须是有效的表达式，不能是复杂语句：

```typescript
// 支持的表达式类型
let a: number = 10;
let b: number = 20;

let arithmetic: string = `${a + b}`;         // '30'
let comparison: string = `${a > b}`;         // 'false'
let logical: string = `${a > 0 && b > 0}`;   // 'true'
let functionCall: string = `${Math.max(a, b)}`; // '20'

// 支持三元运算符
let result: string = `${a > b ? 'greater' : 'less'}`;  // 'less'

// 不支持复杂语句
let invalid: string = `${if (a > b) { 'yes' }}`;  // 编译错误：${} 内只允许表达式，if 是语句不能作为表达式

// 嵌套模板字符串
let outer: string = `Outer: ${`Inner: ${a}`}`;  // 'Outer: Inner: 10'
```

在模板字符串中，${}会触发插值表达式；需要输出字面量${时，须在$前加反斜杠写成\${；反引号需转义以避免提前终止字符串：

```typescript
// 模板字符串保留换行和空格
let code: string = `
function hello() {
  console.info('Hello');
}
`;

// 转义反引号和 ${
let escaped: string = `Price: \${100}`;
let backtick: string = `Use \`backticks\``;
```

## 字符串不可变性

字符串创建后不能被修改，所有操作都会返回新字符串，这是字符串的核心特性。

```typescript
let original: string = 'Hello';

// 方法返回新字符串
let modified: string = original.toUpperCase();
console.info(`${original}`);  // 'Hello'（原字符串不变）
console.info(`${modified}`);  // 'HELLO'

// 不能直接修改字符串内容
original[0] = 'J';  // 编译错误
```

### let声明可重新赋值的绑定

使用let声明可以重新赋值的字符串变量，适用于动态构建内容、运行时更新状态、处理消息以及接收用户输入等场景。

```typescript
let message: string = 'Hello';
message = 'Hello, World';  // 重新赋值

let text: string = '';
text += 'Part 1';
text += ' Part 2';
```

重新赋值和+=拼接都会创建新的字符串对象，字符串对象本身不可变。

### const声明不可重新赋值的绑定

使用const声明不可重新赋值的字符串绑定，确保变量始终指向同一字符串。适用于配置常量（如应用名称、版本号）、固定消息、API端点等不变信息。推荐使用大写命名（如const APP\_NAME），集中定义并添加类型标注，便于管理。

```typescript
const APP_NAME: string = 'MyApp';
const VERSION: string = '1.0.0';

APP_NAME = 'NewApp';  // 编译错误：不能重新赋值
```

## 字符串常用操作

字符串常用操作包括拼接、长度、索引、子字符串、比较、大小写转换、查找、替换、填充和正则匹配等。本文涉及的部分方法来自ES2015及之后的各ES版本，ArkTS均支持。

### 字符串拼接

字符串拼接通过+运算符或模板字符串（...${}...）实现。多变量拼接可使用模板字符串（参见[模板字符串](arkts-language-guide-strings.md#模板字符串)），比连续的+拼接更清晰：

```typescript
let firstName: string = 'John';
let lastName: string = 'Doe';

// 使用 + 运算符
let fullName: string = firstName + ' ' + lastName;  // 'John Doe'

// 使用模板字符串
let templateName: string = `${firstName} ${lastName}`;  // 'John Doe'

// 使用concat方法
let combined: string = firstName.concat(' ', lastName);  // 'John Doe'

// 使用join方法
let parts: string[] = [firstName, lastName];
let joined: string = parts.join(' ');  // 'John Doe'
```

拼接赋值运算符+=将右侧字符串追加到左侧变量，简化拼接代码：

```typescript
let compoundMessage: string = '';

// 使用 += 赋值拼接
compoundMessage += 'Hello';
compoundMessage += ' ';
compoundMessage += 'World';
console.info(`${compoundMessage}`);  // 'Hello World'

// 使用复合赋值
let compoundText: string = 'Part 1';
compoundText += ' Part 2';  // 'Part 1 Part 2'
```

### 字符串长度

字符串length属性返回字符串中UTF-16代码单元的数量，而非字符的数量。多数常用字符（如英文字母、常用汉字）占1个代码单元；部分字符（如emoji表情）在UTF-16中需要由一对相邻的代码单元编码，这样的两个代码单元称为代理项对（surrogate pair）。因此，包含代理项对的字符串，其length值会大于实际的字符数量。

```typescript
let lengthText: string = 'Hello';
let length: number = lengthText.length;  // 5

let empty: string = '';
let emptyLength: number = empty.length;  // 0

let space: string = '   ';
let spaceLength: number = space.length;  // 3

// 多行字符串长度包含换行符
let lengthMultiLine: string = `Line1
Line2`;
let multiLength: number = lengthMultiLine.length;  // 11（含 \n）
```

计算包含复杂Unicode字符的字符串长度时，需考虑代理项对的影响：

```typescript
// 中文字符：每个字符占1个代码单元，length与字符数一致
let multibyteChinese: string = '你好世界';
console.info(`${multibyteChinese.length.toString()}`);  // 4

// Emoji字符：由代理项对编码，1个字符占2个代码单元
let multibyteEmoji: string = '';
console.info(`${multibyteEmoji.length.toString()}`);  // 2

// 使用for...of按码点迭代，正确统计字符数
function countCharacters(text: string): number {
  let count: number = 0;
  for (let char of text) {
    count++;
  }
  return count;
}

console.info(`${countCharacters('你好世界').toString()}`);  // 4
console.info(`${countCharacters('').toString()}`);  // 1（length为2，字符数为1）
```

### 字符串索引

字符串可通过索引或charAt()访问指定位置字符，indexOf()/lastIndexOf()定位子字符串位置。charAt()和索引访问获取单个字符，charCodeAt()获取字符编码。索引访问的静态类型为string，不随索引取值变化；越界索引访问在运行时返回undefined，使用前需判空；charAt()越界时返回空字符串：

```typescript
let indexText: string = 'Hello World';

// 索引访问
let first: string = indexText[0];           // 'H'
let fifth: string = indexText[4];           // 'o'
let last: string = indexText[indexText.length - 1];  // 'd'

// charAt方法
let second: string = indexText.charAt(1);   // 'e'

// 越界访问
let outOfBounds: string = indexText[100];  // 运行时为 undefined，但静态类型为 string
let outOfBounds2: string = indexText.charAt(100);      // ''（空字符串）
```

indexOf()查找子字符串位置，lastIndexOf()从后向前查找：

```typescript
let searchText: string = 'Hello World';

// 查找字符位置
let indexOfO: number = searchText.indexOf('o');      // 4
let indexOfWorld: number = searchText.indexOf('World'); // 6
let lastIndexOfO: number = searchText.lastIndexOf('o'); // 7

// 从指定位置开始查找
let indexOfO2: number = searchText.indexOf('o', 5);   // 7（从索引5开始）

// 查找不存在
let notFound: number = searchText.indexOf('xyz');    // -1

// 索引偏移计算
let nextIndex: number = indexOfO + 1;          // 5
let prevIndex: number = indexOfO - 1;          // 3
```

### 遍历字符串中的字符

ArkTS没有独立的字符类型，单字符使用string表示。可以通过索引或for...of循环逐个访问字符串中的每个字符。

```typescript
let iterText: string = 'Hello';

// 使用for...of遍历字符
for (let char of iterText) {
  console.info(`${char}`);
}

// 使用for循环遍历
for (let i = 0; i < iterText.length; i++) {
  let char: string = iterText[i];
  console.info(`${char}`);
}

// 使用split转换为数组
let chars: string[] = iterText.split('');
for (let char of chars) {
  console.info(`${char}`);
}
```

### 单个字符的表示与使用

字符可以使用Unicode转义或直接使用单字符字符串表示。

```typescript
let accessText: string = 'Hello';

// 获取单个字符
let firstChar: string = accessText.charAt(0);   // 'H'
let secondChar: string = accessText.charAt(1);   // 'e'

// 字符编码
let accessCode: number = accessText.charCodeAt(0);     // 72（'H' 的Unicode）
let codePoint: number = accessText.codePointAt(0) ?? 0; // 72

// 从编码创建字符
let charFromCode: string = String.fromCharCode(72);  // 'H'
```

### 子字符串

子字符串操作提取、查找、替换文本片段。substring()和slice()方法提取字符串片段，split()分割为数组。**substring()和slice()的关键区别**：substring()会自动调整参数顺序（如substring(5, 0)等价于substring(0, 5)），负数参数被视为0；slice()不调整参数顺序，支持负索引（从末尾开始计数）。

```typescript
let extractText: string = 'Hello World';

// substring方法
let sub1: string = extractText.substring(0, 5);    // 'Hello'
let sub2: string = extractText.substring(6);       // 'World'
let sub3: string = extractText.substring(6, 11);   // 'World'

// slice方法
let slice1: string = extractText.slice(0, 5);      // 'Hello'
let slice2: string = extractText.slice(-5);        // 'World'（负索引）
let slice3: string = extractText.slice(6, -1);     // 'Worl'

// substring vs slice
// substring自动调整参数顺序，负数视为0；slice不调整参数顺序，支持负索引
let subNeg: string = extractText.substring(-2, 3);  // 'Hel'（-2被视为0）
let reversed: string = extractText.substring(5, 0);  // 'Hello'（自动调整）
let reversedSlice: string = extractText.slice(5, 0);  // ''（不调整）
```

子字符串是新字符串，与原字符串独立存在，修改子字符串不影响原字符串：

```typescript
let original: string = 'Hello World';

// 子字符串是新字符串，独立存在
let sub: string = original.substring(0, 5);
sub = sub.toUpperCase();  // 修改子字符串不影响原字符串
console.info(`${original}`);  // 'Hello World'

// 子字符串转数组
let substrParts: string[] = sub.split('');
console.info(`[${substrParts.join(', ')}]`);  // '[H, E, L, L, O]'

// 子字符串拼接
let newString: string = sub + ' ArkTS';  // 'HELLO ArkTS'

// 子字符串替换
let replaced: string = original.replace('Hello', 'Hi');  // 'Hi World'
```

### 字符串比较

字符串比较判断相等性和排序关系，支持本地化比较。使用===比较字符串的值和类型，避免==的隐式转换。

```typescript
let str1: string = 'Hello';
let str2: string = 'Hello';
let str3: string = 'World';

// 严格相等比较
console.info(`${str1 === str2}`);  // true
console.info(`${str1 === str3}`);  // false
console.info(`${str1 !== str3}`);  // true

// 大小写敏感比较
let upper: string = 'HELLO';
console.info(`${str1 === upper}`);  // false（大小写不同）

// 忽略大小写比较
let equalIgnoreCase: boolean =
  str1.toLowerCase() === upper.toLowerCase();  // true
```

startsWith()方法检查字符串是否以指定文本开头，用于格式验证：

```typescript
let startsWithText: string = 'Hello World';

// startsWith方法
let startsWithHello: boolean = startsWithText.startsWith('Hello');  // true
let startsWithWorld: boolean = startsWithText.startsWith('World');  // false

// 从指定位置开始检查
let startsWithWorld2: boolean = startsWithText.startsWith('World', 6);  // true

// 手动前缀检查
function hasPrefix(text: string, prefix: string): boolean {
  return text.indexOf(prefix) === 0;
}
```

endsWith()判断字符串是否以指定子字符串结尾：

```typescript
let endsWithText: string = 'Hello World';

// endsWith方法
let endsWithWorld: boolean = endsWithText.endsWith('World');  // true
let endsWithHello: boolean = endsWithText.endsWith('Hello');  // false

// 检查指定长度内的后缀
let endsWithOrld: boolean = endsWithText.endsWith('orld', 11);  // true

// 手动后缀检查
function hasSuffix(text: string, suffix: string): boolean {
  let startPos: number = text.length - suffix.length;
  return startPos >= 0 && text.indexOf(suffix, startPos) === startPos;
}
```

### 字符串的大小写转换

通过toUpperCase()和toLowerCase()转换字符串大小写。注意：通过索引访问字符串（如text[0]）的类型为string，可直接调用字符串方法；越界索引在运行时返回undefined。

toUpperCase()将字符串中的小写字母转换为大写：

```typescript
let upperText: string = 'hello world';

let upperUpper: string = upperText.toUpperCase();  // 'HELLO WORLD'

// 部分大写
let firstUpper: string = upperText[0].toUpperCase() + upperText.substring(1);  // 'Hello world'

// 每个单词首字母大写
function capitalizeWords(upperText: string): string {
  let words: string[] = upperText.split(' ');
  let capitalized: string[] = words.map((word: string): string => {
    if (word.length === 0) {
      return '';
    }
    return word[0].toUpperCase() + word.substring(1).toLowerCase();
  });
  return capitalized.join(' ');
}

let upperResult: string = capitalizeWords('hello world');  // 'Hello World'
```

toLowerCase()将字符串中的大写字母转换为小写：

```typescript
let lowerText: string = 'Hello World';

let lower: string = lowerText.toLowerCase();  // 'hello world'

// 部分小写
let lowerMixed: string = lowerText[0] + lowerText.substring(1).toLowerCase();  // 'Hello world'

// 判断是否为小写
function isLowerCase(lowerText: string): boolean {
  return lowerText === lowerText.toLowerCase();
}

console.info(`${isLowerCase('hello')}`);  // true
console.info(`${isLowerCase('Hello')}`);  // false
```

### 查找方法

查找方法用于定位子字符串或字符在字符串中的位置。本节为常用查找方法汇总，indexOf()/lastIndexOf()的详细示例参见[字符串索引](arkts-language-guide-strings.md#字符串索引)小节，startsWith()/endsWith()的详细示例参见[字符串比较](arkts-language-guide-strings.md#字符串比较)小节。

```typescript
let searchText2: string = 'Hello World';

// includes：是否包含
let hasWorld: boolean = searchText2.includes('World'); // true
```

### 提取方法

提取方法用于从字符串中获取指定范围的子字符串，或将字符串按分隔符分割为数组。slice()/substring()的用法与示例统一参见[子字符串](arkts-language-guide-strings.md#子字符串)小节，此处不再重复；split()按分隔符将字符串分割为字符串数组，返回新数组，原字符串保持不变：

```typescript
// split：按分隔符分割为数组
let splitParts: string[] = 'one,two,three'.split(',');
console.info(`${splitParts.join(', ')}`); // 'one, two, three'
```

### 修改方法

修改方法返回修改后的新字符串，原字符串不变：replaceAll()替换所有匹配的子字符串，trim()去除首尾空格，trimStart()去除开头空格，trimEnd()去除结尾空格；单次替换replace()的详细示例参见[子字符串](arkts-language-guide-strings.md#子字符串)小节。

```typescript
// replaceAll：替换所有
let multiple: string = 'aa bb aa';
let allReplaced: string = multiple.replaceAll('aa', 'xx');  // 'xx bb xx'

// trim：去除首尾空格
let trimmed: string = '  Hello ArkTS  '.trim();  // 'Hello ArkTS'

// trimStart：去除开头空格
let trimStart: string = '  Hello ArkTS  '.trimStart();  // 'Hello ArkTS  '

// trimEnd：去除结尾空格
let trimEnd: string = '  Hello ArkTS  '.trimEnd();  // '  Hello ArkTS'
```

### 其他方法

字符串还提供localeCompare()方法比较两个字符串，返回值仅保证为负数、0或正数（具体数值由实现决定）。判断时应使用< 0/=== 0/> 0，不要依赖具体数值。

除null与undefined外，各类型均可用toString()方法转为字符串（如数值(42).toString()）。对null/undefined应先判空或使用${value}插值。toString()在[bigint](arkts-language-guide-types.md#bigint)等章节已有使用。

```typescript
// localeCompare：按本地化规则比较两个字符串，返回负数、0或正数
let comparison: number = 'a'.localeCompare('b');     // 负数（a < b，具体值由实现决定）
let sameComparison: number = 'a'.localeCompare('a');  // 0（相等）
```

### 字符串填充与重复

padStart()和padEnd()用于在字符串开头或末尾填充到指定长度，repeat()用于重复字符串。

```typescript
// padStart：在开头填充
let prS1: string = '5'.padStart(3, '0');
console.info(`${prS1}`);  // '005'

let prS2: string = 'hi'.padStart(5, '-');
console.info(`${prS2}`);  // '---hi'

// padEnd：在末尾填充
let prS3: string = 'hi'.padEnd(5, '-');
console.info(`${prS3}`);  // 'hi---'

// repeat：重复字符串
let prS4: string = 'ab'.repeat(3);
console.info(`${prS4}`);  // 'ababab'
```

### 字符串与正则表达式

正则表达式用于字符串的匹配、查找和替换，可通过字面量/模式/或RegExp对象创建，以下示例使用字面量写法：

```typescript
// match：匹配正则（/quick/表示匹配子字符串'quick'）
let regexText: string = 'The quick brown fox';
let matches: RegExpMatchArray | null = regexText.match(/quick/);

// search：查找匹配位置（/brown/表示查找子字符串'brown'首次出现的位置）
let regexPos: number = regexText.search(/brown/);  // 10

// replace：正则替换（/fox/表示将被替换的子字符串'fox'）
let regexReplaced: string = regexText.replace(/fox/, 'cat');  // 'The quick brown cat'

// split：正则分割（/\d/表示以单个数字为分隔符）
let regexParts: string[] = 'a1b2c3d'.split(/\d/);
console.info(`${regexParts}`);  // 'a,b,c,d'

// matchAll：全局匹配（/\w+/g表示全局匹配由单词字符组成的连续片段）
let allMatches: IterableIterator<RegExpMatchArray> = regexText.matchAll(/\w+/g);
for (const match of allMatches) {
  console.info(`${match[0]}`);  // 依次输出：The、quick、brown、fox
}
```

## 字符串的Unicode表示

Unicode编码表示国际化字符，支持多种编码形式。

### Unicode标量值

Unicode标量值是除代理项码点（U+D800～U+DFFF）之外的任意Unicode码点，取值范围为U+0000～U+D7FF与U+E000～U+10FFFF。

```typescript
// Unicode字符表示
let unicode1: string = 'A';               // 直接字符
let unicode2: string = '\u0041';          // Unicode转义（'A'）
let unicode3: string = '\x41';            // ASCII转义（'A'）

// Unicode码点
let emoji: string = '\u{1F600}';          // ''（emoji）
let chinese: string = '\u{4E2D}';         // 中

// 获取字符的Unicode码点
let unicodeReprCodePoint: number = 'A'.codePointAt(0) ?? 0;  // 65
let emojiCode: number = ''.codePointAt(0) ?? 0; // 128512

// 从码点创建字符
let fromCode: string = String.fromCodePoint(65);      // 'A'
let fromEmoji: string = String.fromCodePoint(128512); // ''
```

### 不同Unicode表示形式的转换

在字符串、Unicode码点数组和Unicode转义序列三种表示形式之间相互转换，使用codePointAt()和fromCodePoint()方法。

```typescript
let unicodeText: string = 'Hello';

// 字符串转为Unicode码点数组
let codePoints: number[] = [];
for (let char of unicodeText) {
  codePoints.push(char.codePointAt(0) ?? 0);
}
console.info(`${codePoints.join(', ')}`);  // 72, 101, 108, 108, 111

// Unicode码点转为字符串
let reconstructed: string = '';
for (let code of codePoints) {
  reconstructed += String.fromCodePoint(code);
}
console.info(`${reconstructed}`);  // 'Hello'

// Unicode转义形式
let unicodeEscaped: string = '';
for (let char of unicodeText) {
  let code: number = char.codePointAt(0) ?? 0;
  unicodeEscaped += `\\u${code.toString(16).padStart(4, '0')}`;
}
console.info(`${unicodeEscaped}`);  // '\u0048\u0065\u006c\u006c\u006f'
```

### Unicode字符处理

字符串中的字符可能由多个UTF-16代码单元组成（如emoji），使用codePointAt()和fromCodePoint()处理完整Unicode码点。

```typescript
let unicodeEmoji: string = '';
let unicodeCode: number | undefined = unicodeEmoji.codePointAt(0);
if (unicodeCode !== undefined) {
  console.info(`${unicodeCode.toString()}`);  // 127881
}

let unicodeChar: string = String.fromCodePoint(128516);
console.info(`${unicodeChar}`);  // ''

// 按Unicode码点遍历（而非UTF-16代码单元）
let unicodeText2: string = 'ab';
for (let uc of unicodeText2) {
  console.info(`${uc}`);  // 依次输出: a, , b
}
```
