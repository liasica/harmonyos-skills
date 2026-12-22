---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/ability-kit-troubleshooting-0011
title: 启动页未铺满屏幕，存在黑边问题
breadcrumb: FAQ > 应用框架开发 > 程序框架 > 程序框架（Ability） > 故障排查 > 启动页未铺满屏幕，存在黑边问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:14+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:348964ad73159d0e87cde3bd1d1f4b9ff215b354bd79d7d9de21ebb1429d883f
---

## 问题现象

进入应用时，启动页未铺满屏幕，屏幕边缘出现黑色区域。

## 定位过程

1. 查看是否在module.json5的abilities标签中配置新增startWindow字段指向二级配置json文件，以启用启动页增强配置。参考文件名及路径为resources/base/profile/start\_window.json。

   ```json
   // entry模块的module.json5配置文件
   "startWindow": "$profile:start_window"
   ```
2. 查看二级json文件配置的具体字段。
   * 通过startWindowBackgroundColor查看背景色设置情况，背景色显示层级最低，填充整个窗口，查看背景色是否配置为黑色。
   * 通过startWindowBackgroundImage查看图片资源设置情况，以整个窗口为背景资源容器，填充方式由startWindowBackgroundImageFit字段指定。
   * 查看startWindowBackgroundImageFit字段的配置情况，若startWindowBackgroundImageFit字段配置为"Contain"、"ScaleDown"或"None"，则会导致图片无法填充视图。

   ```json
   // resources/base/profile/start_window.json
   {
     "startWindowBackgroundColor": "$color:start_window_background", // color.json中背景色设为黑色
     "startWindowBackgroundImage": "$media:bgImage",
     "startWindowBackgroundImageFit": "Contain"
   }
   ```

## 分析结论

在启动页资源配置时，通过startWindowBackgroundColor字段将背景色配置为黑色，且startWindowBackgroundImageFit字段配置为"Contain"、"ScaleDown"或"None"，则会导致图片无法填充试图，屏幕边缘显示黑边。

## 修改建议

将[startWindow标签](../harmonyos-guides/module-configuration-file.md#startwindow标签)配置文件中的startWindowBackgroundImageFit字段配置为"Cover"、"Auto"或"Fill"，确保图片能够填充视图，使得启动页铺满屏幕。
