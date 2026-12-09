---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/hiprofiler
title: hiprofiler
breadcrumb: 指南 > 系统 > 调测调优 > 调试命令 > hiprofiler
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:16+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:4b45e61a3878928a8a03320c4ec34c591e55c1081cb87b04949913625b1aa585
---

## Hiprofiler简介

HiProfiler调优组件旨在为开发者提供一系列调优能力，可以用来帮助分析内存、性能等问题。

整体架构包括PC端和设备端。主体部分是PC端的数据展示页面和设备端的性能调优服务。PC端和设备端服务采用C/S模型，PC端的调优数据在[DevEco Studio](ide-software-install.md)和[Smartperf](https://gitcode.com/openharmony/developtools_smartperf_host/releases)网页中展示。设备端程序运行在系统环境中，包含多个部分，其中hiprofilerd进程负责与DevEco通信，作为调优服务。设备端还包括命令行工具hiprofiler\_cmd和数据采集进程hiprofiler\_plugins。调优服务控制数据采集进程获取调优数据，数据最终流向DevEco Studio，整个过程可抽象为生产者-消费者模型。目前已完成多个插件，包括nativehook、CPU、ftrace、GPU、hiperf、xpower和memory数据采集，实现了CPU、GPU、内存和能耗等多维度调优。

Hiprofiler工具对标业界调优工具，并提供更多能力，比如[跨语言回栈、能耗数据获取、长时间堆内存抓栈功能](hiprofiler.md#插件参数说明)等。

## 环境要求

* 根据hdc命令行工具指导，完成[环境准备](hdc.md#环境准备)。
* 确保设备已正常连接，并执行hdc shell。

## 架构简介

1. PC端通过DevEco或Smartperf调用hiprofiler\_cmd命令行工具；
2. hiprofiler\_cmd进程启动hiprofilerd调优服务和hiprofiler\_plugins插件进程；
3. hiprofiler\_plugins开启对应插件，将获取到的调优数据汇总至hiprofilerd进程；
4. hiprofilerd进程将调优数据以proto格式存储到文件，或者实时返回给PC端；
5. PC端解析数据，生成泳道，展示获取到的调优数据。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7f/v3/ptkU5_vdR6GZ67MaYLC9mQ/zh-cn_image_0000002829707519.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=A31DF7D9B731B2F3F3F3E45108869F4AD9B7ACB4B7310953A0103F46FAFCB151)

## 命令行说明

使用hiprofiler\_cmd命令行工具可以调用不同插件并输入不同参数，以满足不同的调优需求。示范命令如下：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
  --nonblock \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "ftrace-plugin"
  sample_interval: 1000
  config_data {
   hitrace_categories: "binder"
   buffer_size_kb: 204800
   flush_interval_ms: 1000
   flush_threshold_kb: 4096
   trace_period_ms: 200
  }
 }
CONFIG
```

| 命令 | 命令说明 |
| --- | --- |
| -c | 设置该选项后，需要将配置文件放入/data/local/tmp目录下，将路径作为参数输入。 |
| -o | 自定义文件保存路径（需要以/data/local/tmp开头）。若不设置路径，则调优数据自动保存至/data/local/tmp/hiprofiler\_data.htrace。重复调优会覆盖原来路径的文件。  抓取[三合一维测日志](hiprofiler.md#抓取指定进程三合一维测日志)时，自定义保存路径必须是以.zip为后缀的文件。若不设置路径，则三合一维测日志自动保存至/data/local/tmp/hiprofiler\_data\_{timestamp}.zip |
| -k | 杀掉已存在的调优服务进程。 |
| -s | 拉起调优服务进程。 |
| -t | 设置调优持续时间，单位：s。若需手动控制采集时长，请使用start/stop参数组合。 |
| --nonblock | 设置hiprofiler\_cmd通过非阻塞的方式运行。  执行命令后，hiprofiler\_cmd转入后台运行，继续执行其他命令。  如果不设置该参数，hiprofiler\_cmd会阻塞执行，直到该命令结束。  **说明**：从API version 23开始支持该参数。 |
| start | 设置该选项后，直至输入hiprofiler\_cmd stop命令才会停止调优。通过hiprofiler\_cmd start params执行， 其中params为hiprofiler\_cmd输入的其它参数。不支持同时设置-t参数设置调优时间。具体使用方法参考[常用命令](hiprofiler.md#常用命令)。  **说明**：从API version 24开始支持该参数。若开启调优后未执行hiprofiler\_cmd stop命令，则调优默认3600秒后结束。 |
| stop | 设置该选项后停止通过start命令开启的调优。  **说明**：从API version 24开始支持该参数。start命令与stop命令必须成对调用， 避免重复开启或者重复关闭调优。 |

输入完hiprofiler\_cmd参数后，需要输入插件配置信息，以<<CONFIG开头，CONFIG结尾。每个插件需要的配置不同，参考[插件参数说明](hiprofiler.md#插件参数说明)。

以下是session config字段介绍：

| 字段 | 字段说明 |
| --- | --- |
| buffers | 共享内存页的数量。 |
| split\_file | 是否拆分文件。true代表拆分文件；false代表不拆分文件。 |
| split\_file\_max\_size\_mb | 设置split\_file为true的情况下，定义每个拆分文件的最大大小。 |

plugin\_configs字段介绍：

| 字段 | 字段说明 |
| --- | --- |
| plugin\_name | 开启插件的名字。 |
| sample\_interval | 插件获取调优数据的间隔，单位：ms。 |
| config\_data | 插件具体参数。每个插件需要的参数不同，参考各插件proto定义。  （代码路径：developtools/profiler/protos）。 |

生成的trace文件通过hdc file recv命令导到本地，然后上传到smartperf网站或者DevEco Studio进行解析。

## 支持插件列表

| 插件名字 | 简介 | 规格说明 |
| --- | --- | --- |
| [native hook](hiprofiler.md#native-hook插件) | 获取堆内存分配的调用栈信息。 | 采集的进程仅支持[使用调试证书签名的应用](hiprofiler.md#使用调试证书签名的应用)。 |
| [ftrace plugin](hiprofiler.md#ftrace-plugin插件) | 获取内核打点的trace事件，以及hitrace打点的数据。 | - |
| [cpu plugin](hiprofiler.md#cpu-plugin插件) | 获取进程CPU使用率信息，包括进程级和线程级的使用率。 | - |
| [gpu plugin](hiprofiler.md#gpu-plugin插件) | 获取进程GPU使用率信息。 | - |
| [xpower plugin](hiprofiler.md#xpower-plugin插件) | 获取进程能耗使用情况的数据。 | - |
| [memory plugin](hiprofiler.md#memory-plugin插件) | 获取进程内存占用情况，主要是获取进程smaps节点的数据。 | - |
| [diskio plugin](hiprofiler.md#diskio-plugin插件) | 获取进程磁盘空间占用情况。 | - |
| [network profiler](hiprofiler.md#network-profiler插件) | 通过进程内打点，获取进程HTTP/HTTPS请求的详细信息。 | 采集的进程仅支持[使用调试证书签名的应用](hiprofiler.md#使用调试证书签名的应用)。 |
| [network plugin](hiprofiler.md#network-plugin插件) | 获取进程网络流量统计信息。 | - |
| [hisysevent plugin](hiprofiler.md#hisysevent-plugin插件) | 通过hisysevent命令，获取hisysevent的事件记录数据。 | - |
| [hidump plugin](hiprofiler.md#hidump-plugin插件) | 通过SP\_daemon命令获取相关数据。 | - |

## 使用调试证书签名的应用

**注意** 

确认命令指定的应用是否为可调试应用，可执行hdc shell "bm dump -n bundlename | grep appProvisionType"查询，预期返回信息为"appProvisionType": "debug"。

以包名com.example.myapplication为例，可执行如下命令查询：

```shell
hdc shell "bm dump -n com.example.myapplication | grep appProvisionType"
```

如果包名对应的应用是可调试应用，预期返回信息如下：

```shell
"appProvisionType": "debug",
```

构建可调试应用需要使用调试证书进行签名，申请调试证书及签名可参考：[申请调试证书](../app/agc-help-add-debugcert-0000001914263178.md)。

## 插件参数说明

### native hook插件

获取堆内存分配的调用栈信息（通过malloc、mmap、calloc或realloc等基础库函数分配堆内存的调用栈），包括跨语言堆内存分配信息（如在ArkTS语言中调用napi分配native堆内存），还能展示内存泄漏未释放堆内存调用栈信息。

**注意** 

[应用加密](code-protect.md)后只能回native栈，不能回JS栈。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| fp\_unwind | bool | true表示使用fp回栈方式进行回栈；  false表示使用dwarf回栈方式进行回栈。 | FP回栈机制依赖于x29寄存器保存的帧指针（FP），该指针始终指向调用方函数的FP。调优服务正是基于这一特性，通过FP链回溯调用栈，并根据指令指针（IP）计算出相对于程序计数器（PC）的偏移量，随后查找maps文件中的对应内存区间以完成符号化。  随着编译器优化级别的提升，寄存器重用或编译时禁用FP等优化手段，往往导致FP回栈无法准确还原调用栈。此外，在涉及混合栈的场景下，FP机制也无法完整记录多重混合的调用信息。因此，需要引入DWARF回栈方式，以实现更精确的调用栈回溯。  DWARF回栈是根据pc寄存器在map表中查找对应的map信息，由于DWARF是逐级解析调用栈，所以其性能会比FP有劣化。  注意：FP回栈暂不支持调优非aarch64架构的设备。 |
| statistics\_interval | int | 统计间隔，表示将一个统计周期内的栈进行汇总，单位：s。 | 为实现长时间轻量化采集，提供统计模式抓栈。如果更关注调优时的性能，只需要知道每个调用栈出现的次数和总大小，不需要知道每一次具体时间，可以使用统计模式。 |
| process\_name | string | 需要进行内存调优的进程名 | 和/proc/节点下的进程名一致。 |
| startup\_mode | bool | 是否抓取进程启动阶段内存。默认不抓取启动阶段内存。 | 记录进程孵化启动到调优结束这个期间内堆内存分配的信息。 |
| js\_stack\_report | int | 是否开启跨语言回栈。  0：不抓取js栈。  1：开启抓取js栈。 | 为方舟环境提供跨语言回栈功能。 |
| malloc\_free\_matching\_interval | int | 匹配间隔，单位：s，指在相应时间间隔内，将malloc和free进行匹配。匹配到的就不进行落盘。 | 在匹配间隔内，分配并释放了的调用栈不被记录，减少了抓栈服务进程的开销。此参数设置的值大于0时，需同步将statistics\_interval参数设置为0。 |
| offline\_symbolization | bool | 是否开启离线符号化。  true：使用离线符号化。  false：使用在线符号化。 | 使用离线符号化时，根据IP匹配符号的操作在网页端（smartperf）完成，优化了native daemon的性能，减少了调优时的进程卡顿。但离线符号化会将符号表写入trace文件，导致文件大小比在线符号化时更大。 |
| sample\_interval | int | 采样大小。 | 设置此参数时开启采样模式。采样模式下对于malloc size小于采样大小进行概率性统计。调用栈分配内存大小越大，出现次数越高，被统计的几率越大。 |
| restrace\_tag | string | 需要抓取资源的类型 | 参数可多次添加不同类型。当前支持类型见表[restrace\_tag参数介绍](hiprofiler.md#restrace_tag参数介绍)。 |
| use\_file\_cache\_mode | bool | 是否使用文件缓存模式。  true：使用文件缓存模式。  false：不使用文件缓存模式。  默认为false。 | 文件缓存模式通过将缓存数据落盘，提升内存分配信息的采集性能，有效缓解应用进程在内存信息采集过程中可能出现的卡顿问题。  **说明**：从API version 24开始，支持该参数。 |
| async\_stack\_enable | bool | 是否抓取异步栈。  true：表示开启抓取异步栈功能。  false：表示关闭抓取异步栈功能。 | 默认为false。  **说明**：从API version 24开始，支持该参数。 |
| async\_type | AsyncFlagType | 当前系统支持的异步栈类型。 | async\_stack\_enable为true时，该参数才有效。  默认抓取所有的异步栈。当前支持的类型见表[async\_type参数介绍](hiprofiler.md#async_type参数介绍)。  **说明**：从API version 24开始，支持该参数。 |
| discard\_destroyed\_traces | bool | 是否丢弃已释放内存的调用栈数据。  true：尽量丢弃已释放的调用栈数据，保留未释放的调用栈数据；  false：保留全部申请和释放内存调用栈数据。  默认为false。 | 设置为true时，可减少被调优应用的性能影响。  注意：  此功能仅在统计周期或文件缓存周期内生效，本插件会尽量匹配并丢弃已释放内存的调用栈数据；如果数据已持久化，则无法丢弃。  在共享内存模式（use\_file\_cache\_mode为false）与详情模式（statistics\_interval为0）同时开启的场景下，将无法丢弃已释放内存调用栈数据。  **说明**：从API版本26.0.0开始，支持该参数。 |
| native\_orphansnapshots\_enable | bool | 是否开启NativeLeaks（采集不可达内存数据）特性。  true：表示开启NativeLeaks特性。  false：表示关闭NativeLeaks特性。  默认为false。 | [开启NativeLeaks特性](hiprofiler.md#开启nativeleaks特性)后，在调优结束时会将调优期间未释放的堆内存地址信息生成不可达内存快照文件，保存至/data/local/tmp/memleak-native-orphansnapshot-<pid>.txt中，文件名中的pid为目标进程的进程ID，startup\_mode为true时pid为0。  该快照文件为二进制格式，记录了调优期间未释放的堆内存分配地址和大小。可将该快照文件与调优htrace文件配合使用，精确定位可疑泄漏内存的调用栈。  **说明**：  从API版本26.0.0开始，支持该参数。  每次调优开始时会自动清理上一次的不可达内存快照文件。 |

### restrace\_tag参数介绍

| 参数名称 | 资源类型 | 开始支持的版本 |
| --- | --- | --- |
| RES\_GPU\_VK | vulkan类型的GPU内存分配栈。 | 21 |
| RES\_GPU\_GLES\_BUFFER | OpenGLES的buffer类型GPU内存分配栈。 | 21 |
| RES\_GPU\_GLES\_IMAGE | OpenGLES的image类型GPU内存分配栈。 | 21 |
| RES\_GPU\_CL\_BUFFER | OpenCL类型的buffer类型GPU内存分配栈。 | 21 |
| RES\_GPU\_CL\_IMAGE | OpenCL类型的image类型GPU内存分配栈。 | 21 |
| RES\_FD\_OPEN | 调用open时的句柄函数调用栈。 | 23 |
| RES\_FD\_EPOLL | 调用epoll时的句柄函数调用栈。 | 23 |
| RES\_FD\_EVENTFD | 调用eventfd时的句柄函数调用栈。 | 23 |
| RES\_FD\_SOCKET | 调用socket/socketpair时的句柄函数调用栈。 | 23 |
| RES\_FD\_PIPE | 调用pipe时的句柄函数调用栈。 | 23 |
| RES\_FD\_DUP | 调用dup时的句柄函数调用栈。 | 23 |
| RES\_FD\_ALL | 以上所有fd相关函数调用时的句柄函数调用栈。 | 23 |
| RES\_THREAD\_PTHREAD | 线程创建时的调用栈。 | 23 |
| RES\_THREAD\_ALL | 以上线程相关操作时的调用栈。 | 23 |
| RES\_ARKTS\_HEAP\_MASK | arkts内存分配栈。 | 23 |
| RES\_JS\_HEAP\_MASK | 龙雀虚拟机JSVM内存跟踪 | 23 |
| RES\_SO\_MASK | SO内存分配栈。 | 23 |
| RES\_ASHMEM\_MASK | ashmem内存分配栈。 | 23 |
| RES\_DMABUF\_MASK | dmabuf内存分配栈。 | 23 |
| RES\_ARK\_GLOBAL\_HANDLE | ark全局句柄分配栈。 | 23 |
| RES\_VMA\_ARKWEB | ArkWeb PA分配器内存跟踪。 | 23 |
| RES\_ARK\_LOCAL\_HANDLE | ark本地句柄分配栈。 | 23 |
| RES\_COMPOSITE\_HEAP | 三合一维测日志，具体包含调用栈trace、堆快照rawheap、map映射文件。 | 26.0.0 |

### async\_type参数介绍

| 参数名称 | 参数说明 | 开始支持的版本 |
| --- | --- | --- |
| LIBUV\_SEND | 通过三方库libuv接口调用产生的异步栈。 | 24 |
| FFRT\_POOL | 通过FFRT内置线程池产生的异步栈。 | 24 |
| FFRT\_QUEUE | 通过FFRT内置队列产生的异步栈。 | 24 |
| EVENTHANDLER | 通过HarmonyOS Event Handler产生的异步栈。 | 24 |
| PROMISE | JS Promise机制产生的异步栈。 | 24 |
| ARKTS\_WORKER | 通过ArkTS Worker线程产生的异步栈。 | 24 |
| ARKTS\_TASKPOOL | 通过ArkTS线程池产生的异步栈。 | 24 |

**结果分析**

开启fp回栈+跨语言回栈（其中绿色部分为js栈）：

**说明** 

fp\_unwind参数需要设置为true。

js\_stack\_report参数需要设置为1，否则无法回溯出js栈。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 60 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   save_file: false
   smb_pages: 16384
   max_stack_depth: 20
   process_name: "com.example.insight_test_stage"
   string_compressed: true
   fp_unwind: true
   blocked: true
   callframe_compress: true
   record_accurately: true
   offline_symbolization: true
   startup_mode: false
   js_stack_report: 1
   max_js_stack_depth: 20
  }
 }
CONFIG
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/jpVQDs6gTZeUUk5YQvGS-A/zh-cn_image_0000002829747459.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=04A0B3927EAD6739609F278FEBF35CDCFF092EC38F6E52D5FDF582508883CA79)

开启dwarf回栈和跨语言回栈（可以展示出native -> js ->native的栈）：

**说明** 

fp\_unwind参数需要设置为false。

js\_stack\_report参数需要设置为1，否则无法回溯出js栈。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 60 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   save_file: false
   smb_pages: 16384
   max_stack_depth: 20
   process_name: "com.example.insight_test_stage"
   string_compressed: true
   fp_unwind: false
   blocked: true
   callframe_compress: true
   record_accurately: true
   offline_symbolization: true
   startup_mode: false
   js_stack_report: 1
   max_js_stack_depth: 20
  }
 }
CONFIG
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/iKTBEifgR5i3_T7bhFPhBA/zh-cn_image_0000002801307610.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0EE46C6AE1076133813B5027FC0A86D0E4952E3F1F05D7F8ADB1C79577885BE)

开启统计模式，在此模式下，栈数据会周期性展示：

**说明** 

statistics\_interval参数必须设置一个大于0的值，表示每隔多少秒进行一次统计。设置为10，表示每10秒进行一次统计。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 60 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   save_file: false
   smb_pages: 16384
   max_stack_depth: 20
   process_name: "com.example.insight_test_stage"
   string_compressed: true
   fp_unwind: true
   blocked: true
   callframe_compress: true
   record_accurately: true
   offline_symbolization: true
   startup_mode: false
   statistics_interval: 10
   js_stack_report: 1
   max_js_stack_depth: 20
  }
 }
CONFIG
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/LonvQQWyRZ268eWxmAODyg/zh-cn_image_0000002801147662.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A481DD21039CC4EE8BDAFD11B48AA6D2B061A1ABCD8DC4F73EBED13B4C5E1F0)

开启非统计模式，在此模式下，栈数据不会周期性展示：

**说明** 

statistics\_interval必须设置为0或者不设置。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 60 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   save_file: false
   smb_pages: 16384
   max_stack_depth: 20
   process_name: "com.example.insight_test_stage"
   string_compressed: true
   fp_unwind: false
   blocked: true
   callframe_compress: true
   record_accurately: true
   offline_symbolization: true
   startup_mode: false
   statistics_interval: 0
   max_js_stack_depth: 20
  }
 }
CONFIG
```

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/PdoFxDclTtW7s4xAidprZg/zh-cn_image_0000002829707521.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=A349AB0847AB979F1ABE26AE2F004F6B3B659525CCCCF5056F9C3A1AB2D3E870)

### ftrace plugin插件

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| ftrace\_events | string | 抓取的trace event。 | 记录内核打点的trace event。 |
| hitrace\_categories | string | 抓取的hitrace打点信息。 | 调用hitrace能力，获取数据以proto格式写入文件。 |
| hitrace\_apps | string | 抓取的hitrace信息的进程。 | 设置此参数时，只有对应进程的trace信息会被记录。添加此参数时， hitrace\_categories不支持添加binder，否则会导致trace数据解析异常。 |
| buffer\_size\_kb | int | buffer缓存大小，单位：kB。 | hiprofiler\_plugins进程读取内核事件所需要的缓存大小。推荐使用默认数值：204800。 |
| flush\_interval\_ms | int | 采集数据频率，单位：ms。 | 推荐使用默认数值：1000。 |
| flush\_threshold\_kb | int | 刷新数据大小。 | 超过threshold刷新一次数据至文件。用smartperf默认数值即可。 |
| parse\_ksyms | bool | 是否获取内核数据。 | true：获取内核数据；false：不获取内核数据。 |
| trace\_period\_ms | int | 读取内核数据的频率。 | 用smartperf默认数值即可。 |

**结果分析**

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 10 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "ftrace-plugin"
  sample_interval: 1000
  config_data {
  ftrace_events: "binder/binder_transaction"
  ftrace_events: "binder/binder_transaction_received"
  buffer_size_kb: 204800
  flush_interval_ms: 1000
  flush_threshold_kb: 4096
  parse_ksyms: true
  clock: "boot"
  trace_period_ms: 200
  debug_on: false
  }
}
CONFIG
```

此命令读取的内核binder\_transaction和binder\_transaction\_received数据，这两个字段同时使用，才能完整展示binder两端数据。执行命令后，通过hdc file recv /data/local/tmp/hiprofiler\_data.htrace命令将文件导出到当前目录，然后用smartperf将该文件打开并解析。结果示例如下图：

点击binder transaction右边的箭头，可以跳转到binder对端的进程或线程。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4c/v3/K4KA23TeSky9vTZl-SKQZA/zh-cn_image_0000002829747461.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=7E12D7D1642C1D66A1FC301D19544AD078EC4EFA55BCC04DB9B507222169EBED)

### memory plugin插件

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| report\_sysmem\_vmem\_info | bool | 是否读取虚拟内存数据。 | 从/proc/vmstat节点读取内存数据。 |
| report\_process\_mem\_info | bool | 是否获取进程详细内存数据，如rss\_shmem，rss\_file，vm\_swap等。 | 从/proc/${pid}/stat节点读取内存数据。 |
| report\_smaps\_mem\_info | bool | 是否获取进程smaps内存信息。 | 从/proc/${pid}/smaps节点获取进程smaps内存数据。 |
| report\_gpu\_mem\_info | bool | 是否获取进程GPU使用情况。 | 读取/proc/gpu\_memory节点数据。 |
| parse\_smaps\_rollup | bool | 是否从smaps\_rollup节点读取smaps统计数据。 | 读取/proc/{pid}/smaps\_rollup节点的smaps统计数据，相比使用report\_smaps\_mem\_info参数调优服务性能会更好（如CPU，内存使用优化）。 |

内存信息包含如下：

* MemTotal：总内存大小。
* MemFree：空闲内存大小。
* Buffers：文件的缓冲大小。
* Cached：缓存的大小。
* Shmem：已被分配的共享内存大小。
* Slab：内核数据缓存大小。
* SUnreclaim：不可回收的Slab大小。
* SwapTotal：交换空间的总大小。
* SwapFree：未被使用交换空间的大小。
* Mapped：设备和文件等映射的大小。
* VmallocUsed：已被使用的虚拟内存大小。
* PageTables：管理内存分页的索引表大小。
* KernelStack：Kernel消耗的内存。
* Active： 在经常使用中的缓冲或高速缓冲存储器页面文件的大小。
* Inactive：在不经常使用中的缓冲或高速缓冲存储器页面文件的大小。
* Unevictable：不能被释放的内存页。
* VmallocTotal：vmalloc虚拟内存总大小。
* CmaTotal：总的连续可用内存。
* CmaFree：空闲的可用内存。
* Zram：Zram的使用大小。
* ZramTotal：Zram的总大小。

**注意** 

Active和Inactive的区别在于内存空间中是否包含最近被使用过的数据。当物理内存不足，需要释放正在使用的内存空间时，会优先释放Inactive的内存空间。

**结果分析**

通过hiprofiler\_cmd 命令获取memory数据。

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "memory-plugin"
  sample_interval: 5000
  config_data {
  report_process_tree: true
  report_sysmem_mem_info: true
  sys_meminfo_counters: PMEM_MEM_TOTAL
  sys_meminfo_counters: PMEM_MEM_FREE
  sys_meminfo_counters: PMEM_BUFFERS
  sys_meminfo_counters: PMEM_CACHED
  sys_meminfo_counters: PMEM_SHMEM
  sys_meminfo_counters: PMEM_SLAB
  sys_meminfo_counters: PMEM_SWAP_TOTAL
  sys_meminfo_counters: PMEM_SWAP_FREE
  sys_meminfo_counters: PMEM_MAPPED
  sys_meminfo_counters: PMEM_VMALLOC_USED
  sys_meminfo_counters: PMEM_PAGE_TABLES
  sys_meminfo_counters: PMEM_KERNEL_STACK
  sys_meminfo_counters: PMEM_ACTIVE
  sys_meminfo_counters: PMEM_INACTIVE
  sys_meminfo_counters: PMEM_UNEVICTABLE
  sys_meminfo_counters: PMEM_VMALLOC_TOTAL
  sys_meminfo_counters: PMEM_SLAB_UNRECLAIMABLE
  sys_meminfo_counters: PMEM_CMA_TOTAL
  sys_meminfo_counters: PMEM_CMA_FREE
  sys_meminfo_counters: PMEM_KERNEL_RECLAIMABLE
  sys_meminfo_counters: PMEM_ACTIVE_PURG
  sys_meminfo_counters: PMEM_INACTIVE_PURG
  sys_meminfo_counters: PMEM_PINED_PURG
  report_sysmem_vmem_info: true
  report_process_mem_info: true
  report_app_mem_info: false
  report_app_mem_by_memory_service: false
  report_purgeable_ashmem_info: true
  report_dma_mem_info: true
  report_gpu_mem_info: true
  }
}
CONFIG
```

此命令读取系统的内存的基本统计信息。执行命令后，通过hdc file recv /data/local/tmp/hiprofiler\_data.htrace命令将文件导出到当前目录，然后通过smartperf打开并解析。结果示例如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/_ltzWsn3RKCQQvkHReMBTA/zh-cn_image_0000002801307612.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=6856D5043A9E07AC72FE9A0B64FF102CCD525DC89E076240717F254AF87D2387)

通过DevEco Studio 的工具获得内存的数据：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/0UsyxNnYS7OrP7IW3d8HSA/zh-cn_image_0000002801147664.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=480FC935357A017DA2B9001733C865383D9C0059222D7C6EF6350016FAEDFAB1)

通过DevEco->profiler->Allocation工具，选择Memory泳道，可以使用profiler的memory plugin功能。上图展示了框选时间段的进程smaps内存信息。

### xpower plugin插件

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| bundle\_name | string | 需要进行能耗调优的进程名。 | 和/proc/节点下的进程名一致。 |
| message\_type | XpowerMessageType | 需要获取能耗数据的类型。 | 数据类型包括：REAL\_BATTERY、APP\_STATISTIC、APP\_DETAIL、COMPONENT\_TOP、ABNORMAL\_EVENTS和THERMAL\_REPORT。 |

**结果分析**

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/LqWhrMLRSFiqmdiZMIiO6g/zh-cn_image_0000002829707523.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=BC44627C07E84710FD064EA3FB5F5019468A1B62107E63403E90824CEAA5C3A5)

通过DevEco->profiler->real time monitor工具，可以获取相关进程能耗数据。

### GPU plugin插件

获取GPU使用率相关信息的数据。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| pid | int | 需要进行调优的进程ID，与/proc/节点下的进程ID一致。 | - |
| report\_gpu\_info | bool | 是否展示指定进程的GPU使用率信息。 | true: 展示指定进程的GPU数据，需要设置pid。false: 不展示指定进程的GPU数据。 |

### CPU plugin插件

获取CPU使用率的相关信息。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| pid | int | 需要进行调优的进程ID。 | 和/proc/节点下的进程ID一致。 |
| report\_process\_info | bool | 是否展示指定进程的CPU使用率信息。 | true：展示指定进程的数据，需要设置pid参数；  false：不展示指定进程的数据，仅展示系统级CPU使用率数据。 |
| skip\_thread\_cpu\_info | bool | 是否跳过线程CPU使用率数据。 | true：不展示每个线程CPU使用率的信息，开启此参数时可以降低调优服务的开销；  false：展示每个线程CPU使用率的信息。 |

CPU 基本信息包含如下：

* Start Time：采集时间的时间戳。
* Duration：前一次采集到本次采集的时间差。
* TotalLoad%：总的CPU使用率。
* UserLoad%：CPU在用户态空间运行的使用率。
* SystemLoad%：CPU在内核空间运行的使用率。
* Process：进程号。

**结果分析**

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "cpu-plugin"
  sample_interval: 1000
  config_data {
  report_process_info: true
  }
}
CONFIG
```

此命令读取cpu的基本统计信息。执行命令后，通过hdc file recv /data/local/tmp/hiprofiler\_data.htrace命令将文件导出到当前目录，然后通过smartperf打开并解析。结果示例如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/fOUmxsLtQeKhx1RCXA4mUA/zh-cn_image_0000002829747465.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=89174F40E2837CD6CC3B581633820D7A2045BBC172DA8A8D0B04C02639F8D0D2)

### diskio plugin插件

获取整机磁盘I/O使用率的相关信息。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| report\_io\_stats | IoReportType | 磁盘I/O统计类型。 | 该类型为枚举类型，目前支持：IO\_REPORT。 |

当设置成IO\_REPORT时，会获得如下磁盘IO信息：

* Data Read：从磁盘读取到内存的总字节数。
* Data Read/sec：每秒从磁盘读取到内存的字节数。
* Data Write：从内存写入磁盘的总字节数。
* Data Write/sec：每秒从内存写入磁盘的字节数。
* Reads In：读入的字节数。
* Reads In/sec：每秒读取的字节数。
* Write Out：写入的字节数。
* Write Out/sec：每秒写入的字节数。

**结果分析**

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "diskio-plugin"
  sample_interval: 1000
  config_data {
  report_io_stats: IO_REPORT
  }
}
CONFIG
```

此命令读取disk io的基本统计信息。执行命令后，通过hdc file recv /data/local/tmp/hiprofiler\_data.htrace将文件导出到当前目录，然后通过smartperf打开并解析。结果示例如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ab/v3/SB8mLyKTQ8KR5moPPsYduQ/zh-cn_image_0000002801307614.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=B3366CDBEC4E887F1531609CAD45A688F63F80BC5DE4A6F87E13CB91C44FEA52)

### hidump plugin插件

获取应用进程的fps帧率的数据。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| report\_fps | bool | 是否报告帧率数据。 | true：报告应用进程的帧率数据；  false：不报告帧率数据。 |
| sections | uint32 | 每1秒上报多少次帧率数据。 | 默认值为10，即每隔100毫秒上报一次帧率数据。 |

**结果分析**

该插件暂时不支持smartperf工具方式的trace数据解析，只支持DevEco Studio模式下的trace数据解析。如下图所示：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/tfhHDM1QQH-Fz-ygtU7NHA/zh-cn_image_0000002801147666.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F547BA78E581D90893EDA08E74C5F8240D06EE9AF30ED16DC2277F39724E209)

### hisysevent plugin插件

获取系统事件记录的数据。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 详细介绍 |
| --- | --- | --- | --- |
| msg | string | 自定义的字符串。 | 该字符串作为保留字段，并未实际使用。使用时可传入空字符串 |
| subscribe\_domain | string | 订阅的domain。 | 该字段用来订阅具体的domain下的所有事件。如果为空串，则订阅所有domain下的所有事件。 |
| subscribe\_event | string | 订阅的event。 | 该字段用来订阅具体的event。如果为空串，则订阅所有event。 |

**结果分析**

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "hisysevent-plugin"
  config_data {
  msg: "hisysevent-plugin"
  subscribe_domain: ""
  subscribe_event: ""
  }
}
CONFIG
```

此命令示例抓取所有hisystem event订阅事件信息。执行命令后，通过hdc file recv /data/local/tmp/hiprofiler\_data.htrace将文件导出到当前目录，然后通过smartperf打开并解析。结果示例如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/55/v3/lR1B_43oTgGxStt7UQVN6g/zh-cn_image_0000002829707525.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=8032585B337BE01C9330757E9A7E8B0CB0B79E72B94B413CDFDE3BB628F1E0A4)

### network plugin插件

获取网络上行下载相关的数据。统计网络管理模块提供的网络流量、连接状态等。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 必选 | 详细介绍 |
| --- | --- | --- | --- | --- |
| pid | int32 | 进程ID。 | 否 | 获取指定进程的网络数据。可以传入多个参数。参数缺省时，则抓取整机的网络数据。 |
| startup\_process\_name | string | 启动的进程名。 | 否 | 如果需要抓取指定进程启动的网络数据，则需要指定此参数。 |
| restart\_process\_name | string | 重启的进程名。 | 否 | 如果需要抓取指定进程重启的网络数据，则需要指定此参数。 |

**注意** 

startup\_process\_name和restart\_process\_name不能同时为空。

网络信息数据包含如下：

* StartTime：采集时间的时间戳。
* Duration：前一次采集到本次采集的时间差。
* Data Received：接收的网络数据总字节数。
* Data Received/sec：每秒接收的网络数据字节数。
* Data Send：发送的网络数据总字节数。
* Data Send/sec：每秒发送的网络数据字节数。
* Packets In：接收的网络总数据包数。
* Packets In/sec：每秒接收的网络数据包数。
* Packets Out：发送的网络总数据包数。
* Packets Out/sec：每秒发送的网络数据包数。

**结果分析**

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "network-plugin"
  sample_interval: 1000
  config_data {
  }
}
CONFIG
```

此命令示例抓取整机网络数据信息。执行命令后，通过hdc file recv /data/local/tmp/hiprofiler\_data.htrace将文件导出到当前目录，然后通过smartperf打开并解析。结果示例如下图：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/xbTHIumdQ7mQoj35SaIqaw/zh-cn_image_0000002829747467.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=A2EBFA4A2E1AAFE79BC3E57F153539A92DB27A92901413BFE657245E4A901079)

### network profiler插件

获取进程的网络请求信息，会把每次HTTP请求当作一个数据点记录下来。

**参数介绍**

| 参数名字 | 类型 | 参数含义 | 必选 | 详细介绍 |
| --- | --- | --- | --- | --- |
| pid | int32 | 进程ID。 | 否 | 获取指定进程的网络数据。可以传入多个参数。参数缺省时，则抓取整机的网络数据。 |
| startup\_process\_name | string | 启动的进程名。 | 否 | 如果需要抓取指定进程启动的网络数据，则需要指定此参数。 |
| restart\_process\_name | string | 重启的进程名。 | 否 | 如果需要抓取指定进程重启的网络数据，则需要指定此参数。 |
| clock\_id | int | 时间时钟类型 | 是 | 1：BOOTTIME，系统启动后单调递增时间（含NTP调整）。  2：REALTIME，可调整的系统实时时间。  3：REALTIME\_COARSE，低精度实时时间。  4：MONOTONIC，无NTP调整的单调递增时间。  5：MONOTONIC\_COARSE，低精度单调递增时间。  6：MONOTONIC\_RAW，硬件原始单调递增时间。 |
| smb\_pages | int | 共享内存页数 | 是 | hiprofiler\_plugins进程和被调优进程建立的共享内存大小，建议值为16384个页大小，即：16384\*4096=67108864字节（64M）。 |
| flush\_interval | int | 磁盘写入间隔 | 否 | 每flush\_interval次网络请求触发一次磁盘写入，优化IO效率。  默认值为1。 |
| block | bool | 阻塞模式开关 | 否 | true：共享内存满时阻塞采集，可能影响性能。  false：共享内存满时丢弃超出部分的数据。  默认值为false。 |

**结果分析**

smartperf工具暂时不支持该插件的trace数据解析，若需分析network数据，请使用DevEco Studio的Profiler工具下的NetWork功能。可参考：

[网络诊断：NetWork分析](ide-profiler-network.md)

## 常用命令

### 堆内存分配调用栈数据采样记录

对com.example.insight\_test\_stage进程的堆内存分配操作进行抓栈，并开启fp回栈、离线符号化和统计模式。

```shell
$ hiprofiler_cmd \
  -c - \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
  save_file: false
  smb_pages: 16384
  max_stack_depth: 20
  process_name: "com.example.insight_test_stage"
  string_compressed: true
  fp_unwind: true
  blocked: true
  callframe_compress: true
  record_accurately: true
  offline_symbolization: true
  startup_mode: false
  statistics_interval: 10
  sample_interval: 256
  js_stack_report: 1
  max_js_stack_depth: 10
  }
}
CONFIG
```

采集的数据会被保存至/data/local/tmp/hiprofiler\_data.htrace文件中，该文件包含了内存泄漏分析所需的函数调用信息、线程和动态库维度内存分配情况，以及调用栈次数和分配大小聚类信息。开启离线符号化，fp回栈，统计模式均可以提升调优服务处理数据速率。

### 抓取指定进程CPU使用率。

对进程号为1234的进程采集CPU数据，采集时长为30s，采样周期为1000ms，调优数据传输的共享内存大小是16384个内存页，采集的数据会被保存至/data/local/tmp/hiprofiler\_data.htrace文件中。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 30 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "cpu-plugin"
  sample_interval: 1000
  config_data {
   pid: 1234
   report_process_info: true
  }
 }
CONFIG
```

### 抓取指定进程GPU图形内存调用栈

抓取指定进程的GPU图形内存调用栈（需要使用最新smartperf release版本解析文件，下载链接：[smartperf](https://gitcode.com/openharmony/developtools_smartperf_host/releases))。

```shell
$ hiprofiler_cmd \
  -c - \
  -t 30 \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
  save_file: false
  smb_pages: 16384
  max_stack_depth: 20
  pid: 11237
  string_compressed: true
  fp_unwind: true
  blocked: true
  callframe_compress: true
  record_accurately: true
  offline_symbolization: true
  startup_mode: false
  statistics_interval: 10
  malloc_disable: true
  memtrace_enable: true
  restrace_tag: "RES_GPU_VK"
  restrace_tag: "RES_GPU_GLES_BUFFER"
  restrace_tag: "RES_GPU_GLES_IMAGE"
  restrace_tag: "RES_GPU_CL_BUFFER"
  js_stack_report: 1
  max_js_stack_depth: 10
  }
}
CONFIG
```

命令中使用了malloc\_disable参数用于过滤nativeheap抓栈的数据；添加的restrace\_tag参数中没有"RES\_GPU\_CL\_IMAGE", 则不抓取OpenCL image类型的GPU内存分配栈。

### 抓取指定进程GlobalHandle对象的调用栈

从API version 23开始支持抓取指定进程创建[napi\_ref](use-napi-life-cycle.md#napi_ref)的调用栈，不会抓取创建弱引用的调用栈。

```shell
$ hiprofiler_cmd \
  -c - \
  -t 60 \
  -o /data/local/tmp/hiprofiler_data.txt \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
  save_file: false
  smb_pages: 16384
  max_stack_depth: 20
  pid: 11237
  string_compressed: true
  fp_unwind: true
  blocked: true
  callframe_compress: true
  record_accurately: true
  offline_symbolization: true
  startup_mode: false
  statistics_interval: 10
  malloc_disable: true
  memtrace_enable: true
  restrace_tag: "RES_ARK_GLOBAL_HANDLE"
  js_stack_report: 1
  max_js_stack_depth: 10
  }
}
CONFIG
```

### 抓取指定进程LocalHandle对象调用栈

从API version 23开始支持LocalHandle对象内存录制功能。例如，可通过如下方式对com.example.insight\_test\_stage进程进行内存录制。

```shell
$ hiprofiler_cmd \
  -c - \
  -t 60 \
  -o /data/local/tmp/hiprofiler_data.txt \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
  save_file: false
  smb_pages: 16384
  max_stack_depth: 20
  process_name: "com.example.insight_test_stage"
  string_compressed: true
  fp_unwind: true
  blocked: true
  callframe_compress: true
  record_accurately: true
  offline_symbolization: true
  startup_mode: true
  statistics_interval: 10
  malloc_disable: true
  memtrace_enable: true
  restrace_tag: "RES_ARK_LOCAL_HANDLE"
  js_stack_report: 1
  max_js_stack_depth: 10
  }
}
CONFIG
```

LocalHandle对象内存录制功能要求被测应用在启动时替换加载维测库，才能正常采集LocalHandle内存信息。

应用替换加载维测库方法：

1. 应用处于退出状态：下发LocalHandle对象内存录制命令，设置startup\_mode参数为true，然后启动应用，应用启动后即可进行数据采集。
2. 应用处于运行状态：下发LocalHandle对象内存录制命令，设置startup\_mode参数为true，然后重启应用，应用重启后即可进行数据采集。

**说明** 

1. 应用加载维测库后，只要应用不退出，维测库持续生效。此后，可以通过非启动模式录制LocalHandle内存，此时startup\_mode参数必须设置为false。
2. 使用此种方式后，此次应用打开的时长会变长，此次运行的性能上也会有损失。但不影响下次的使用。
3. 此种方式抓取到的LocalHandle内存一定是泄漏的。
4. 命令行方式获取的trace文件，可以通过DevEco Profiler[离线导入](ide-snapshot-basic-operations.md#section6760173514388)文件功能进行解析。导入的单个文件大小不超过1.5G。
5. 从API版本26.0.0开始，统计模式支持采集local/global handle地址信息能力。

### 手动控制采集时长

使用手动控制采集时长调优启停方式对com.example.insight\_test\_stage进程的堆内存分配操作进行抓栈。

调优开始：

```shell
$ hiprofiler_cmd start \
  -c - \
  -s \
  -k \
<<CONFIG
request_id: 1
session_config {
  buffers {
  pages: 16384
  }
}
plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
  save_file: false
  smb_pages: 16384
  max_stack_depth: 20
  process_name: "com.example.insight_test_stage"
  string_compressed: true
  fp_unwind: true
  blocked: true
  callframe_compress: true
  record_accurately: true
  offline_symbolization: true
  startup_mode: false
  statistics_interval: 10
  sample_interval: 256
  js_stack_report: 1
  max_js_stack_depth: 10
  }
}
CONFIG
```

调优结束：

```shell
$ hiprofiler_cmd stop
```

### 使用文件缓存模式

从API version 24开始支持使用文件缓存模式，可通过如下方式对com.example.insight\_test\_stage进程进行内存录制。

**说明** 

使用文件缓存模式时，use\_file\_cache\_mode必须设置为true。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 60 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   save_file: false
   smb_pages: 16384
   max_stack_depth: 20
   process_name: "com.example.insight_test_stage"
   string_compressed: true
   fp_unwind: false
   blocked: true
   callframe_compress: true
   record_accurately: true
   offline_symbolization: true
   startup_mode: false
   max_js_stack_depth: 20
   use_file_cache_mode: true
  }
 }
CONFIG
```

### 抓取指定进程三合一维测日志

从API版本26.0.0开始支持抓取指定进程三合一维测日志，具体包含调用栈trace、堆快照rawheap、map映射文件，可配合[RES\_ARK\_GLOBAL\_HANDLE](hiprofiler.md#抓取指定进程globalhandle对象的调用栈)和[RES\_ARK\_LOCAL\_HANDLE](hiprofiler.md#抓取指定进程localhandle对象调用栈)使用。

**说明** 

抓取三合一维测日志，须在[native hook插件](hiprofiler.md#native-hook插件)配置中增加[restrace\_tag参数](hiprofiler.md#restrace_tag参数介绍)为RES\_COMPOSITE\_HEAP。

三合一维测日志保存至[命令行](hiprofiler.md#命令行说明)-o参数指定的zip压缩文件中。若未设置-o参数，则默认保存至/data/local/tmp/hiprofiler\_data\_{timestamp}.zip中。三合一维测日志文件仅保留最新的一份记录。

采集的进程仅支持[使用调试证书签名的应用](hiprofiler.md#使用调试证书签名的应用)。

示例命令：

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.zip \
  -t 60 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   save_file: false
   smb_pages: 16384
   max_stack_depth: 20
   process_name: "com.example.insight_test_stage"
   string_compressed: true
   fp_unwind: true
   blocked: true
   callframe_compress: true
   record_accurately: true
   offline_symbolization: true
   js_stack_report: 1
   max_js_stack_depth: 20
   filter_size: 0
   statistics_interval: 10
   restrace_tag: "RES_COMPOSITE_HEAP"
   restrace_tag: "RES_ARK_LOCAL_HANDLE"
   restrace_tag: "RES_ARK_GLOBAL_HANDLE"
   startup_mode: true
   memtrace_enable: true
   malloc_disable:false
   discard_destroyed_traces: true
  }
 }
CONFIG
```

### 开启NativeLeaks特性

从API版本26.0.0开始支持NativeLeaks（采集不可达内存数据）特性。开启NativeLeaks特性后，在调优结束时会将调优期间未释放的堆内存分配信息生成不可达内存快照文件，保存至/data/local/tmp/memleak-native-orphansnapshot-<pid>.txt中。文件名中的pid为目标进程的进程ID，startup\_mode为true时pid为0。

**说明** 

开启NativeLeaks特性，[native hook插件](hiprofiler.md#native-hook插件)的**native\_orphansnapshots\_enable**参数必须设置为**true**。

```shell
$ hiprofiler_cmd \
  -c - \
  -o /data/local/tmp/hiprofiler_data.htrace \
  -t 180 \
  -s \
  -k \
<<CONFIG
 request_id: 1
 session_config {
  buffers {
   pages: 16384
  }
 }
 plugin_configs {
  plugin_name: "nativehook"
  sample_interval: 5000
  config_data {
   smb_pages: 16384
   max_stack_depth: 30
   process_name: "com.example.insight_test_stage"
   fp_unwind: true
   blocked: true
   offline_symbolization: true
   startup_mode: false
   statistics_interval: 30
   js_stack_report: 1
   max_js_stack_depth: 10
   use_file_cache_mode: true
   discard_destroyed_traces: true
   native_orphansnapshots_enable: true
  }
 }
CONFIG
```

调优结束后，会在/data/local/tmp/目录下生成两个文件：

* hiprofiler\_data.htrace：包含完整的堆内存分配和释放调用栈数据，可通过smartperf或DevEco Studio解析。
* memleak-native-orphansnapshot-<pid>.txt：不可达内存快照文件，记录了调优期间未释放的堆内存分配地址和大小。该文件不包含调用栈信息，需与htrace文件配合使用，分析定位可疑泄漏点的调用栈信息。

**注意** 

开启NativeLeaks特性后每次调优开始时会自动清理/data/local/tmp/目录下上一次的memleak-native-orphansnapshot-\*.txt快照文件，仅保留最新一份；文件内容格式为二进制，需要使用十六进制编辑器查看，其中数值为小端字节序编码。

快照文件解析说明：

```tex
4E 53 4E 41 50 31 2E 30 64 00 00 00 00 00 00 00
20 C0 E0 8F 5A 00 00 00 20 00 00 00 00 00 00 00
C0 B7 E0 8F 5A 00 00 00 40 00 00 00 00 00 00 00
60 80 E0 8F 5A 00 00 00 30 00 00 00 00 00 00 00
...
```

第一行的前8个字节4E 53 4E 41 50 31 2E 30，转成字符形式即为“NSNAP1.0”，代表了本文件的版本号，该字段固定不变。

第一行的后8个字节64 00 00 00 00 00 00 00，代表了泄漏点的数量，即0x0000000000000064，转成10进制为100，本次检测到了100个泄漏点，该值会随着上报的节点数量进行变化。

根据检测到的泄漏点数量，第二行开始会展示相对应数量的信息，每16字节为一组。

以第二行为例，前8字节代表地址：0x0000005A8FE0C020，后8字节代表大小：0x0000000000000020，即32个字节。

## 常见问题

### 调优出现异常

**现象描述**

使用hiprofiler\_cmd命令时，显示Service not started。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/kSHvcj2ZTOi8oX7gV25qcQ/zh-cn_image_0000002801307616.png?HW-CC-KV=V1&HW-CC-Date=20261209T043814Z&HW-CC-Expire=31536000000&HW-CC-Sign=C4A6B7DB43FC53FEC32B4CE516186EE9691F27EB3298F5A6396BD8B0DB0537FD)

**可能原因&解决方法**

调优服务未能开启，说明正在使用DevEco Studio调优或者上次调优异常退出，需要执行hiprofiler\_cmd -k之后再重新执行调优命令。

### 抓取到的trace文件为空

**现象描述**

抓取到的trace文件是空的

**可能原因&解决方法**

需要检查生成文件的路径是否在/data/local/tmp/目录下。如果目标路径是/data/local/tmp下的一个文件夹，则尝试对文件夹执行chmod 777操作。如果是user版本使用nativehook或者network profiler插件抓取的应用不是[使用调试证书签名的应用](hiprofiler.md#使用调试证书签名的应用)，也抓不到数据。

### 调优数据疑似不准确

**现象描述**

hiprofiler抓取到的native heap和hidumper查看的native heap有差异。

**可能原因&解决方法**

hidumper抓取的是进程维度内存使用情况，hiprofiler抓取到的是进程用户态通过基础库函数（malloc，mmap，realloc等，operator new也是调用的malloc）分配堆内存的数据。两者之间会有差异，差异存在于线程的内存缓存，堆内存延迟释放，加载器使用内存等。

### 调优时目标进程卡顿

**现象描述**

使用hiprofiler\_cmd命令抓取应用进程的内存trace，采用FP回栈或者dwarf回栈时，出现应用进程卡顿。

**可能原因&解决方法**

可以通过hiprofiler\_cmd命令中config参数配置来进行调整。

hiprofiler\_cmd命令中config参数的调整方法如下：

* 适当减小max\_stack\_depth和max\_js\_stack\_depth参数的值，减少回栈深度，减少调用栈信息的采集。
* 适当增大smb\_pages参数的值，增大调优数据传输的共享内存大小。默认值为16384个页大小，即：16384\*4096=67108864字节（64M）。可以调整到128M。
* 适当增加sample\_interval参数的值，增大采样线程栈的大小。默认值为256，可以调整到512。

### 调优时使用FP回栈异常

**现象描述**

使用hiprofiler\_cmd命令抓取应用进程的内存trace，对应的共享库（SO）无法进行基于FP的栈回溯。

**可能原因&解决方法**

检查对应的共享库编译时是否开启了-fomit-frame-pointer编译选项，需保证该选项保持关闭状态。
