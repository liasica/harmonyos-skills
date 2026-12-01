---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-arkts-memory-leak-analysis
title: 案例：ArkTS内存泄漏分析
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 优化应用性能 > 内存泄漏：Snapshot分析 > 案例：ArkTS内存泄漏分析
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:25+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:6b90e1209b40adffed785e2dc020555f6cb973bf2fde804f5019b810a8441637
---

本案例介绍如何判断应用存在ArkTS内存泄漏，以及如何通过快照对比找出ArkTS内存泄漏的原因。

## 初步识别内存问题

1. 使用[实时监控功能](realtime-monitor.md)对应用的内存资源进行监控。正常操作应用，观察运行过程中Memory泳道的变化。

   当在一段时间内应用内存没有明显增加或者在内存上涨后又逐渐回落至正常水平，则基本可以排除应用存在内存问题；反之，在一段时间内不断上涨且无回落或者内存占用明显增长超出预期，则可初步判断应用可能存在内存问题。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/CcCQnpX9S8-hvIIgjJyXHg/zh-cn_image_0000002793023734.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=743BE9BA2E727976B2F68D1FDDCC124C64964D9B1E9AA6D5A88518DB0E6E693B "点击放大")
2. 当从实时监控页面初步判断应用可能存在内存问题后，通过[深度录制](deep-recording.md)抓取应用内存在问题场景下的详细数据，初步定界问题出现的位置。Memory泳道存在Allocation或Snapshot模板中，使用Allocation或Snapshot模板录制均可。
3. 以Allocation模板为例，创建模板后，将模板中的其余泳道去除勾选，仅录制Memory泳道的数据。

   **说明** 

   其余泳道会抓取内存分配、内存对象等数据，为避免额外开销和影响分析，建议先排除录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/_RlgotBpR3m6aOhXIhaSng/zh-cn_image_0000002821743681.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7D6158C3ADA2F71DA80BF20A21D9D7FE5B59967C0EAB3B562D179D4AD4E3FA3B)
4. 点击三角按钮![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c4/v3/0rm0byacRdKxccbOsuh-dw/zh-cn_image_0000002821823685.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=5936FCA7A1D8824D33A6B49DC5B1B38336D2400CEC482D18CC901E16136D067D "点击放大")即开始录制。
5. 录制过程中，不断操作应用在问题场景的功能，将问题放大，便于快速定界问题点。
6. 点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3d/v3/9jvJRTBQSW6c7buz2mUdEA/zh-cn_image_0000002821823679.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=E5FD0F42BAC0456D6AE992B2EAF518FD4AE3409D518C808A81B7E1628E384FB2 "点击放大")
7. 录制完成后，展开Memory泳道，其中ArkTS Heap表示方舟虚拟机内存，这部分内存受到方舟虚拟机的管控。当ArkTS Heap有明显的上涨，说明在方舟虚拟机内的堆内存上可能存在内存泄漏，可以使用Snapshot模板进行下一步分析。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/czPnyHWBRo6RxhRF_hbiHg/zh-cn_image_0000002821823681.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=984CF0C2B5A8CACA79DC25E1962C64FED14989F7D0CC6B95CEDB7E5F892AB2B6 "点击放大")

## 使用Snapshot模板分析ArkTS内存问题

分析内存泄漏问题步骤如下：

1. 使用Snapshot模板录制数据；
2. 在问题场景前拍摄快照；
3. 触发问题场景后，再次拍摄快照；
4. 对比两次快照的数据，可快速找到泄漏对象并做进一步分析；
5. 当有多个对象在比较视图都存在时，可以重复多次触发问题场景后拍摄快照，分别和问题场景前拍摄的快照进行对比，观察是否有对象出现明显的线性变化趋势，进一步缩小泄漏对象的范围。

### 录制模板数据

1. 连接设备后启动应用，点击应用选择框选择需要录制的应用，选择**Snapshot**模板，点击Create Session或双击Snapshot图标即可创建一个Snapshot的录制模板。
2. 创建模板后，点击三角按钮即开始录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/VhZCCCosSFifB3lqjGN7JA/zh-cn_image_0000002821823689.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=828D367BFEB2A79C489BD25AC62420932803F17423AB2C8E636D35B490A618D0)
3. 待右侧泳道全部显示recording后则表明正在录制中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/wxw0grrMRXyUK2C5dKOlaw/zh-cn_image_0000002793023736.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=E46D9AF498C5D186D795767805B57256EF5D1E6ED95281DC83BDCCE9E5F14E2E "点击放大")
4. 拍摄第一次堆快照作为基准（点击图中①处拍摄按钮，待②处显示出紫色条块表示快照拍摄完成）。

   **说明** 

   方舟虚拟机提供了在获取快照前自动GC（Garbage Collection，对堆内存进行垃圾回收）的能力，因此拍摄快照之前不用主动触发GC。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f4/v3/xMp0le0DQamE0YO5bCjM0g/zh-cn_image_0000002821823683.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=1F76F45EF3DDC61148E63E43E03BD14E4F56DDD89997909968551288DC92544D "点击放大")
5. 多次触发内存泄漏操作。可以操作5，7，11等这种特殊的次数。比如操作了5次对比两个快照发现有很多创建了5次没释放的场景，则可能存在内存泄漏，再操作7次，如果创建了7次那就可以确认发生了泄漏。
6. 拍摄第二次堆快照。
7. 点击下图中方块按钮或者左侧停止按钮结束录制。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/49/v3/wGY1psQWTZizVOKL_5NNvg/zh-cn_image_0000002821823693.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=11ED49FCA934B6AA28FD0EC8CAFB17FC0FC14650462DB0CFAF2CE5507053F064 "点击放大")

### 分析ArkTS Heap

1. 在每次拍摄堆快照之前，虚拟机都会触发GC，所以理论上堆快照内存在的对象都是当前虚拟机已经无法GC掉的对象。我们可以将两个堆快照进行比较，来查看哪些对象是在触发问题场景时新增了且不能释放的。切换到窗口下方详情区域的**Comparison**区域，将两次快照进行对比。图中数据的含义是以Snapshot2作为基准，Snapshot2对比Snapshot1的数据变化量。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/QQyKU4xgSfOSMDoPJAZFYQ/zh-cn_image_0000002792863764.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=6D681BCA9E9336037CF2CD65F3ED56E46FDAC887AD0E91D786E9906C7B63E73F "点击放大")
2. 优先寻找与触发内存泄漏操作次数强相关、与业务代码强相关的Constructor，首先来分析这些对象是否正常。主要是按照Distance逐渐减小的方式找引用链，可以从references里面一层层去寻找，排查引用链上的可疑对象（一般指与业务代码关联的对象）。

   **说明** 

   选择一个实例节点，系统会计算从GC Roots到选定对象的最短路径，并在右侧Shortest Paths页签实时切换和展示。

## 分析Snapshot数据

### 常见对象介绍

**JSArray**

目前所有JSArray展开后为数组里的各个元素：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2/v3/b-KI1Qf3SgiIDR2SOUcl-g/zh-cn_image_0000002821823673.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=56D575F5586597A843015B624D9B2F2135180801AB02AC1EEAFF29325299F8FA)

其中\_\_proto\_\_：原型对象，所有数组的\_\_proto\_\_应该是一致的；length：内置属性访问器，可以访问数组长度。

**TaggedDict**

位于（array）标签中，一般为虚拟机内部创建的字典，ArkTS代码层面不可见。

**TaggedArray**

位于（array）标签中，一般为虚拟机内部创建的数组，ArkTS代码层面不可见。

**COWArray**

位于（array）标签中，一般为虚拟机内部创建的数组，ArkTS代码层面不可见。

**JSObject**

JSObject展开后为内部的各个属性如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/lBnOy17bTL69z2roW8Q8aQ/zh-cn_image_0000002821743667.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4E0C5B45E3BA259A2C01CA71C704906C1D38C6B8B06CDB1A54879C3E92BAA4D)

以下通过具体代码来介绍下实例化对象、声明对象、构造函数间的关系：

```screen
// HelloWorldPage.ets
class People {
  old: number
  name: string
  constructor(old: number, name: string) {
    this.old = old;
    this.name = name;
  }
  printOld() {
    console.log("old = ", this.old);
  }
  printName() {
    console.log("name = ", this.name);
  }
}

@Entry
@Component
struct HelloWorldPage {
  @State message: string = 'Hello World';
  private people: People = new People(20, "Tom");

  build() {
    Row() {
      Column() {
        Text(this.message)
          .fontSize(50)
          .fontWeight(FontWeight.Bold)
      }
      .width('100%')
    }
    .height('100%')
  }
}
```

采集到的snapshot数据如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/KvWNBD3MRtijNyWhRV2JLQ/zh-cn_image_0000002821743673.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E61FDAADB946D3BC4AC78CECB534E6309AA772477765024ECD7D892B9F79AA9)

202169对象对应的是People，其主要声明了对象的属性和方法。

实例化对象的\_\_proto\_\_属性指向声明时的对象，声明对象里则会有constructor构造函数。当实例化多个对象时，实例化对象会有多个，但是声明对象和构造函数只有一个。

**JSFunction**

目前所有JSFunction都在（closure）标签中，展开即可看到所有JSFunction：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/m_HEMJR3ThyQVGKzN7Dhiw/zh-cn_image_0000002821743675.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=D56E11531E181AAA4C04EC685B317FCE8FDD44064F899223DFFD82DB12A973E2 "点击放大")

每个函数展开后为函数内的各个属性：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/WbGjVvE7TZCUBjOBG28HDw/zh-cn_image_0000002793023740.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=7A6EE11A8FE55E8A2CE85A6CC3082EB93A8740D0EE6316972AAE23721F98E8DE)

其中HomeObject表示父类对象，即该方法属于哪个对象；\_proto\_表示原型对象；LexicalEnv表示该函数的闭包上下文；name是内置属性访问器，可获取函数名；FunctionExtraInfo表示额外信息，比如一些napi接口会在这里记录函数地址；ProtoOrHClass表示原型或者隐藏类。

如果函数显示为anonymous()，则表示为匿名函数；如果函数显示为JSFunction()，则表示该函数可能为框架层函数，创建函数的时候未设置函数名。对于这两种函数名不可见的情况，可以通过查看其引用来间接确认其名称：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d0/v3/GtvFCFKhTKigIvc1b0PU1A/zh-cn_image_0000002792863768.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6C3D0695402953E7181120B0947AE12459ACBC5CCFBB1F00085C22667EE1475)

**ArkInternalConstantPool**

虚拟机创建的常量池，ArkTS代码层面不可见，涉及到的字符串常量会在（array）标签中展示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1c/v3/mTFU7dbhRkeZ9pShY6CWYA/zh-cn_image_0000002792863770.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=3419EAF672E5658F4B414C0B87F6F05967DADED943E0F9E0961859A0D35FCD2C "点击放大")

**LexicalEnv**

闭包变量上下文；闭包是一个链状结构，如下所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/X5lyjv01TjacbSUPYOdgVA/zh-cn_image_0000002793023726.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=600799C99B56BEE3255E4BD5FD99FA3D29C0871ABE7BE9EA03C47B51B90E4038)

733这个节点本身是一个闭包数组，其中0号元素是调用者（或者再往上的调用者，以此类推）的闭包；1号元素存储的是调试信息；2号及以后的元素存储的就是闭包传递的变量，上例传递了一个变量。

**InternalAccessor**

内置属性访问器，会有getter和setter方法，通过getter、setter可以获取、设置该属性。

**LocalHandleRoot**

DevEco Studio 6.1.0 Release版本新增，位于（handle）标签中，用于管理JS对象生命周期的引用句柄（napi\_value）。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/UiOXZ2QEQoqa9JLBsnfHwg/zh-cn_image_0000002821743679.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=47CFD8A32E9C2616C8B633195E9082E3D0D0FC0FB7DAA3A295153D6826613983)

**GlobalHandleRoot**

DevEco Studio 6.1.0 Release版本新增，位于（handle）标签中，允许用户管理ArkTS/JS值的生命周期的引用句柄（napi\_ref），默认情况下不记录napi\_ref地址。

**GlobalHandleObject**

26.0.0版本新增，位于（handle）标签中，用于记录napi\_ref地址，并建立napi\_ref和ArkTS对象的引用关系。该功能需要先调用[@util.ArkTSVM.setTrackGlobalRef](../harmonyos-references/js-apis-util.md#settrackglobalref)接口使能 ，使能后会在快照导出过程中记录napi\_ref地址和引用关系。开发者可根据快照中napi\_ref相关信息，分析跨语言导致的内存泄漏。

如下图，ReferenceAddress:0x5b0b560160是napi\_ref地址，子节点是napi\_ref关联的ArkTS对象。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/e7TcDxKLTnu5fAVHHvN03Q/zh-cn_image_0000002821743671.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F2253C06D35F2EBBFCB71EFCAFC2BEEDE7C705F88D7F08649B0C754FE227608)

**说明** 

GlobalHandleObject中记录了存在napi\_ref的ArkTS对象，对象是GlobalHandleRoot对象子集。

**VMRoot**

26.0.0版本新增，位于（handle）标签中，表示虚拟机层面的根节点。

**FrameRoot**

26.0.0版本新增，位于（handle）标签中，表示函数调用栈帧在GC遍历过程中的根节点。

**SourceTextModule**

SourceTextModule为虚拟机创建的对象，当应用使用export暴露对象后会被SourceTextModule对象持有。

属性EcmaModuleRecordName表示export对象所在的文件名，属性EcmaModuleFileName表示export对象文件所在的abc文件名，这两个属性名在26.0.0版本新增。如果快照用TRIM\_LEVEL\_2级别裁剪生成的.rawheap文件转换成的.heapsnapshot文件则不显示这两个属性名。

**Proxy-<对象实例名称>**

26.0.0版本新增，被@Observed装饰的class实例，或被状态管理V1装饰器（如@State）装饰的对象实例，系统会自动在Proxy后带上对象实例名称。

**说明** 

若开启进程级堆快照转储以后，是由子线程触发的进程级堆快照转储将不会展示对象实例名称。

**HeapMetadata**

26.0.0版本新增，HeapMetadata用于记录触发OOM（Out of Memory，内存溢出）的ArkTS堆内存（Heap）信息，包括heapType（堆类型）、spaceType（堆空间类型）、vmType（虚拟机类型）。

其中heapType记录触发OOM的heap，包含Local Heap、Shared Heap、Process Heap；spaceType记录触发OOM具体的堆空间类型；vmType记录当前虚拟机的类型，dynamic表示动态虚拟机类型，static表示静态虚拟机类型。

### 常见属性介绍

| 属性 | 含义 |
| --- | --- |
| \_\_proto\_\_ | 原型对象 |
| (object elements) | 对象元素 |
| (object properties) | 对象属性 |
| hclass | 隐藏类 |
| ArkInternalHash | ArkTS运行时内部的哈希值 |
| ProtoOrHClass | 原型或隐藏类指针 |
| RawProfileTypeInfo | 运行时类型剖析信息 |
| HomeObject | 父类对象 |
| FunctionKind | 函数类型标识 |
| FunctionExtraInfo | 函数附加信息 |
| prototype | 构造函数或类对象关联的原型对象 |
| Inlineproperty | 内联属性 |

### 分析方法

**查看对象名称**

对于声明对象，可以通过constructor属性来确定对象名称。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/60/v3/YeN8dk96TheSl2euc4qLuw/zh-cn_image_0000002792863780.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=B0F55DAF3BDFF8C45CC3B2F65698789F3E7D9C34F341C56342813CBE82C4CFF1)

对于实例化对象，一般没有constructor，则需要展开\_\_proto\_\_属性后查找constructor；

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b7/v3/uYVIggRdTGKlQOsdN63Klw/zh-cn_image_0000002792863784.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=2A8051D0F2717C109A6701B3D6EC027B5E31061E1D48850B82F344A72A429031)

若对象里有一些标志性属性，可以通过在代码里搜索属性名称来找到具体是哪个对象。

如果对象间有继承关系，则可以继续展开\_\_proto\_\_：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/f6WyUX2LSo-yEqOXY1CG8w/zh-cn_image_0000002821743685.png?HW-CC-KV=V1&HW-CC-Date=20261201T092124Z&HW-CC-Expire=31536000000&HW-CC-Sign=51B6257992B8A8C5DB8048A9FCBBE33795625FF3296B5C9D59E04177B354A5E4)

如上图则表明Man对象继承自People对象。

更多高频泄漏场景和ArkTS内存泄漏分析案例请参考[开发态快速定位ArkTS泄漏](../doccenter-app-quality/bpta-arkts-leak-in-develop.md)。
