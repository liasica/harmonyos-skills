---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0006
title: 应用链接跳转与拉起异常问题定位
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > 应用链接跳转与拉起异常问题定位
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4b70f4719b34b558100249a3d4450f7a2f42fc470b9b70d8bc356125bce6ea15
---

## 点击链接无法跳转至应用中对应页面

### 问题现象

用户点击短信中的链接，未正确进行跳转：

1. 点击链接后无法导向应用程序。
2. 虽然链接可以被打开，但显示的页面并非预期内容。

### 定位过程

1. 查看[module.json](../harmonyos-guides/module-configuration-file.md)文件，可搜索对应关键词进行排查：
   * 搜索exported：exported配置应为true，如果exported为false，仅具有权限的系统应用能够拉起该应用，否则无法拉起应用。
   * 搜索scheme：scheme须配置为https，host须配置为关联的域名，path可选，表示域名服务器上的目录或文件路径。
2. 在应用EntryAbility中，可搜索[onCreate()](../harmonyos-guides/uiability-lifecycle.md#oncreate)或者[onNewWant()](../harmonyos-guides/uiability-lifecycle.md#onnewwant)，查看生命周期回调，检查处理传入的链接。
3. 检查链接的有效性，通过将其复制到浏览器中进行验证。

### 分析结论

**场景一**：

配置文件与Ability中生命周期回调均无问题，链接无法打开，为无效链接。

**场景二**：

应用在module.json中配置了"scheme": "https"，在隐式拉起不传入具体entities的情况下会被系统识别为浏览器一类应用。

```ts
let want: Want = { 
    action: 'ohos.want.action.viewData', 
  }; 
context.startAbility(want)
```

### 修改建议

**场景一**：

提供正确有效的链接地址。

**场景二**：

* 如果无特殊的场景要求，即非浏览器应用。建议去掉"scheme": "https"字段。
* 应用在跳转时应传入指定entities: ['entity.system.browsable']为系统浏览器。

## 华为浏览器拉起应用类型错误

### 问题现象

华为浏览器拉起特定类型应用时，弹窗推荐列表中出现非目标类型应用（如非支付类应用和非导航类应用），导致用户误选，影响使用体验。

### 定位过程

1. 通过如下日志multiple abilities support this deeplink可以确认：华为浏览器网页中跳转三方应用使用的是Deep Linking的方式。

   ```txt
   C01120/com.huawei.example.app/BMS  com.huawei.example.app  I     QueryAbilityInfosComplete before return
   A06666/com.huawei.example.app/xxx  com.huawei.example.app  I     queryAbilityInfo success
   A06666/com.huawei.example.app/xxx  com.huawei.example.app  I     multiple abilities support this deeplink
   A06666/com.huawei.example.app/xxx  com.huawei.example.app  I     queryAbilityInfo reason 0
   A06666/com.huawei.example.app/xxx  com.huawei.example.app  I     startApp result consumedClickEvent true
   ```
2. 排查被拉起应用配置的scheme，是否配置了和自身不匹配的uris。
3. 场景一（弹窗推荐列表中出现非支付类型应用）：查看除了支付类应用以外，其他两个应用在module.json5配置文件里skills标签的uri配置，查到的配置如下：

   ```json
   {
     "module": {
       // ...
       "abilities": [
         {
           // ...
           "skills": [
             {
               "entities": [
                 "entity.system.browsable"
               ],
               "actions": [
                 "ohos.want.action.viewData"
               ],
               "uris": [
                 {
                   "scheme": "xxxpay"
                 }
               ]
             }
           ]
         }
       ]
     }
   }
   ```

场景二（弹窗推荐列表中出现非导航类型应用）：查看其他两个非导航类型应用在module.json5配置文件里skills标签的uri配置，查到的配置如下：

```json
{
  "module": {
    // ...
    "abilities": [
      {
        // ...
        "skills": [
          {
            "entities": [
              "entity.system.browsable"
            ],
            "actions": [
              "ohos.want.action.viewData"
            ],
            "uris": [
              {
                "scheme": "***map"
              }
            ]
          }
        ]
      }
    ]
  }
}
```

### 分析结论

* 场景一：支付类应用误匹配（Deep Linking scheme冲突）

  由于非支付类应用错误配置了与支付类应用相同的scheme（如xxxpay://），当用户在华为浏览器中访问支付相关链接并点击打开支付类应用时，系统通过Deep Linking匹配所有注册了xxxpay://的应用，导致弹窗中出现支付类应用和其他非支付类应用多个选项，造成用户混淆与误操作。
* 场景二：导航类应用误匹配（Deep Linking scheme冲突）

  类似地，非导航类应用错误注册了与主流导航应用相同的scheme（如 \*\*\*map://或 \*\*\*map://），当用户在华为浏览器中点击导航链接（如“导航到此位置”）时，系统会匹配所有注册了该scheme的应用。因此，弹窗中不仅出现主流导航应用，还混入了其他非导航类应用。

### 修改建议

* 场景一：对于非支付类应用，删除在module.json5配置文件里skills标签的uri配置的"xxxpay"等scheme配置。
* 场景二：对于非导航类应用，删除在module.json5配置文件里skills标签的uri配置的"\*\*\*map"等scheme配置。
