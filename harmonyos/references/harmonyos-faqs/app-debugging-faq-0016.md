---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/app-debugging-faq-0016
title: Hypium中，如何判断当前屏幕为横屏或竖屏
breadcrumb: FAQ > DevEco Studio > 应用调试 > 常见问题 > Hypium中，如何判断当前屏幕为横屏或竖屏
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:19+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:4339f00154c33091a813b49a0404e8d71cdfe10ec80c31b07e6b592448253350
---

**Q：Hypium中，执行视频类应用的全屏或者游戏类应用横屏时，应当如何判断当前为横屏还是竖屏？**

**A：**实现代码如下：

```python
# -*- coding: utf-8 -*-
from devicetest.core.test_case import TestCase, Step
from hypium import UiDriver

class TC_001(TestCase):

    def __init__(self, configs):
        self.TAG = self.__class__.__name__
        super().__init__(self.TAG, configs)
        self.driver = UiDriver(self.device1)
        self.driver_width, self.driver_height = self.driver.get_display_size()

    def setup(self):
        Step("预制条件")

    def process(self):
        Step("方法一：使用driver.get_display_size()方法获取当前屏幕的宽和高，当宽>高时，即为横屏，反之为竖屏。")
        # 获取当前屏幕尺寸
        display = self.driver.get_display_size()
        # 屏幕宽度（像素）
        width = display[0]
        # 屏幕高度（像素）
        height = display[1]
        # 当屏幕宽度>屏幕高度，表示当前p为横屏观看,否则为竖屏
        if width > height:
            current_orientation = "landscape"
        else:
            current_orientation = "portrait"
        print(f"当前屏幕方向: {current_orientation}")

        Step("方法二：使用driver.get_display_rotation()方法获取当前手机方向")
        # 获取当前屏幕方向，正常横屏值为：DisplayRotation.ROTATION_270、DisplayRotation.ROTATION_90，竖屏为：DisplayRotation.ROTATION_0
        current_orientation = self.driver.get_display_rotation()
        print(f"当前屏幕方向: {current_orientation}")

    def teardown(self):
        Step("收尾工作xxxx")
```
