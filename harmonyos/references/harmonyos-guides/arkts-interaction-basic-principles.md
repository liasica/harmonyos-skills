---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/arkts-interaction-basic-principles
title: 交互基础机制说明
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > UI开发 (ArkTS声明式开发范式) > 添加交互响应 > 交互基础机制说明
category: harmonyos-guides
scraped_at: 2026-12-19T07:27:16+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:04ae40359641df77d1d6f5e8a31bb97d49c1ddece7d5e2d64a073d9c7c6c2916
---

对于[触摸事件](../harmonyos-references/ts-universal-events-touch.md)、[鼠标事件](../harmonyos-references/ts-universal-mouse-key.md)、[轴事件](../harmonyos-references/ts-universal-events-axis.md)等指向性事件的交互，交互框架基于坐标信息进行命中测试确定事件和手势的响应目标，即收集形成响应链，系统会根据触控事件的坐标、类型等信息，结合UI布局，将事件发送给对应UI组件。多个事件可以组合触发手势或其他功能，如长按、点击、拖拽。

## 事件交互流程

事件交互流程是指当ArkUI接收上游发送的Touch类触控事件或Mouse类触控事件后，根据开发者设定的各类参数，收集事件响应链并分发至各组件以触发回调的整个过程。该流程可以概括为以下三个步骤：

1. 事件产生

   硬件输入设备通过驱动、多模等模块，将事件上报至目标的ArkUI实例。ArkUI在渲染管线中进行统一处理。
2. 收集事件响应链并分发事件

   事件响应链是事件交互流程的核心，管线在接收事件后，将通过触摸测试建立事件响应链，通过响应链决策事件分发以及手势合成。

   （1）触摸测试

   当管线接收到起始触控事件后，将根据起始触控事件的坐标和组件位置进行触摸测试，最终建立事件响应链。开发者可以通过设置属性影响事件响应链的形成。

   （2）分发事件至Touch事件响应链

   构建事件响应链后，触控事件将根据Touch事件响应链分发至目标组件。

   （3）分发事件至手势响应链并进行手势识别

   各组件上设置的手势在通过触摸测试后，还会形成手势响应链。触控事件送入手势响应链后会与其它事件组合产生手势，手势之间再经过竞争，最终触发符合条件的手势回调。

   （4）事件拦截

   事件响应链建立前，开发者可以配置触摸测试属性从而影响到事件响应链的形成。当事件响应链建立后，开发者可以通过设置接口实现事件拦截，从而改变事件分发的流程。

   当分发事件至Touch事件响应链时，开发者可以通过设置触摸事件拦截，防止触摸事件继续传递给响应链的后续节点。

   当分发事件至手势响应链时，开发者可以通过设置手势拦截阻止手势响应。
3. 触发回调

   在收集事件响应链时，开发者绑定的回调函数将被同步收集。完成事件响应链的收集及事件分发后，符合触发条件的事件和手势对应的回调函数将被触发。

## 事件响应链

事件响应链是指通过触摸测试收集到的、能够响应本次交互的所有组件组成的有序链条。当用户触摸屏幕时，系统会从触摸点位置开始，遵循右子树优先的后序遍历顺序（即从最内层组件开始，自下而上、从右到左逐层向外收集），形成完整的响应链。

ArkUI事件响应链收集，根据右子树（按组件布局的先后层级）优先的后序遍历流程。下面通过一个示例来介绍响应链收集的流程，示例伪代码如下：

```ts
build() {
  StackA() {
    ComponentB() {
      ComponentC()
    }

    ComponentD() {
      ComponentE()
    }
  }
}
```

其中A是最外层组件，B和D是A的子组件，C是B的子组件，E是D的子组件。界面效果示例以及组件树结构图如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/GpX5I4-FQBu7cXISVGRLAw/zh-cn_image_0000002838523565.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=A3DA530F4B14710E75EB7F04F33F3808BAF7A5DF09B51024BC2CB8607463F3E9)

用户触摸的动作如果发生在组件C上，事件响应链收集的流程如下，根据右子树（按组件布局的先后层级）优先的后序遍历流程，因为触摸点不在右边的树上，所以事件会从左边树的C节点开始往上传，触摸事件（onTouch事件）是冒泡事件默认会向上一直传递下去，直到被消费或者丢弃，允许多个组件同时触发。最终收集到的响应链是C->B->A。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a1/v3/nfU0z_t5R0uP6IypatCIuA/zh-cn_image_0000002810523662.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=4B24394C93644F57B1D0DF3A70A3417C4C81F1C897D750E42929FB78C62B0507)

用户触摸的动作如果发生在组件E上，事件响应链收集的流程如下，根据右子树优先的后序遍历流程，所以事件会从右边树的D节点开始往上传。虽然触摸点在组件D和组件B的交集上，但组件D的[hitTestBehavior](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md)属性默认为HitTestMode.Default，D组件收集到事件后会阻塞兄弟节点（组件B），所以没有收集组件A的左子树，最终收集到的响应链是E->D->A。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/ZBQARzp_TjqlINJQr6FplA/zh-cn_image_0000002838483597.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D86D889C781360470D5D601C758D4DE6E77641995345E29141422DC636E4AF9)

上面介绍的事件响应链是系统默认的行为，如果需要改变响应的成员，比如触摸组件E的时候，希望把事件传递给B，开发者可以通过设置D组件的hitTestBehavior属性为HitTestMode.None或者HitTestMode.Transparent来实现，比如设置为HitTestMode.Transparent，那么组件D自身进行触摸测试，同时不阻塞兄弟及父组件。最终收集到的响应链是E->D->B->A。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/03/v3/h8I7iNkOThKTS-GobkcMgQ/zh-cn_image_0000002810363670.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=43187629ADCB158A0529B211CC94E6E4411655F0FB372E5C13A3EEFF524250C5)

如果触摸组件E时，仅组件E响应触摸事件，其它组件不响应触摸事件。可以通过[TouchEvent](../harmonyos-references/ts-universal-events-touch.md#touchevent对象说明)的stopPropagation()方法来阻止事件冒泡，阻止触摸事件往上传递；也可以通过设置E组件的hitTestBehavior属性为HitTestMode.Block来实现，那么最终收集到的响应链成员只有组件E。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/sEdU-C3OT_aUdjPGZA2Pug/zh-cn_image_0000002838523567.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=97491546FE04F46BB088DB926B264F16C7DD2353892BF480D2BA1D5FF21CD706)

除了hitTestBehavior和stopPropagation，影响事件响应链的更多因素可以参考：[触摸测试控制](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md)。

下图展示了组件树的层级结构与事件响应链的收集过程。图中父、子节点分别对应父组件和子组件，左子树和右子树对应兄弟组件，右子树对应的组件会显示在左子树对应组件的上方。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/C3kG_VxWSFOwbcaSBvo4-A/zh-cn_image_0000002810523664.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1F3360DCD55DB847646518D257E9F72DA531D6499902BE4810FD317B306F664)

通过[hitTestBehavior](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md#hittestbehavior)属性可以设置组件的触摸测试模式。在本示例中，所有组件的触摸测试模式均设置为[HitTestMode](../harmonyos-references/ts-appendix-enums.md#hittestmode9).Default。如果用户点按的动作发生在组件5上，则响应链收集过程如下：

1. 系统检测到触摸点落在组件5上，组件5被收集。
2. 向上冒泡至父组件3，组件3被收集。
3. 由于组件3的触摸测试模式为HitTestMode.Default，收集到事件后会阻塞兄弟节点，因此组件2不会被收集。
4. 继续向上冒泡至根组件1，组件1被收集。

因此最终收集到的响应链以及组件先后关系是5、3、1。

## 触摸测试

触摸测试即touch test，也称为命中测试（hit test），是在用户交互开始前，系统确定哪些组件上的事件或手势能够参与此次交互响应的过程。

### 实现原理

对于指向性基础事件的派发，系统不会直接从页面根节点递归遍历所有组件节点，而是在首次事件发生时确定能够响应此次交互的组件范围，即识别用户点击的组件。对于未被点击的组件，在此次交互中将不会有任何响应。这一过程称为命中测试（hit test/touch test）。系统依据组件响应热区是否包含事件坐标来判定是否被点击。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/ElQxDM1RQzevUovlQf8f6w/zh-cn_image_0000002838483599.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8EEF05E55A8369DF72F8EB6D9AC149CEE55B001FE7BBF55B1D8ED55AE4BB4F1)

当用户触发按下事件时，系统将自上而下、自右向左遍历组件树，收集每个组件上绑定的手势和事件，然后将这些信息逐级向上冒泡至父组件进行整合，最终构建完整的事件响应链。

假设T点为用户按下的位置（Touch Down），则A、B、D组件将被判定为命中，这些组件组成的链条被称为本次交互的响应链。基础事件将在该响应链上进行传递，首先传递给叶子节点，随后传递给父节点，逐层向上传递，这一过程称为事件冒泡。

以下是描述命中测试过程的流程图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/tjKJMVxoT6KDIAamPwMywQ/zh-cn_image_0000002810363672.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=DBC7C297056AC74AABDE24DE5D7675FF8C6081EFBF7845667FD52347158DF3CE)

如图所示，当起始事件被分发至组件时，组件会收集自身绑定的手势与事件，随后将收集结果传递给父组件，直至达到根节点。若组件透明、已从组件树中移除，或事件坐标不在组件响应热区范围内，将不会触发收集过程，父组件接收的反馈为空。除此之外，所有组件均会执行手势与事件的收集，并将结果反馈给父组件。

### 干预命中

应用可以通过以下几种方式对命中结果进行干预，从而影响最终的响应范围，即控制哪些组件能够被收集到。

| 干预方式 | 功能描述 | 对应接口 | 说明 |
| --- | --- | --- | --- |
| 触摸热区设置 | 设置组件能够响应用户交互的热区范围。 | [responseRegion](../harmonyos-references/ts-universal-attributes-touch-target.md#responseregion) | 1.热区会被用来识别用户手指落下的位置是否在热区范围内，只有在范围内的才会被收集；  2. 热区也会影响一些手势的判定，比如点击，只有当在热区范围抬手时才会被触发。 |
| 触摸热区设置 | 设置组件能够响应鼠标交互的热区范围。 | [mouseResponseRegion](../harmonyos-references/ts-universal-attributes-touch-target.md#mouseresponseregion10) | 设置一个或多个鼠标触摸热区。功能与responseRegion类似，但仅对鼠标事件生效。 |
| 触摸热区设置 | 设置组件的触摸热区列表。 | [responseRegionList](../harmonyos-references/ts-universal-attributes-touch-target.md#responseregionlist22) | 设置组件的触摸热区列表，可指定每个热区适用的输入工具类型（如鼠标、触摸等）。调用该接口时，responseRegion与mouseResponseRegion接口不再生效。从API version 22开始支持。 |
| 触摸测试控制 | 干预自身及其他组件收集结果。 | [hitTestBehavior](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md#hittestbehavior) | 与onTouchIntercept效果相同，但是hitTestBehavior是静态配置。 |
| 自定义事件拦截 | 干预自身及其他组件收集结果。 | [onTouchIntercept](../harmonyos-references/ts-universal-attributes-on-touch-intercept.md#ontouchintercept) | 当用户触发按下事件时，系统开始收集当前位置下所有需要参与事件处理的组件时触发，应用可通过该回调返回一个HitTestMode值，进而影响系统收集子节点或兄弟节点的行为。可以通过该回调达到动态控制交互响应的效果，如某些组件，根据业务状态的变化，可能有时候需要参与交互，有时候不需要参与交互。  与hitTestBehavior效果相同，但是onTouchIntercept是动态回调。 |

1. 触摸热区设置

   默认情况下，组件的响应热区即为组件自身的位置和大小，这与用户看到的范围相一致，从而最大程度地保证用户操作的手眼一致性。在极少数情况下，应用需调整热区大小以限制或扩大组件响应的操作范围。

   ArkUI提供了以下三个接口来设置组件的触摸热区：

   * **responseRegion**：设置一个或多个触摸热区，适用于所有输入设备类型（如触摸、鼠标等）。从API version 8开始支持。
   * **mouseResponseRegion**：设置一个或多个鼠标触摸热区，仅对鼠标事件生效。从API version 10开始支持。
   * **responseRegionList**：设置组件的触摸热区列表，可为每个热区指定适用的输入工具类型。调用该接口时，responseRegion与mouseResponseRegion接口不再生效。从API version 22开始支持。

   响应热区影响指向性事件的派发，通过与组件自身区域的相对关系进行指定，可以指定一个或多个区域，将组件的响应热区分割为多个部分。

   **说明** 

   x和y可以设置正负值百分比。当x设置为'100%'时表示热区往右偏移组件本身宽度大小，当x设置为'-100%'时表示热区往左偏移组件本身宽度大小。当y设置为'100%'时表示热区往下偏移组件本身高度大小，当y设置为'-100%'时表示热区往上偏移组件本身高度大小。

   width和height只能设置正值百分比。width：'100%'表示热区宽度设置为该组件本身的宽度。比如组件本身宽度是100vp，那么'100%'表示热区宽度也为100vp。height：'100%'表示热区高度设置为该组件本身的高度。

   百分比相对于组件自身宽高进行计算。

   以下是一个绑定多个热区范围的示例：

   ```typescript
   @Entry
   @Component
   struct FocusOnclickExample {
     @State text: string = '';
     @State number: number = 0;

     build() {
       Column() {
         Text(this.text)
           .margin({ bottom: 20 })
         // 请将$r('app.string.button')替换为实际资源文件，在本示例中该资源文件的value值为"按钮"
         Button($r('app.string.button'))
           .responseRegion([
             {
               x: 0,
               y: 0,
               width: '30%',
               height: '100%'
             }, // 第一个热区为按钮的左侧1/3区域
             {
               x: '70%',
               y: 0,
               width: '30%',
               height: '100%'
             },// 第二个热区为按钮的右侧1/3区域
           ])
           .onClick(() => {
             this.number++;
             this.text = 'button' + this.number + 'clicked';
           })
           .width(200)
       }.width('100%').justifyContent(FlexAlign.Center)
     }
   }
   ```

   上面的代码可以将按钮切分成了3部分，中间40%的区域不响应点击，而两侧的剩下部分可响应。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/DU65AyKmRt20MD9_E3XxQg/zh-cn_image_0000002838523569.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=56CB48341114485ACE4997CC696CF2D1522E7245B020A36D2D09684B6C0BE911)
2. 触摸测试控制

   在组件上绑定[触摸测试控制](../harmonyos-references/ts-universal-attributes-hit-test-behavior.md)时，可能影响兄弟节点和父子节点的触摸测试。子组件对父组件的触摸测试影响程度取决于最后一个未被阻塞触摸测试的子组件状态。

   开发者可以通过配置触摸测试控制，来实现阻塞组件自身或其他组件的触摸测试。

   * HitTestMode.Default：默认不配置hitTestBehavior属性，自身如果命中会阻塞兄弟组件，但是不阻塞子组件。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/79/v3/kgX3KO1NSXeMttTVt6XirQ/zh-cn_image_0000002810523666.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE6DE7E5F0924409160944B3CDB59B0E823D776C9243E4AD6A3C1E6C911CA02B)
   * HitTestMode.None：自身不接收事件，但不会阻塞兄弟组件或子组件继续做触摸测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/g6T6hE9FQR221S8LERJCxA/zh-cn_image_0000002838483601.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=4DBEC05F86FBB8752BF320AC4595412404B20BF494D75DEF155B48840DF7F135)
   * HitTestMode.Block：阻塞子组件的触摸测试，如果自身触摸测试命中，会阻塞兄弟组件及父组件的触摸测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/06/v3/69Q2q2IaQnm5XyiX-mBrmQ/zh-cn_image_0000002810363674.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=16131BDED2BABA66D0878000B5A6EED84D118EFA7BEC36823FF7066E548C0AEE)
   * HitTestMode.Transparent：自身进行触摸测试，同时不阻塞兄弟组件及父组件。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f5/v3/HlmYEbLRR9a07d0lohJsFg/zh-cn_image_0000002838523571.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=202A5663128A7E5A43D739BC2394060ADC13A247EC3802CA2F98E3332CCC92DB)
   * HitTestMode.BLOCK\_HIERARCHY（从API version 20开始支持）: 自身和子节点响应触摸测试，阻止所有优先级较低的兄弟节点和父节点参与触摸测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/kd9xnVGzRMiFwFY2tefCRA/zh-cn_image_0000002810523668.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=92360835A6FBE9BBA50DC7943F4BF6FF8CCAE6EDDB750314F0A21C8799322796)
   * HitTestMode.BLOCK\_DESCENDANTS（从API version 20开始支持）: 自身不响应触摸测试，并且所有的后代（孩子，孙子等）也不响应触摸测试，不会影响祖先节点的触摸测试。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9f/v3/jBvM39DzQkiZOldJNJS9MQ/zh-cn_image_0000002838483603.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=8FFB6F46B764E6204A88159A78DB769339B3B7D2B000F9E00CB2074E30C8E88D)
3. 自定义事件拦截

   当用户执行按下操作时，将触发组件上绑定的[自定义事件拦截](../harmonyos-references/ts-universal-attributes-on-touch-intercept.md)的回调。开发者可根据应用状态，动态调整组件的hitTestBehavior属性，进而影响触控测试的流程。

## 禁用控制

设置了[禁用控制](../harmonyos-references/ts-universal-attributes-enable.md)的组件及其子组件不会发起触摸测试过程，而是直接返回组件的父组件继续触摸测试。

## 安全组件

ArkUI包含的安全组件有：[使用粘贴控件](pastebutton.md)、[使用保存控件](savebutton.md)等。

安全组件当前对触摸测试影响：如果有组件的[z序](../harmonyos-references/ts-universal-attributes-z-order.md)比安全组件的z序靠前，且遮盖安全组件，则安全组件事件直接返回到父节点继续触摸测试。

## 事件冒泡

基础事件在响应链上的传递遵循冒泡机制，即最内层组件优先处理，再逐层往父组件传递该事件，任意一层组件可主动终止本次事件的继续传递，即终止冒泡。但需要注意的是，终止冒泡并不会中断父组件对手势的响应处理。

stopPropagation可终止冒泡。如下图所示，以Touch事件为例，当一个Touch事件传递至C节点时，如果调用了该事件上的stopPropagation接口，则B节点和root节点将不再接收到此事件，但B节点上的手势对象仍能接收和处理该Touch事件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3e/v3/sHcbEjCNTYW_RQGLLaqXtA/zh-cn_image_0000002810363676.png?HW-CC-KV=V1&HW-CC-Date=20261218T232715Z&HW-CC-Expire=31536000000&HW-CC-Sign=80DF1BBA89CB7CEF9C61AA14663566A4D7E030BB9ACCE0F01817F7878F6B3DB8)

**说明** 

stopPropagation干预事件冒泡时，应注意对同一事件的不同类型（如Down/Move/Up）采用一致的规则，避免上层节点仅接收到部分类型事件，导致事件不闭环的情况，例如B节点仅接收到Down事件，而未接收到Up事件，这会影响B节点上的事件完整性（对于指向性按下操作类交互产生的事件，确保事件的完整性是必要的）。

## Cancel事件

当处理基础事件时，会发现存在多种具有Cancel类型的事件，如[TouchType](../harmonyos-references/ts-appendix-enums.md#touchtype).Cancel、[MouseAction](../harmonyos-references/ts-appendix-enums.md#mouseaction8).CANCEL等。系统在特定场景下发送此类事件，例如在拖拽操作中，当通过手指或鼠标拖动一个支持拖拽（onDragStart）的对象时，由于拖拽动作需达到一定位移阈值才能触发，因此在触发[onDragStart](../harmonyos-references/ts-universal-events-drag-drop.md#ondragstart)之前，应用将正常接收到Touch或Mouse事件。一旦拖拽动作开始，系统将发送Cancel事件，告知应用普通基础事件已结束。

Cancel的含义与Up相同，均表示事件处理结束。若在处理Up/Release的场景中，亦应同时处理Cancel。
