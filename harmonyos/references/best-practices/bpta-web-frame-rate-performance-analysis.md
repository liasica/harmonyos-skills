---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-web-frame-rate-performance-analysis
title: Web帧率问题分析
breadcrumb: 最佳实践 > 性能 > 性能分析 > Web帧率问题分析
category: best-practices
scraped_at: 2026-12-19T07:35:32+08:00
doc_updated_at: 2026-12-16
content_hash: sha256:9218ad80e718b1be7416999bbbef7fb101a99762d33ce899f2ff8b5b9088d3cb
---

## 概述

在数字化时代，页面的滑动性能直接影响应用的流畅度和用户体验。流畅的使用体验，可以提升用户的满意度。

在Web应用中，滑动帧率是衡量用户体验流畅度的关键指标。帧率（Frames Per Second, FPS）指每秒钟屏幕更新的次数，较高的帧率能提供更流畅的视觉体验。然而，在实际应用中，受计算资源限制、Web页面或应用实现问题等多种因素影响，滑动过程中可能因渲染内容无法在单帧周期内完成绘制，而导致丢帧，从而影响用户体验。本文主要分析了三方应用在滑动时产生丢帧现象的常见原因，并提供了相应的解决方案。

## Web滑动渲染流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ff/v3/CQc19hdxSras_xZeeS21cA/zh-cn_image_0000002838552545.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=C322C3E04B68DEF04806713274FD8373964EEEA9D3DCE657EE3834BA099484E0)

ArkWeb（HarmonyOS的Web引擎，负责Web页面的渲染、JS执行与交互处理）子泳道聚合了Web相关线程的trace信息，通过分析Web渲染过程关键函数的trace点，可以分析出每一帧的执行流程，图为[异步渲染模式（默认）](../harmonyos-guides/web-render-mode.md#异步渲染模式默认)下ArkWeb滑动过程中的渲染流程图，其聚合的Web线程信息如下：

* H:RosenWeb：用于记录准备提交给Render Service进行统一渲染的数据量。
* Compositor：合成线程，负责图层CPU指令合成，承载动态效果。
* CompositorGpuThread：用于从GPU获取渲染结果和将合成的buffer送至图形子系统执行渲染。
* Chrome\_InProcGpu：光栅化。
* VSyncGenerator：图形侧Vsync信号，用于定时生成Vsync信号，通知渲染线程或动画线程准备下一帧的渲染。
* VSync-Webview：用于接收图形侧发送的Vsync信号，并根据信号触发WebView页面的渲染或重绘。
* VizCompositorThread：绘制信号监听线程，向图形请求Web下一帧Vsync信号，触发系统Web相关绘制或执行。
* Web应用Render线程：以Render结尾的线程，主要用于图形渲染任务，包括HTML、CSS解析，进行分层布局绘制以及输入事件的处理。

由于Web渲染为异步流水线，图中仅标识的相同颜色的**关键函数**需在一帧内完成，且每个Vsync周期（VSyncGenerator线程）需要完成一次这些关键函数的执行。这些关键函数可能被各种因素阻塞，需从CPU唤醒关系分析实际情况和原因。

## Web滑动丢帧分析方法

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/ftyMsYBTQbeEXRw4nR90yw/zh-cn_image_0000002810392614.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=986E66AB4C390AD4F1C184772CDEC4AC01465AAC029E2FAFA45C333270DC6C5E)

1. 确定是否存在丢帧问题：使用DevEco Profiler或录屏工具辅助分析，确认Web组件是否存在丢帧问题。若存在问题，则执行后续分析逻辑。
2. 确认关键性能瓶颈：找到异常耗时trace点。
3. 根据问题点选择合适的优化策略。
4. 查看优化效果：优化后重新抓取Trace，确认是否还存在卡顿丢帧。

### Web滑动丢帧分析工具

DevEco Profiler是DevEco Studio提供的场景化调优工具，开发者可通过该工具来确定Web滑动丢帧次数，DevEco Profiler的基本使用方法请参考[DevEco Profiler调优工具简介](../harmonyos-guides/ide-profiler.md)。

### 使用Profiler抓取Trace，根据判断web动效起始点和终点

页面滑动一般分为两个阶段：拖滑和抛滑。拖滑指触摸屏幕时的滑动。抛滑（惯性滑动）指在手指离开屏幕后，页面仍以一定速度滑动。

在应用主线程有如下trace点，可以判断整个滑动的起始点。

InputRouterImpl::FilterAndSendWebInputEvent | type=GestureScrollBegin代表滚动事件的起始点；

InputRouterImpl::FilterAndSendWebInputEvent | type=GestureScrollEnd代表终点；

RenderWidgetHostInputEventRouter::DispatchTouchscreenGestureEvent | type=GestureFlingStart代表抛滑起始点。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/NccLKdxYShSms58jJ0aI5Q/zh-cn_image_0000002838672555.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=3DAD6E8FE5CBD2B8A32428A35EFE6CD3BB1933CAF358521640E647ACE537A88E)

### 从最终结果倒推，找到丢帧时间点

Web为自渲染模式，丢帧判定需基于RosenWeb的buffer缓存状态：当VSyncGenerator生成RS信号时，若RosenWeb泳道标识的buffer个数为0，则说明发生丢帧；有缓存时则不视为丢帧。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/mHmjhZwPT5q64HcawWsh9g/zh-cn_image_0000002810392604.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=82F865683441D6141B0510832D532B42DF188E5CFD1B2FFC063122FC0E247919)

### 寻找丢帧原因

定位到丢帧点后，往前推导几个Vsync周期确定具体原因。Web滑动丢帧通常归为两类：执行超时或缺少必要渲染条件导致渲染中断。

对应用开发者而言，问题多源于网页性能不佳或应用中存在耗时异常的业务逻辑。开发者需关注相关线程执行耗时异常导致的丢帧问题。结合Web滑动渲染流程图，排查应用主线程、VizCompositorThread、CompositorGpuThread等线程是否存在耗时异常。

## web滑动卡顿优化实践案例

本文主要总结了常见的三方应用实现导致出现滑动丢帧的原因与解决方案。

### 业务逻辑阻塞web手势正常下发

手势事件下发是动效的起点，在页面滑动的过程中，Web内核需通过手势事件生成的偏移量来绘制页面，因此每一帧都应该有手势事件下发，如果应用主线程长时间阻塞逻辑，会导致Web在这一帧无手势下发。确认应用主线程是否存在业务阻塞逻辑，如果有长时间阻塞逻辑，那么需要通过Profiler工具（[DevEco Profiler调优工具简介](../harmonyos-guides/ide-profiler.md)）抓取trace，确认这一段running的来源。

1. **使用离线Web组件阻塞应用主线程**

   **问题描述**

   某应用在web页面第一次滑动过程中出现概率丢帧卡顿。

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/fsW-Tg8DROOV7KM6k_eWXQ/zh-cn_image_0000002810552626.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CF8E70D4A6B7C84AA18D141DAEF3719E68EB149AFBC1F73CE85AC2C3066B2F9)

   **根因分析**

   a. 应用跳转到某Web页面时，同时创建一个空白的离线Web组件，以加快其他页面的加载速度。

   b. 页面加载完成后，用户滑动页面时，恰好触发离线Web组件的创建。

   c. 离线Web组件的创建阻塞了应用主线程，Vsync信号到来时，Web手势无法正常下发，在这一个Vsync周期内ArkWeb无法完成绘制，未产生buffer。

   d. 下一个Vsync信号下发时，RosenWeb = 0，图形侧无法获取buffer进行送显，导致丢帧。

   **优化方案**

   建议应用在系统空闲时间创建离线Web组件。
2. **大量JSB（JavaScript Bridge是HarmonyOS中JS与Native层之间的通信桥梁）任务阻塞应用主线程**

   **问题描述**

   某应用在某页面，每次滑动都丢帧卡顿。

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/62/v3/hPnlZScRTCa9cibtk7tQeQ/zh-cn_image_0000002810392620.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=7B355DB0AD420B147D9276DC724944DCCDFAE3E6AFFC950D78D89B0156A327A4)

   **根因分析**

   a. 应用在某个Web组件中，使用[javaScriptProxy()](../harmonyos-references/arkts-basic-components-web-attributes.md#javascriptproxy)接口或[registerJavaScriptProxy()](../harmonyos-references/arkts-apis-webview-webviewcontroller.md#registerjavascriptproxy)接口将应用侧代码注册到前端页面中，注册完成之后，前端页面中使用注册的对象名称就可以调用应用侧的方法。

   b. 用户在滑动页面的过程中，Web页面与原生应用进行交互，触发JSB任务。

   c. JSB通信任务阻塞了应用主线程，Vsync信号到来时，Web手势无法正常下发，在这一个Vsync周期内ArkWeb无法完成绘制，没有buffer产生。

   d. 下一个Vsync信号下发时，RosenWeb = 0，图形侧无法获取buffer进行送显，导致丢帧。

   **优化建议**

   a. 如果JSB是由滑动事件（如onscroll）触发的，控制JS侧调用频率。

   b. JSB回调执行时，默认是在应用的主线程。如果回调里涉及复杂计算、文件IO或数据库等操作，将任务抛到**任务池**（[taskpool.execute](../harmonyos-references/js-apis-taskpool.md#taskpoolexecute)）去执行 ，并迅速返回。
3. **JSView: ExecuteRerender（ArkUI中执行组件重渲染的函数，在应用主线程上运行）逻辑长时间阻塞应用主线程**

   **问题描述**

   某应用在某页面，每次滑动出现概率丢帧。

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/2eA936blRTmQpk4xBJoPhg/zh-cn_image_0000002838672553.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=6F777D98D4F9C08C4DE4F07ED162243928CAF166A030E2FD62418B94A617BA35)

   **根因分析**

   a. 在某个同时包含ArkUI和Web组件的页面中，定义了一些**状态变量**（被 @State, @Prop, @Link, @StorageLink 等装饰器修饰的变量，详见ArkUI[状态管理概述](../harmonyos-guides-V5/arkts-state-management-overview-V5.md)），某些ArkUI组件的一些属性关联这些状态变量。

   b. 在Web页面滑动的过程中触发了这些状态变量数值的变化，Web 组件所在的父组件或兄弟组件中存在状态变更，触发了整颗视图树的 build() 函数（ArkUI框架中用于构建页面的核心函数）重新执行。

   c. 在触发组件更新的过程中，业务可能绑定一些耗时的业务逻辑，导致JSView: ExecuteRerender执行耗时长。

   d. JSView: ExecuteRerender执行耗时长阻塞了应用主线程，Vsync信号到来时，Web手势无法正常下发，在这一个Vsync周期内ArkWeb无法完成绘制，没有buffer产生。

   e. 下一个Vsync信号下发时，RosenWeb = 0，图形侧无法获取buffer进行送显，导致丢帧。

   **优化建议**

   a. 检查是否在滑动监听中频繁修改了 @State 或 @Link等状态变量，减少滑动中这类变量的更新，降低重绘频率。

   b. 缩小状态变量作用域，避免全局刷新。
4. **ExecuteJSs（ArkUI中执行JS回调的函数，在应用主线程上运行）长时间阻塞应用主线程**

   **问题描述：**

   某应用在某页面，页面滑动时出现概率性卡顿丢帧。

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/84/v3/iLkAB933SIiWJfZfYdGLog/zh-cn_image_0000002810552620.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A317B159E24C71C7820429A72CEE4C8F6E7F365B3542E613C8E5E71F293994A)

   **根因分析：**

   a. 用户在滑动页面的过程中，在onScroll()等函数中执行了一些同步的应用自身耗时业务逻辑，对应trace中的ExecuteJs。

   b. ExecuteJs通信任务阻塞了应用主线程，Vsync信号到来时，Web手势无法正常下发，在这一个Vsync周期内ArkWeb无法完成绘制，没有buffer产生。

   c. 下一个Vsync信号下发时，RosenWeb = 0，图形侧无法获取buffer进行送显，导致丢帧。

   **优化建议**

   a. 应用排查是否在滑动的过程中频繁触发自身js耗时逻辑，优化耗时逻辑或对调用进行节流，降低调用频率。

   b. 尝试使用异步方式处理耗时逻辑。
5. **应用自身未知逻辑长时间阻塞应用主线程**

   **问题描述：**

   某应用在某页面，页面滑动时出现概率性卡顿丢帧。

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/PTCXEF-bTgWTwHVGFF2cmQ/zh-cn_image_0000002810552624.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA298E335F96A6951F54DD0B2170D93D0A9E6817D9A44D75C40F9A1F49FF100D)

   **根因分析：**

   a. 用户在滑动页面的过程中，长时间执行了应用自身业务逻辑阻塞了应用主线程，比如在web组件相关函数中定时执行一些耗时业务逻辑。

   b. Vsync信号到来时，Web手势无法正常下发，在这一个Vsync周期内ArkWeb无法完成绘制，没有buffer产生。

   c. 下一个Vsync信号下发时，RosenWeb = 0，图形侧无法获取buffer进行送显，导致丢帧。

   **优化建议**

   需应用自身排查是否存在不合理的业务阻塞逻辑，建议在应用代码的业务入口和出口手动调用[hiTraceMeter.startTrace](../doccenter-references/api/js-apis-hitracemeter.md#hitracemeterstarttrace)和finishTrace手动添加Trace打点，定位到耗时区域。

### 复杂的动效

1. **页面直接依赖gpuGPU硬件能力**

   **问题描述**

   某个web页面使用了一个超高精度的3D渲染，页面每次滑动经过这块动画区域就会卡顿掉帧。

   **图1**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/91/v3/qCdQo_S1TVivCUnSUxt-OQ/zh-cn_image_0000002810392618.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C488017A9A99406C9E9A662E4228CA716D02AB09CD9498835195932AC5166D)

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/aF35aBBQTKWr7PB0AnxbfQ/zh-cn_image_0000002810392608.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F12C63721F1B9144883AC8E3BBF30E34F85FF0B0CA18052D3C3FE3DC0F3892B)

   **根因分析**

   a. 问题场景的页面使用了一个高清精致的3D渲染动效，该动效直接通过WebGL调用gpuGPU进行复杂的计算，会长时间占用gpuGPU计算单元。

   b. 页面滑动经过高清动效的时候，此时开始绘制动效，gpuGPU满载工作，页面滑动渲染管线中的CompositorGpuTh需将绘制指令提交到gpu队列CompositorGpuThread需将绘制指令提交到GPU队列，此时gpuGPU满载，长时间等待gpuGPU，导致生成buffer很晚。

   c. 在等待gpuGPU过程中，Vsync信号多次下发，RosenWeb = 0，图形侧无法获取buffer去消费送显，出现多次丢帧。

   **优化建议**

   a. 对动画进行降级处理。

   b. 有复杂3D渲染动效不支持页面上下滑动有复杂3D渲染动效的页面不建议支持上下滑动交互。
2. **大量高斯模糊动效**

   **问题描述**

   某个使用了较重高斯模糊（blur）动效的页面滑动卡顿。

   **问题trace**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b2/v3/0SkWcyiIR06x7ySf2Mdflg/zh-cn_image_0000002838552547.png?HW-CC-KV=V1&HW-CC-Date=20261218T233532Z&HW-CC-Expire=31536000000&HW-CC-Sign=E62D6A13223636587C1A6EF0807D95910570146528DF5B54C2DCBD09E9AE72F3)

   **根因分析**

   a. 该网页使用了比较重的高斯模糊动效，高斯模糊并非简单的像素着色，内核会对目标区域进行**多轮卷积采样运算，**当大量使用**backdrop-filter**或**filter**属性实现高斯模糊动效时，若模糊半径（Radius）过大或模糊区域过多，会耗费大量的计算资源。

   b. 在页面滑动的过程中，会触发高斯模糊动效，渲染流程中的DirectRenderer::DrawFrame和SkiaOutputSurfaceImplOnGpu::FinishPaintCurrentFrame这两个trace点的耗时会显著增加，导致Web无法在单帧时间内生成buffer。

   * DirectRenderer::DrawFrame：该点位于VizCompositorThVizCompositorThread线程中，负责管理和调度渲染层。由于每个高斯模糊区域都需要独立的Render Pass且存在复杂的纹理依赖，合成器必须花费大量时间进行层级分析和渲染指令调度，导致合成帧的构建过程变慢。
   * SkiaOutputSurfaceImplOnGpu::FinishPaintCurrentFrame：代表GPU实际执行绘图指令的耗时。高斯模糊的卷积核随半径增大导致采样次数剧增，GPU的像素填充率达到极限，导致该阶段在执行模糊Shader和纹理写回时耗时大幅拉长。

   c. 在绘制过程中，Vsync图形侧信号下发，RosenWeb = 0，图形侧无法获取buffer去消费送显，出现多次丢帧。

   **优化建议**

   减小模糊半径，减少单页面高斯模糊的使用数量。
