---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0008
title: 应用在设备上显示的图标和应用名称与应用市场不一致
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > 应用在设备上显示的图标和应用名称与应用市场不一致
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:0c266ab8c8780c7a7928a974ff912098c6a349d9f4624ccd6fc6bb7f7fc38751
---

## 问题现象

应用在桌面和设置中应用列表显示的图标，与应用市场中的图标不一致。应用安装后在终端显示、最近任务列表的应用名称/应用图标，与提交至应用市场时填写的应用名称/应用图标不一致。首次进入弹窗，标题为label，非应用名称。

## 定位过程

排查应用使用的图标和[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console/#/home/)中上传的图标是否一致。根据以下情况确认应用图标，检查对应配置文件中的icon标签是否引用的是期望的图标资源。若引用的图片资源与上架应用市场流程中上传的图片资源不一致，则会造成误导，不符合预期。

* 若HAP中包含UIAbility，查看是否在module.json5配置文件的abilities标签中配置了icon。
  + 若对应的ability中skills标签下面的entities中包含"entity.system.home"、actions中包含"ohos.want.action.home"或者"action.system.home"，则系统将优先返回module.json5中的icon。
  + 若存在多个满足条件的ability，优先返回module.json5中mainElement对应的ability配置的icon。
  + 若在module.json5配置文件的abilities标签中未设置icon，或者对应的skills标签下面的entities与actions没有做相关配置，那么系统将使用app.json5中的icon。
* 若HAP中不包含UIAbility，系统将使用app.json5中的icon。

label标签的配置优先级与icon一致，需同时检查对应配置文件中的label标签是否引用的是期望的字符串资源，确保与应用上架时填写的应用名称一致。

* app.json5配置示例：

  ```json
  {
    "app": {
      "icon": "$media:app_icon",
      "label": "$string:app_name"
      // ...
    }
  }
  ```
* module.json5配置示例：

  ```json
  {
    "module": {
      // ...
      "abilities": [
        {
          // ...
          "icon": "$media:icon",
          "label": "$string:EntryAbility_label",
          "skills": [
            {
              "entities": [
                "entity.system.home"
              ],
              "actions": [
                "ohos.want.action.home"
              ]
            }
          ],
        }
      ]
    }
  }
  ```

## 分析结论

图标显示不一致的原因为配置文件中的icon标签引用的图标资源，与上架应用市场时上传的图标资源不一致，即配置文件中的icon字段未被正确设置。应用名称显示不一致的原因为配置文件中的label标签引用的字符串资源，与上架应用市场时填写的应用名称不一致。具体而言，label最终引用string.json资源中对应name的value，若该值与应用市场提交的应用名称不一致则会导致审核驳回。

## 修改建议

在相应的配置文件中的icon标签引用期望的图标资源，同时需确保引用的图片资源符合设计规范，详情可参考[图标资源规范](../design-guides/application-icon-0000001953444009.md#section634668113212)。在相应的配置文件中的label标签引用期望的字符串资源，确保与应用上架时填写的应用名称一致。需同时核对base、zh\_CN、en\_US等各语言目录下string.json中对应name的value，确保全部一致并与应用市场上架时填写的应用名称统一。string.json配置示例：

```json
{
  "string": [
    { "name": "app_name", "value": "应用名称" }
  ]
}
```

为降低二次驳回风险，建议将应用内关键品牌展示位（如启动闪屏、关于页面）的名称与提交的应用名称一并统一。
