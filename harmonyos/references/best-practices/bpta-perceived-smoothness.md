---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-perceived-smoothness
title: 感知流畅优化
breadcrumb: 最佳实践 > 性能 > 性能优化 > 感知流畅优化
category: best-practices
scraped_at: 2026-12-08T14:48:48+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:4ee5359095a0aa28e214c4997686bf6c1b315f4887ce10b7c1b4c8b6fbde133a
---

在应用开发中，动画可以为用户界面增添生动、流畅的交互效果，提升用户对应用的好感度。然而，滥用动画也会导致应用性能下降，消耗过多的系统资源，甚至影响用户体验。关于感知流畅度优化方法，请参阅[提升动画感知流畅度](../harmonyos-guides/arkts-animation-usage-guide.md#提升动画感知流畅度)。

## 视觉感知优化

应用的卡顿会导致视觉不流畅，引起用户不适。因此，用户操作后应立即提供视觉反馈，以缓解不适感。

开发者可以在用户交互动作开始时，添加动画元素，如单击效果、转场缩放、加载进度条和共享动画。这些动画可以告知用户当前状态已发生变化，应用程序正在快速运作。动画背后涉及数据计算、布局渲染和内容加载。当新界面渲染完成，动画元素可通过渐变消失或移出屏幕等友好的方式退出视觉区域。

**图1** 应用响应的两个视角

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/lU59Z2AMShOz0prsavWnaw/zh-cn_image_0000002800783482.png?HW-CC-KV=V1&HW-CC-Date=20261208T064847Z&HW-CC-Expire=31536000000&HW-CC-Sign=A81840BDB4AD7B12497FE81AE5551901644AFFE8BCF497851050AAD5068C5EEF)

## 转场场景动效感知流畅

HarmonyOS系统为开发者提供了丰富的转场动效库，使开发者能够轻松实现各种转场动画效果。开发者可以根据具体需求，在应用的不同场景中应用这些转场动效，以提升用户体验和界面的吸引力。需要注意的是，为了最佳的用户体验，开发者应根据界面的功能和特点，合理选择转场动效，并遵循动效的使用准则，以确保转场动效在视觉和交互上的一致性。关于感知流畅度优化方法，请参阅[提升动画感知流畅度](../doccenter-capabilities/arkts-animation-usage-guide.md#提升动画感知流畅度)。

转场动画主要包含如下几类：

* [出现/消失转场](../harmonyos-guides/arkts-enter-exit-transition.md)：对新增、消失的控件实现动画效果，是通用的基础转场效果。
* [组件导航(Navigation) (推荐)](../harmonyos-guides/arkts-navigation-navigation.md)：页面的路由转场方式，对应一个界面消失，另外一个界面出现的动画效果，如设置应用一级菜单切换到二级界面。
* [模态转场](../harmonyos-guides/arkts-modal-transition.md)：新的界面覆盖在旧的界面之上的动画，旧的界面不消失，新的界面出现，如弹框就是典型的模态转场动画。
* [共享元素转场 (一镜到底)](../harmonyos-guides/arkts-shared-element-transition.md)：共享元素转场是一种界面切换时对相同或者相似的元素做的一种位置和大小匹配的过渡动画效果。
* [旋转屏动画](../harmonyos-guides/arkts-rotation-transition-animation.md)：在原旋转屏动画基础上，可配置渐隐和渐现的转场效果。

## 合理动画时长使应用感知流畅

页面转场动画时长直接影响用户交互体验；动画时间过长，会显著拖慢用户操作响应的反馈速度。

常见的页面转场动画时长参数有：

* [Tabs](../harmonyos-references/ts-container-tabs.md)组件设置TabContent切换动画时长，即[animationDuration](../harmonyos-references/ts-container-tabs.md#animationduration)属性。
* [Swiper](../harmonyos-references/ts-container-swiper.md)组件设置子组件切换动画时长，即[duration](../harmonyos-references/ts-container-swiper.md#duration)属性。
* [页面间转场（pageTransition）](../harmonyos-references/ts-page-transition-animation.md)设置转场动画时长，即[PageTransitionOptions对象说明](../harmonyos-references/ts-page-transition-animation.md#pagetransitionoptions对象说明)对象中的duration字段。具体案例可以参考[动画时延场景案例](../doccenter-app-quality/bpta-application-latency-optimization-cases.md#section36181326113013)。

## 使用连贯动画使应用快速响应

通过连贯动画，让应用使用者在操作过程中感受到快速响应。

应用识别拖动手势事件时需要设置合理的拖动距离，设置不合理的拖动距离会导致滑动不跟手、响应时延慢等问题。针对此类问题可以通过设置distance大小来解决。具体案例可以参考[减小拖动识别距离](../doccenter-app-quality/bpta-application-latency-optimization-cases.md#section1116134115286)。
