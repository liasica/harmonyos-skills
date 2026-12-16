---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-click-response-delay-analysis
title: Web点击响应时延分析
breadcrumb: 最佳实践 > 性能 > 性能分析 > Web点击响应时延分析
category: best-practices
scraped_at: 2026-12-16T17:15:22+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:5ec4144d74a6dd3bbc7966c75860ce02e0e3899ab2bf3ddd41f84a58eab7408e
---

下图为在ArkTS侧使用Web组件加载Web页面时的效果。当用户点击字块后，动画效果延迟较长时间才触发。点击操作响应时延的性能指标衡量起点为用户点击应用元素的时间，终点为应用界面开始发生变化的时间，变化时间应控制在100ms以内，以确保操作响应及时，维持用户流畅体验。开发者可以通过录屏辅助测试，使用DevEco Profiler工具量化点击响应时延，判断是否存在需要优化的问题。

**图1** 场景动画

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5f/v3/Q5m1RhokRGW8nC3qJqVqWQ/zh-cn_image_0000002807502384.gif?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=EAE628ED5740B25F3234061161DD49FE2D0EABE80B8EDDCED618FA4D70B12A8E)

## 问题定位流程

### Web网页整体加载流程与关键Trace点

**图2** Web网页整体加载泳道图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6f/v3/4HcImVnuS4Sk0o6dVh9L-g/zh-cn_image_0000002807782376.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=300434330AB85B229D7C43CCC36E47D8A5E0DE136D7BBAC1BBF8080C4FC1891C)

| Web网页加载流程拆解 | 关键Trace |
| --- | --- |
| 点击事件 | 最后一个DispatchTouchEvent到组件初始化前 |
| Web组件初始化 | NWebImpl|CreateNWeb到导航流程前 |
| 导航流程 | NavigationControllorImpl::LoadURLWithParams到NavigationBodyLoader::OnStartLoadingResponseBody结束 |
| DOM&CSS解析 | CSSParserImpl::parseStyleSheet和ParseHTML解析，扣除HTMLDocumentParser::RunScriptsForPausedTreeBuilder |
| JS编译+执行 | EvaluateScript和v8.callFunction |
| 等待网络资源下载 | render主线程ThrottlingURLLoader::OnReceiveResponse前的空闲 |
| 点击响应结束点 | NotifyFrameSwapped，UnloadOldFrame/第一个SkiaOutputSurfaceImplOnGpu::SwapBuffers |
| 绘制 | ThreadProxy::BeginMainFrame扣除v8执行 |
| 光栅化&合成 | 从ProxyImpl::NotifyReadyToCommitOnImpl开始到SwapBuffers结束 |
| 完成时延结束 | 最后一个SkiaOutputSurfaceImplOnGpu::SwapBuffers |

### 使用DevEco Profiler工具抓取Trace

使用Profiler工具分析卡顿和丢帧场景的方法可以参考[Frame分析](../harmonyos-guides/ide-insight-session-frame.md)。对于响应时延类问题，首先确认响应的起止点，确定区域位置和具体操作。

1. 确认起点：如果是由点击触发，则首先定位到应用侧的DispatchTouchEvent，如下图虚线所示：

   **图3** Trace起点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/PM2egOlsRyWTQoc0y0txog/zh-cn_image_0000002835662377.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=B30F28E9692C8AF6FB55809B35011266542AEA7470DA0833A34BDFCC4AB77F6B)
2. 确认终点：选择连续稳定发出的第一帧vsync信号作为终点，而非不稳定vsync信号，是因为非连续的vsync信号不一定触发界面上的渲染行为。本文旨在分析从应用元素点击到应用界面开始变化的点击时延问题，因此选择连续稳定渲染的第一帧vsync信号作为终点。

   **图4** Trace终点

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/Pgjs6afQS9GtrhvMq9BhOw/zh-cn_image_0000002835942379.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=63434B1D380ED07EE5EF11E665E52DFC2ED8F6A90634C1158481A11EE94C1396)

   从图中可以看出，后续动画已经达到最大帧率，说明无响应发生在图中区域内。
3. 分析中途出现的H:ReceiveVsync信号可以发现，在无响应阶段出现了几帧，但每帧的耗时并不长。应用侧也是如此，说明在UI绘制过程中没有高负载。

   **图5** Trace帧率分析

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/icTovlVFR5meZvKR0RNQGg/zh-cn_image_0000002807502386.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A2BC2DB1C7DE00B3419C8902F109AC522A10CAD95738229A8C56A41B48E3DE3)
4. 在此过程中，应用长时间占用CPU，原因可能是进行了大量的计算。

   **图6** 可能耗时原因

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/cPzDuDS0Rheym5LvtRkj3A/zh-cn_image_0000002807782378.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=4611D0837B56A14E28E6C5B8C1F37CBCA28317BF3C24E51E26ABF45B8BECAEC3)

经过前面的分析，应用侧发现Web侧可能产生了大量计算。此时，需要使用Devtools工具进行进一步分析。

### 使用Devtools进行分析

参考此链接使用Devtools调试前端页面：[使用Devtools工具调试前端页面](../harmonyos-guides/web-debugging-with-devtools.md)。

抓取的DevTools泳道图如下图所示，本章节分析可能发生的异常区域：

**图7** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/47/v3/lBzzbPK0QUS4yjq5V3PmGQ/zh-cn_image_0000002835662379.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=1DBED077425A3551659574D4C00C882200DE3BFE873CE01376F2936D13063EFE)

* 区域1：该处为起点，输入Event搜索点击事件。
* 区域2：该处为组件加载区域，主要是JS执行。
* 区域3：该处为响应终点，Frame泳道第一帧送显。
* 区域4：该区域为动画区域，负责执行动画。
* 区域5：该区域为空白，通常是由于setTimeout等延迟函数导致。

由于此页面不涉及网络交互，因此未标记网络区域等部分区域，后续将提供示例。

## 常见问题分析实例

在H5页面点击切换场景中，Web组件已初始化，点击事件由Web内部处理。该过程主要发生在下图的1、2、3、4区域。

**图8** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Hynq2N3qS7yhgRS-uISsaQ/zh-cn_image_0000002835942381.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=030CBAEDBB72BA3D8F322D03812B3A38FF34BEB3A20FD0142E6A6FCBEE214797)

当点击时会执行以下流程：

1. Web导航等待主页面渲染出第一个非空白帧。
2. 主页面主资源下载解析渲染，之后子资源交错下载解析渲染。
3. 主资源渲染完成，若为非空白帧，唤起导航动画，页面响应。
4. 主资源渲染完成，若为空白帧，Web会丢弃，后续子资源渲染出的第一个非空白帧，唤起导航动画，页面响应。

响应慢通常由以下原因导致：

1. 主资源渲染组件结构复杂，耗时较高。
2. 主资源为空，子资源动态加载，导致第一帧显示延迟。

本文将分别介绍组件加载异常、网络异常、动画异常和空白区域异常。

### 组件加载区域异常分析

对应下图中的区域2：可以记录此段内容的加载耗时。

**图9** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/5O6VWgrSSbyFTWC7liTRrg/zh-cn_image_0000002807502388.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=753CF20D49DF429443EF69963C5CC615B2BB3AFA7CECC84D3178080688C326E9)

此处异常点通常为：

1. 区域耗时较长，例如区域2耗时约290ms，是一个优化点。
2. 多个区域涉及加载渲染组件，这可能是动态加载组件，时延较高。此时，可以观察到大量调用的myFun1，点击左下方可跳转到源码：

**图10** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/04/v3/vk1azL0oR7G5QjoSaSkg7g/zh-cn_image_0000002807782380.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=174C34FC4ED60238855709985B86AB8A4AA5D7423205371DEAFC6E499C61BC81)

源码耗时如下图所示：

**图11** 源码耗时

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ba/v3/eCo1jSq6SU-t30qE2588Hw/zh-cn_image_0000002835662381.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=372F1E19ACDC67CC8F13C79158F4B199816771AA6A40EDD017B5DE6F1FF60F8E)

如图所示，源码处会显示具体方法的耗时。此时可以发现myFun1()方法采用了递归，大幅增加了CPU的运算耗时，导致响应延时。将递归方法myFun1优化为循环方法myFun2，时间复杂度从O(2^n)降低到O(n)，在该场景下能显著减少耗时。经测试，myFun2的实际耗时在微秒级别，无法使用DevTools工具统计，建议使用其他方法进行函数耗时统计分析。

### 网络区域异常分析

网络耗时占比异常通常发生在响应阶段，表现为网络请求完成后执行JavaScript或任务时阻塞线程，导致整体耗时显著增加。具体见图中的区域2：

**图12** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/UweXf0UISWuCANdTx0Tzjg/zh-cn_image_0000002835942383.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=FEE6478F634BC4BB55B9586718A208EBAAE775FED57C5E6F178B72B9F47C9B3E)

### 动画区域异常分析

如果区域4中测试的响应时间的Trace起点到终点的时间相差很大，动画区域可能会出现异常。常见的异常包括页面背景色为透明，动画曲线呈现先慢后快的特点，导致动画弹出起点时透明度在视觉上没有变化。

**图13** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/42o4W5tYSOWmtRCVZb-Fiw/zh-cn_image_0000002807502390.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=3EFEDFFEA7B8647D7F4979BB18993AA424D699E0685690607AD7309F1587D594)

### 空白区域异常分析

对应下图中的区域5：

**图14** DevTools泳道图区域划分

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/2YBXVy6USyGReM0MY5Rcew/zh-cn_image_0000002807782382.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B7DF9FEA186224C1D5992A97CB24CCCDFC1C6A2234A34E783F55AF1B6C7CA91)

此处的异常点通常为：

1. 网络请求时间过长，导致页面元素无法及时渲染显示。
2. 定时器等待后，可在空白区域找到与定时器相关的函数执行。

发现代码中有await delayFun(500)这种定时器延迟函数，优化方法是移除冗余延迟函数。

经过上述分析步骤的优化，此时再次调用DevTools进行分析：

**图15** 优化后的泳道图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/n2PZeE6XRy-W8NmfXQZA0Q/zh-cn_image_0000002835662383.png?HW-CC-KV=V1&HW-CC-Date=20261216T091522Z&HW-CC-Expire=31536000000&HW-CC-Sign=58D42FA93C7C468EE50C5CDD29FE9E1503378DC51BE28B7F63024232D277E674)

可以看出耗时明显减少，回归正常水平。

## 总结

通过以上步骤，使用录屏、Trace工具和DevTools分析，可以定位并解决Web页面点击响应时延问题。
