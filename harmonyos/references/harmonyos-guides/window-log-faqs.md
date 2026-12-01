---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/window-log-faqs
title: 窗口开发常见日志问题与定位
breadcrumb: 指南 > 应用框架 > ArkUI（方舟UI框架） > 窗口管理 > 窗口开发常见日志问题与定位
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:27+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:e64af0e2ee2774cccaabf950e5c2e95b31d704ac2ec766c288c52195d6584b9b
---

## 使用窗口hidumper命令查看窗口信息定位问题

**hidumper**是HarmonyOS系统提供的诊断工具，可以实时查看系统中所有窗口的详细信息，帮助开发者快速定位窗口的相关问题。

### hidumper参数说明

基本命令格式：

```bash
hdc shell hidumper -s WindowManagerService -a '<参数>'
```

参数列表：

| 参数 | 含义 | 命令示例 | 使用场景 |
| --- | --- | --- | --- |
| -h | 查看帮助信息 | hidumper -s WindowManagerService -a '-h' | 首次使用时查看完整参数说明。 |
| -a | 查看所有窗口信息 | hidumper -s WindowManagerService -a '-a' | 需要查看所有窗口时使用（最常用）。 |
| -w {WinId} | 查看指定窗口详细信息 | hidumper -s WindowManagerService -a '-w 13' | 已知窗口ID，需要查看特定窗口详细信息。 |
| -w {WinId} {ArkUI option} | 查看指定窗口的ArkUI渲染信息 | hidumper -s WindowManagerService -a '-w 13 -arkui' | 需要查看窗口UI节点数量、渲染状态等信息。 |
| -p | 查看窗口父子树结构 | hidumper -s WindowManagerService -a '-p' | 排查窗口父子关系、层级树结构等问题。 |
| -c | 查看窗口截图信息 | hidumper -s WindowManagerService -a '-c' | 高级调试场景（截图相关信息）。 |

### 查看所有窗口列表

```bash
hdc shell hidumper -s WindowManagerService -a '-a'
```

该命令输出窗口管理服务的完整状态信息，包括所有窗口的详细信息、焦点状态、层级关系等。

输出示例：

```bash
----------------------------------WindowManagerService----------------------------------
-------------------------------------ScreenGroup 1-------------------------------------
WindowName           DisplayId Pid     WinId Type Mode Flag ZOrd Orientation [ x    y    w    h    ]
SystemUi_NavigationB 0         1572    2     2112 102  0    4    0           [ 0    1208 720  72   ]
SystemUi_PrivacyIndi 0         1572    3     2111 102  0    3    0           [ 0    0    720  32   ]
SystemUi_StatusBar   0         1572    9     2108 102  0    2    0           [ 0    0    720  72   ]
note0                0         18299   13    1    1    0    1    0           [ 0    0    720  1280 ]
EntryView            0         1584    5     2001 1    0    0    8           [ 0    0    720  1280 ]
---------------------------------------------------------------------------------------  (前台窗口与后台窗口分隔线)
SystemUi_VolumePanel 0         1572    1     2111 1    0    -1   0           [ 0    0    0    0    ]
ScreenLockWindow     0         1572    4     2110 1    0    -1   0           [ 0    0    720  1280 ]
RecentView           0         1584    6     2115 1    0    -1   8           [ 0    0    720  1280 ]
SystemUi_DropdownPan 0         1572    7     2109 1    0    -1   0           [ 0    0    0    0    ]
SystemUi_BannerNotic 0         1572    8     2111 1    0    -1   0           [ 0    0    0    0    ]
mms0                 0         18119   11    1    1    1    -1   0           [ 0    0    720  1208 ]
camera0              0         18234   12    1    1    0    -1   0           [ 0    0    720  1280 ]
Focus window: 13
total window num: 12
```

前台窗口与后台窗口说明：

输出中通过分隔线区分前台窗口和后台窗口：分隔线以上为前台窗口（正在显示或可交互），分隔线以下为后台窗口（隐藏或不在前台显示）。

字段含义详细说明：

| 字段 | 含义 | 说明 |
| --- | --- | --- |
| WindowName | 窗口名称 | 应用窗口名称（如note0表示备忘录应用），系统窗口名称（如SystemUi\_StatusBar表示系统状态栏）。 |
| DisplayId | 显示设备ID | 屏幕设备的唯一标识，0表示主屏幕，多屏场景下可通过[getAllDisplays()](../harmonyos-references/js-apis-display.md#displaygetalldisplays9)查询所有屏幕的DisplayId。 |
| Pid | 进程ID | 创建该窗口的应用进程ID，如18299。 |
| WinId | 窗口唯一标识符 | 窗口ID，用于唯一标识一个窗口实例，如13。 |
| Type | 窗口类型 | 应用主窗口为1；应用子窗口为1000+（1001表示普通应用子窗口）；系统窗口为2000+。该值是系统内部窗口类型标识，与[WindowType](../harmonyos-references/arkts-apis-window-e.md#windowtype7)枚举取值不同。 |
| Mode | 窗口模式 | 1表示全屏模式。该值是系统内部标识，不完全对应[WindowMode](../harmonyos-references/js-apis-app-ability-abilityconstant.md#windowmode12)枚举值。 |
| Flag | 状态标志位 | 状态标识值。当前该字段为预留字段，无实际意义。 |
| ZOrd | 窗口层级（Z序） | 数值越大层级越高，如4比2层级高，-1表示隐藏层级。 |
| Orientation | 窗口方向 | 窗口方向标识值。当前该字段为预留字段，无实际意义。 |
| [ x y w h ] | 窗口矩形区域 | 窗口位置和大小，坐标以屏幕左顶点为原点。如[0 0 720 1280]表示位置(0,0)，大小720x1280。 |

Type字段取值与窗口类型的对应关系如下表所示：

| Type取值 | 窗口类型 | 说明 |
| --- | --- | --- |
| 1 | 应用主窗口 | 应用默认创建的主窗口，如示例中的note0（备忘录）、camera0（相机）。 |
| 1001 | 普通应用子窗口 | 通过createSubWindow()等接口创建的子窗口，如确认弹窗、菜单等。 |
| 2000+ | 系统窗口 | 主要为系统应用创建并使用的窗口（如状态栏、导航栏、桌面等），开发者通常不可创建；例外是全局悬浮窗，应用申请[ohos.permission.SYSTEM\_FLOAT\_WINDOW](restricted-permissions.md#ohospermissionsystem_float_window)权限后可通过[createWindow()](../harmonyos-references/arkts-apis-window-f.md#windowcreatewindow9-1)创建。该取值仅用于调试时识别窗口归属。 |

**说明** 

* 上表仅列出调试中开发者可感知的常见取值，系统内部还存在其他窗口类型，此处不一一列举。
* 该取值为系统内部窗口类型标识，与[WindowType](../harmonyos-references/arkts-apis-window-e.md#windowtype7)枚举取值不同，开发时请勿在应用代码中使用该数值。

### 查看获焦窗口

使用-a参数查看所有窗口信息时，输出中会显示获取焦点的窗口：

```bash
hdc shell hidumper -s WindowManagerService -a '-a' | grep "Focus window"
```

输出示例：

```text
Focus window: 13
```

根据WinId在窗口列表中找到对应窗口：note0（备忘录应用主窗口）。

前台窗口和后台窗口的焦点说明：

* 前台窗口才有机会获焦，后台窗口不会获焦。
* 后台窗口通常ZOrd为-1，不参与焦点竞争。
* 窗口从前台切换到后台时，会自动失焦。
* 开发者可以通过分隔线快速判断：焦点窗口必然在前台窗口区域，后台窗口区域不会有焦点窗口。

### 查看指定窗口详细信息

基本命令格式：

使用 -w WinId 参数查看特定窗口的详细信息：

```bash
hdc shell hidumper -s WindowManagerService -a '-w 13'
```

输出示例：

```bash
----------------------------------WindowManagerService----------------------------------
WindowName: note0
DisplayId: 0
WinId: 13
Pid: 18299
Type: 1
Mode: 1
Flag: 0
Orientation: 0
FirstFrameCallbackCalled: 1
IsVisible: false
isRSVisible: false
Focusable: true
DecoStatus: true
IsPrivacyMode: false
WindowRect: [ 0, 0, 720, 1280 ]
scaleX: 1
scaleY: 1
Offset: [ 0, 0 ]
Scale: [ 1, 1, 0.5, 0.5 ]
ParentWindowId: 0
```

字段含义详细说明：

| 字段 | 含义 | 取值说明 |
| --- | --- | --- |
| WindowName | 窗口名称 | 应用自定义的窗口名称。如note0：表示为备忘录应用窗口；SystemUi\_StatusBar：表示为系统状态栏窗口。 |
| DisplayId | 显示设备ID | 显示设备标识。0：表示为主屏幕；其他值：表示为其他屏幕。多屏场景可通过[getAllDisplays()](../harmonyos-references/js-apis-display.md#displaygetalldisplays9)查询所有屏幕信息。 |
| WinId | 窗口唯一标识符 | 窗口ID，用于唯一标识该窗口实例，如13：表示为窗口ID。 |
| Pid | 进程ID | 创建该窗口的应用进程ID，如18299：表示为应用进程ID。 |
| Type | 窗口类型 | 窗口类型标识。1：表示为应用主窗口；2：表示为应用子窗口；2000+：表示为系统窗口。 |
| Mode | 窗口模式 | 窗口模式标识。1：表示为全屏模式。该值是系统内部标识，不完全对应[WindowMode](../harmonyos-references/js-apis-app-ability-abilityconstant.md#windowmode12)枚举值。 |
| Flag | 状态标志位 | 状态标识值。当前该字段为预留字段，无实际意义。 |
| Orientation | 窗口方向 | 窗口方向标识值。当前该字段为预留字段，无实际意义。 |
| FirstFrameCallbackCalled | 首帧回调状态 | 0：表示首帧回调未返回；1：表示首帧回调已返回。 |
| IsVisible | 是否可见（肉眼感知到的可见性） | true：表示窗口可见；false：表示窗口不可见 |
| isRSVisible | 是否可见（与肉眼感知到的可见性不同，具体可见性概念参考[on('windowVisibilityChange')](../harmonyos-references/arkts-apis-window-window.md#onwindowvisibilitychange11)） | true：表示窗口可见；false：表示窗口不可见。 |
| Focusable | 是否可获焦 | true：表示窗口可以获焦；false：表示窗口不可获焦。 |
| DecoStatus | 装饰状态 | true：表示窗口装饰已启用（有标题栏等）；false：表示窗口无装饰。 |
| IsPrivacyMode | 是否隐私模式 | 窗口隐私模式。true：表示为隐私窗口；false：表示为正常窗口。 |
| WindowRect | 窗口矩形区域 | 窗口位置和尺寸，格式为[x, y, width, height]，坐标以屏幕左顶点为原点。如[0, 0, 720, 1280]：表示为位置(0,0)，尺寸720x1280。 |
| scaleX | X轴缩放比例 | 窗口在X轴的缩放比例，如1：表示无缩放。 |
| scaleY | Y轴缩放比例 | 窗口在Y轴的缩放比例，如1：表示无缩放。 |
| Offset | 偏移量 | 窗口的偏移量，格式为[x, y]，如[0, 0]：表示为无缩放。 |
| Scale | 缩放参数 | 窗口的缩放参数，格式为[ScaleX, ScaleY, pivotX, pivotY]，pivotX 和 pivotY 并非绝对坐标，而是相对于窗口自身左上角在X轴和Y轴上的比例值，例如：[1, 1, 0.5, 0.5] 表示以窗口中心点不进行缩放。 |
| ParentWindowId | 父窗口ID | 父窗口的唯一标识符。0：表示为无父窗口；其他值：表示为父窗口的WinId。 |

常见问题定位：

窗口无法接收键盘输入

* 确认窗口的Focusable是否为false，若为false，调用[setWindowFocusable()](../harmonyos-references/arkts-apis-window-window.md#setwindowfocusable9)传入true设置可获焦。
* 确认窗口是否在前台区域（分隔线以上）。

窗口启动性能慢

* 确认窗口是否首帧未显示完成，若FirstFrameCallbackCalled为0：首帧未完成，可能页面加载慢。需要结合日志分析启动耗时原因。

### 定位思路

1. 问题定位流程：

   1. 发现问题
   2. 使用hidumper查看窗口状态
   3. 分析异常属性
   4. 定位代码位置
   5. 修复验证
2. 结合日志使用：

   * hidumper提供实时窗口状态
   * 系统日志（WINDOW\_FROZEN\_DETECTION）提供异常警告
   * 两者结合可以更快速定位问题
3. 对比验证：

   * 执行操作前后对比窗口状态
   * 确认操作是否生效
4. 关注关键属性：

   * ZOrder：确认层级关系
   * WindowRect：确认窗口大小和位置

**说明** 

hidumper命令需要在设备或模拟器上执行，开发者可以通过hdc shell连接设备后执行。hidumper输出的是实时窗口状态，可能随窗口操作而变化，建议在问题发生时立即执行查询以获取准确信息。

## WINDOW\_FROZEN\_DETECTION异常检测

**可能原因**

WINDOW\_FROZEN\_DETECTION是一个窗口伪冻屏检测事件。搭载HarmonyOS 7.0.0及以上版本的设备支持此检测事件。

当未成功设置UIContent、布局异常等情形时会触发此事件，可为排查伪冻屏问题提供线索，但事件触发并不等同于伪冻屏已实际发生。常见的异常类型包括：SetUIContent timeout（窗口内容加载超时）、RectCheck err（窗口尺寸异常）等。

### 定位窗口内容加载超时问题

窗口创建后未在规定时间内（5秒）加载页面内容，导致窗口显示为透明或冻结状态。

**典型日志信息**

故障日志格式：

```text
MSG = SetUIContent timeout uid: [uid], windowName: [windowName], bundleName: [bundleName], abilityName: [abilityName]
```

关键信息：

* uid：用户ID
* windowName：窗口名
* bundleName：包名
* abilityName：实例名

**检测逻辑**

系统在窗口创建时启动定时器监控页面加载过程。如果窗口创建后5秒内未调用[loadContent()](../harmonyos-references/arkts-apis-window-windowstage.md#loadcontent9)或[setUIContent()](../harmonyos-references/arkts-apis-window-window.md#setuicontent9)加载页面内容，系统判定为异常并生成故障日志。

**说明** 

系统的超时检测机制是为了保障用户体验，避免用户长时间看到空白窗口。开发者应重视此警告并及时修复。

**分析定位及解决**

排查步骤：

1. 是否在窗口创建后立即调用了[loadContent()](../harmonyos-references/arkts-apis-window-windowstage.md#loadcontent9)或[setUIContent()](../harmonyos-references/arkts-apis-window-window.md#setuicontent9)。
2. 是否在页面加载和窗口显示之间有耗时操作。
3. 是否先调用[showWindow()](../harmonyos-references/arkts-apis-window-window.md#showwindow9)再调用[loadContent()](../harmonyos-references/arkts-apis-window-windowstage.md#loadcontent9)。
4. 页面路径是否正确。

**正反案例**

错误示例

```ts
// 错误：创建窗口后未加载内容
windowStage.createSubWindow('subWindow', (err, windowClass) => {
    if (err.code) {
        console.error('Failed to create sub window.');
        return;
    }
    // 未调用loadContent加载页面
    windowClass.showWindow(); // 直接显示窗口，导致透明窗
});
```

正确示例

```ts
// 正确：创建窗口后立即加载内容
windowStage.createSubWindow('subWindow', (err, windowClass) => {
    if (err.code) {
        console.error('Failed to create sub window.');
        return;
    }
    // 立即加载页面内容
    windowClass.setUIContent('pages/SubWindowPage', (err) => {
        if (err.code) {
            console.error('Failed to load content.');
            return;
        }
        // 内容加载成功后再显示窗口
        windowClass.showWindow();
    });
});
```

### 定位窗口尺寸异常问题

窗口尺寸异常检测用于发现窗口尺寸超出合理范围的问题。当窗口设置的尺寸超过最大尺寸限制，或小于最小尺寸限制且小于屏幕尺寸时，系统会生成故障日志。

**典型日志信息**

故障日志格式：

```text
RectCheck err size cur persistentId: [persistentId], windowType: [windowType], windowName: [windowName], windowState: [windowState], curWidth: [curWidth], curHeight: [curHeight], minWidth: [minWidth], minHeight: [minHeight], screenWidth: [screenWidth], screenHeight: [screenHeight], maxFloatingWindowSize: [maxFloatingWindowSize], sessionRect: [sessionRect];
```

字段含义：

| 字段 | 含义 | 说明 |
| --- | --- | --- |
| persistentId | 窗口持久化ID | 窗口的唯一标识，用于定位具体窗口 |
| windowName | 窗口名称 | 应用设置的窗口名称 |
| windowType | 窗口类型 | 窗口类型值（如应用主窗口、子窗口等） |
| windowState | 窗口状态 | 窗口当前状态（显示、隐藏等） |
| curWidth | 当前宽度（vp） | 窗口当前实际宽度，单位为vp |
| curHeight | 当前高度（vp） | 窗口当前实际高度，单位为vp |
| minWidth | 最小宽度限制（vp） | 系统规定的最小宽度。该值等于未调用[setWindowLimits()](../harmonyos-references/arkts-apis-window-window.md#setwindowlimits11)配置过WindowLimits时，[getWindowLimitsVP()](../harmonyos-references/arkts-apis-window-window.md#getwindowlimitsvp22)返回的最小宽度。 |
| minHeight | 最小高度限制（vp） | 系统规定的最小高度。该值等于未调用[setWindowLimits()](../harmonyos-references/arkts-apis-window-window.md#setwindowlimits11)配置过WindowLimits时，[getWindowLimitsVP()](../harmonyos-references/arkts-apis-window-window.md#getwindowlimitsvp22)返回的最小高度。 |
| maxFloatingWindowSize | 最大尺寸限制（vp） | 系统规定的最大尺寸阈值。该值等于未调用[setWindowLimits()](../harmonyos-references/arkts-apis-window-window.md#setwindowlimits11)配置过WindowLimits时，[getWindowLimitsVP()](../harmonyos-references/arkts-apis-window-window.md#getwindowlimitsvp22)返回的最大尺寸阈值。 |
| sessionRect | 窗口矩形区域（px） | 窗口的位置和尺寸，单位为px，坐标以屏幕左顶点为原点 |

**检测逻辑**

当窗口尺寸满足以下任一条件时触发异常：

1. 尺寸超过最大限制：curWidth > maxFloatingWindowSize 或 curHeight > maxFloatingWindowSize。
2. 尺寸小于最小限制且小于屏幕尺寸（非系统窗口类型）：curWidth < minWidth 且 curWidth < screenWidthVp，或 curHeight < minHeight 且 curHeight < screenHeightVp。

**说明** 

screenWidthVp、screenHeightVp为屏幕尺寸的vp值，由系统内部根据故障日志中的screenWidth、screenHeight（px值）除以屏幕密度计算得到。故障日志中不直接输出这两个值，开发者可通过screenWidthVp = screenWidth / density自行计算。

WINDOW\_RECT\_CHECK异常表示窗口尺寸不在系统规定的范围内。开发者应根据故障日志中的curWidth、curHeight值与系统限制对比，调整[resize()](../harmonyos-references/arkts-apis-window-window.md#resize9)调用时的尺寸参数。maxFloatingWindowSize为系统规定的最大尺寸阈值，窗口宽度和高度的最大限制均为此值，即窗口宽度应在[minWidth, maxFloatingWindowSize]范围内，窗口高度应在[minHeight, maxFloatingWindowSize]范围内。

条件2需要同时满足"小于最小限制"和"小于屏幕尺寸"两个条件，原因如下：当窗口尺寸小于最小限制但已达到屏幕尺寸时（如curWidth < minWidth但curWidth >= screenWidthVp），说明屏幕尺寸本身较小，窗口已占满屏幕无法再增大，属于设备限制而非开发者设置问题，系统不会上报RectCheck err；只有当窗口尺寸同时小于最小限制和屏幕尺寸时，才说明开发者设置的窗口尺寸过小，可以设置更大的窗口，需要调整。

**分析定位及解决**

1. 获取故障日志。通过DevEco Studio的FaultLog或hdc查看故障日志：

   ```bash
   hdc shell hilog | grep "RectCheck err"
   ```
2. 解析故障日志字段。从故障日志中提取关键信息：

   * windowName：确认异常窗口名称
   * curWidth、curHeight：查看当前异常尺寸值（vp）
   * minWidth、minHeight、maxFloatingWindowSize：对比限制阈值（vp）
   * screenWidth、screenHeight：对比屏幕尺寸（px，需转换为vp）
3. 判断异常类型。根据curWidth、curHeight与限制值、屏幕尺寸的对比：

   * 如果 curWidth > maxFloatingWindowSize 或 curHeight > maxFloatingWindowSize：窗口尺寸超过最大限制
   * 如果 curWidth < minWidth 且 curWidth < screenWidthVp：窗口宽度过小且小于屏幕宽度
   * 如果 curHeight < minHeight 且 curHeight < screenHeightVp：窗口高度过小且小于屏幕高度
4. 检查代码中[resize()](../harmonyos-references/arkts-apis-window-window.md#resize9)调用位置的尺寸参数。
5. 确认窗口模式切换时的尺寸计算逻辑。
6. 使用hidumper验证修复后的窗口状态。

**正反案例**

错误示例

```ts
// 错误：窗口尺寸过小
let windowClass = await windowStage.createSubWindow('subWindow');
windowClass.resize(50, 50); // 尺寸小于最小限制，触发WINDOW_RECT_CHECK异常
windowClass.showWindow();
```

正确示例

```ts
// 正确：先查询系统限制，再设置在规定范围内的尺寸
let windowClass = await windowStage.createSubWindow('subWindow');
// 通过getWindowLimits查询窗口尺寸限制范围
let windowLimits = windowClass.getWindowLimits();
// 确保设置的尺寸在[windowLimits.minWidth, windowLimits.maxWidth]和[windowLimits.minHeight, windowLimits.maxHeight]范围内
windowClass.resize(720, 640);
windowClass.showWindow();
```
