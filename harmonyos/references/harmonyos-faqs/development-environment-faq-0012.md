---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/development-environment-faq-0012
title: DevEco Studio快捷键配置与使用常见问题
breadcrumb: FAQ > DevEco Studio > 环境准备 > 常见问题 > DevEco Studio快捷键配置与使用常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:10+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:953170d0dcd8b010f5ed2571845a076f9170cf06ded710a3ddda44e02732683f
---

**Q：DevEco Studio快捷键Ctrl+shift+f，弹出正在搜索"这台Mac"。如何处理？**

**A：**修改DevEco Studio快捷键（推荐）：

1. 打开快捷键设置：通过菜单栏进入：DevEco Studio>Preferences>Keymap（macOS路径：Settings>Keymap）。
2. 修改全局搜索快捷键：2.1 在搜索框输入Find in Files。2.2 右键单击现有快捷键Ctrl+Shift+F→选择Remove。2.3 添加新快捷键（如Ctrl+Shift+G）：→单击Add Keyboard Shortcut→输入新组合键→点击OK。

关闭macOS系统快捷键冲突：

1. 打开**系统设置**>**键盘**>**键盘快捷键**。
2. 在左侧选择**聚焦**。
3. 取消勾选显示聚焦搜索对应的快捷键（或修改为其他组合键）。

**Q：撤回、重做的快捷键Ctrl+Z和Ctrl+Y，但Ctrl+Y是删除行。如何处理？**

**A：**首次使用Ctrl+Y快捷键会出现弹窗将该快捷键映射到重做或删除行，当时应该选择了删除行。想修改可以点击"File->Settings->Keymap"，在搜索中输入redo，选择edit目录下的快捷键，右键新增快捷键Ctrl+Y即可。

若依旧未成功，重新依照上述步骤，在搜索中输入delete line，选择edit目录下的快捷键，右键移除快捷键Ctrl+Y即可。

**Q：如何为Open in Finder增加快捷键？**

**A：**操作步骤如下：

1. 打开DevEco Studio，点击菜单栏DevEco Studio-Preferences。
2. 选择Keymap进入快捷键配置界面，在搜索框输入关键词"Finder"或"Reveal in"。
3. 分配快捷键右键点击目标操作，选择Add Keyboard Shortcut然后保存即可。

**Q：HarmonyOS PC上DevEco Studio快捷键Ctrl+Shift+B与小艺输入法热键冲突，按键触发输入法表情面板而非IDE的"转到引用"功能。如何处理？**

**A：**方案一：修改DevEco Studio快捷键（推荐）：

1. 通过菜单栏进入File > Settings > Keymap（macOS为DevEco Studio > Preferences > Keymap）。
2. 在搜索框输入Go to Declaration or Usages。
3. 右键现有快捷键Ctrl+Shift+B，选择Remove，再点击Add Keyboard Shortcut，输入新组合键（如Ctrl+Alt+B），添加前先按一下该组合键，确认不触发输入法面板，点击OK。

方案二：关闭或修改小艺输入法"插入表情"热键：

1. 调出小艺输入法，点击键盘左上角菜单按钮进入设置（或系统设置 > 语言和输入法 > 小艺输入法设置入口）。
2. 查找快捷键/功能键设置中的"插入表情"（Ctrl+Shift+B）项，关闭该热键或改为其他不冲突的组合键。
3. 若当前输入法版本无该项设置入口，则采用方案一。

临时绕过：通过菜单栏Navigate > Declaration or Usages直接调用该功能，无需修改任何快捷键配置。

方案三（临时绕过）：通过菜单栏Navigate > Declaration or Usages直接调用该功能，无需修改任何快捷键配置。

修改DevEco Studio快捷键后需确认新组合键不与其他IDE功能或系统热键冲突。若小艺输入法设置中无快捷键管理项，优先采用方案一。

**Q：如何更改对应功能的快捷键？**

**A：**鼠标右键点击对应功能条目，通过弹出的菜单中Add XXX添加快捷方式、Remove XXX删除快捷方式。

**Q：代码跳转的功能名称是什么？**

**A：**Click Link inherited from Go to Declaration or Usages。

**Q：代码误删后如何撤销还原？**

**A：**如果IDE未关闭，可通过快捷键撤销：Windows/Linux使用Ctrl+Z，macOS使用Command+Z。如果IDE已关闭并重启，在对应文件中右键唤起菜单，选择Local History进行查看和还原即可。
