---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-windmana-faq-0001
title: 分屏与悬浮窗配置及常见问题排查
breadcrumb: FAQ > 应用框架开发 > UI框架 > 窗口管理 > 常见问题 > 分屏与悬浮窗配置及常见问题排查
category: harmonyos-faqs
scraped_at: 2026-12-03T00:08:31+08:00
doc_updated_at: 2026-12-02
content_hash: sha256:d52064e3137c01955a6308fe0d2e82c7170796372f1297439dc17e9f330976f2
---

**Q：如何设置禁止分屏？**

**A**：在应用开发阶段设置时，通过在module.json5配置文件中[abilities标签](../harmonyos-guides/module-configuration-file.md#abilities标签)下的supportWindowMode属性设置fullscreen字段，设置后应用将强制全屏运行，无法进入分屏模式。

**Q：在手机或PAD非自由多窗模式下，长按窗口底部向上拖动可以设置窗口分屏或悬浮窗展示，在PC上，窗口拖动到屏幕边缘会自动最大化，如何禁用这些功能呢？**

**A**：禁用方式如下：

* 禁用分屏模式：将module.json5配置文件中的abilities标签下的supportWindowMode属性设置为["fullscreen", "floating"]，则只支持全屏及悬浮窗模式，不支持分屏模式；
* 禁用悬浮窗模式：将module.json5配置文件中的abilities标签下的supportWindowMode属性设置为["fullscreen", "split"]，则只支持全屏及分屏模式，不支持悬浮窗模式；
* 禁用分屏及悬浮窗模式：将module.json5配置文件中的abilities标签下的supportWindowMode属性设置为["fullscreen"]，则只支持全屏模式，不支持分屏及悬浮窗模式。
* 禁用全屏模式：将module.json5配置文件中的abilities标签下的supportWindowMode属性设置为["floating","split"]，则只支持小窗（分屏或悬浮窗）模式，不支持全屏模式。

示例代码如下：

```json
"abilities": [
      {
        "name": "EntryAbility",
        "srcEntry": "./ets/entryability/EntryAbility.ets",
        "description": "$string:EntryAbility_desc",
        "icon": "$media:layered_image",
        "label": "$string:EntryAbility_label",
        "startWindowIcon": "$media:startIcon",
        "startWindowBackground": "$color:start_window_background",
        "exported": true,
        // 设置窗口模式:禁用分屏配置["fullscreen","floating"],禁用悬浮窗配置["fullscreen","split"],只全屏配置["fullscreen"]
        // 以下以禁用分屏为例,其他场景按上述配置
        "supportWindowMode": ["fullscreen","floating"],
        "skills": [
          {
            "entities": [
              "entity.system.home"
            ],
            "actions": [
              "ohos.want.action.home"
            ]
          }
        ]
      }
    ],
```

**Q：为何avoidAreaChange监听在悬浮窗时获取到的都是0？**

**A**：需要排查监听避让区的方式是否正确，window.AvoidAreaType.TYPE\_CUTOUT表示挖孔区域，window.AvoidAreaType.TYPE\_SYSTEM表示悬浮窗下的三点控制栏区域，详情参考[AvoidAreaType](../harmonyos-references/arkts-apis-window-e.md#avoidareatype7)。

**Q：分屏场景下拉起键盘，旋转屏幕后键盘会被收起，是为何？**

**A**：目前分屏下拉起输入法键盘的逻辑是，在竖屏分屏下拉起输入法键盘的时候会避让输入法，旋转到横屏会收起输入法然后取消避让。

**Q：配置文件中配置的窗口分屏模式，在应用运行过程中是否可以修改？**

**A**：配置文件中的supportWindowMode属性在应用运行过程中无法修改，且不支持部分页面支持分屏、部分页面不支持的差异化配置。若需在代码中动态配置窗口模式，可调用[setSupportedWindowModes](../harmonyos-references/arkts-apis-window-windowstage.md#setsupportedwindowmodes15)接口进行设置。

**Q：在白名单里的应用是否无法设置关闭分屏或者悬浮窗？**

**A**：系统升级到6及以上版本后，不支持分屏悬浮窗的应用可以通过兼容模式（白名单配置）进入分屏和悬浮窗。兼容模式是用户主动开启的功能开关，用户不打开时应用本身也不支持分屏悬浮窗。白名单不支持针对分屏或悬浮窗单独添加，也不区分直板机和折叠机。若要禁用分屏或悬浮窗，需要申请去掉白名单。兼容模式开关位置：设置>系统>智慧多窗>智慧多窗兼容模式。
