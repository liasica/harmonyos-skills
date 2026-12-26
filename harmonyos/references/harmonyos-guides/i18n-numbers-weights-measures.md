---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/i18n-numbers-weights-measures
title: 数字与度量衡国际化
breadcrumb: 指南 > 应用框架 > Localization Kit（本地化开发服务） > 应用国际化 > 数字与度量衡国际化
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:01+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:846181d435f8b39d3e3f09e88a76856e524a0e42ea9b4e7fa7f23238e31d020f
---

## 功能介绍

在不同的国家和文化中，数字、货币和度量衡的表示方法各异，包括小数分隔符、小数位数、货币和度量衡单位等。例如，应用界面需要显示数字“1,000”（一千）表示商品价格。若采用固定格式“1,000”，在欧洲某些国家（如德国）用户会将其理解为“1”，因为这些国家使用逗号作为小数分隔符。为了确保界面符合当地习惯，需要对数字、货币和度量衡进行格式化，使其根据用户的语言和地区设置显示。

## 开发步骤

### 数字格式化

数字格式化请参考[Intl.NumberFormat](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat)。

### 数字范围格式化

数字范围格式化请参考[formatRange()](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/formatRange)。

### 货币和单位格式化

货币和单位的格式化基于数字格式化，在创建货币和单位格式化对象时，将数字的显示风格分别设置为“currency(货币)”和“unit(单位)”。同样，对货币和度量衡进行格式化时也支持通过[Intl.NumberFormatOptions](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Intl/NumberFormat/NumberFormat#options)设置不同的格式。

### 度量衡转换

度量衡包括长度单位、面积单位、体积单位和容量单位等，通过[I18NUtil](../harmonyos-references/js-apis-i18n.md#i18nutil9)类的[unitConvert()](../harmonyos-references/js-apis-i18n.md#unitconvert9)接口实现度量衡转换和格式化。

**格式化风格**

unitConvert接口可以将原始单位转换为目标单位，并根据区域ID格式化。通过style参数可以控制格式化风格。

以原始单位为美制单位cup，目标单位为公制单位liter，数字大小1000为例。

**表1** 格式化使用的风格（style）

| 取值 | 显示效果 |
| --- | --- |
| long | 236.588 liters |
| short | 236.588 L |
| narrow | 236.588L |

**开发实例**

1. 导入模块。

   ```typescript
   import { i18n } from '@kit.LocalizationKit';
   ```
2. 单位转换。

   ```typescript
   // 设置要转换的单位和目标单位
   let fromUnit: i18n.UnitInfo = {unit: 'cup', measureSystem: 'US'};
   let toUnit: i18n.UnitInfo = {unit: 'liter', measureSystem: 'SI'};

   // 以en-US区域ID转换度量衡
   let simplifyConvertedUnit = i18n.I18NUtil.unitConvert(fromUnit, toUnit, 1000, 'en-US'); // simplifyConvertedUnit = '236.588 L'

   // 显示完整的度量衡
   let convertedUnit = i18n.I18NUtil.unitConvert(fromUnit, toUnit, 1000, 'en-US', 'long'); // convertedUnit = '236.588 liters'
   ```
