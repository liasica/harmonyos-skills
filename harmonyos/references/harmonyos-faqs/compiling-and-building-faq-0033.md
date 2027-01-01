---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/compiling-and-building-faq-0033
title: 构建任务与文件冲突报错
breadcrumb: FAQ > DevEco Studio > 编译构建 > 常见问题 > 构建任务与文件冲突报错
category: harmonyos-faqs
scraped_at: 2027-01-01T09:24:58+08:00
doc_updated_at: 2026-12-31
content_hash: sha256:5b00a31425bb8cc41b3efd684b38675472ff0fea23a8e90c34cb82c6e73c8e0b
---

**Q：构建报错“Cannot read properties of undefined(reading 'XXX')”时如何排查和解决？**

**A**：请先根据XXX的值从以下场景排查，没解决问题再参考最终方案。

* 场景一：

  问题现象：编译构建时，出现报错“Cannot read properties of undefined(reading 'setEnabled')”。

  问题确认：

  1. hvigorfile.ts里有如下代码：

     ```ts
     import { hvigor, getHvigorNode } from "@ohos/hvigor"
     import { hapTasks} from '@ohos/hvigor-ohos-plugin';
     // Problem Code
     getHvigorNode(__filename).getTaskByName('XXX').setEnabled(false);
     export default {
         system: hapTasks, /* Built-in plugin of Hvigor. It cannot be modified. */
         plugins:
     ```
  2. 确保getTaskByName的使用位置是在Hvigor的配置阶段及之后的生命周期里，包括beforeNodeEvaluate、afterNodeEvaluate、nodesEvaluated、taskGraphResolved、buildFinished。

  参考链接：[生命周期及hook点](../harmonyos-guides/ide-hvigor-life-cycle.md#section746253616316)。
* 场景二：

  问题现象：编译构建时，出现报错“Cannot read properties of undefined(reading 'isSO')”。

  解决措施：升级到DevEco Studio 5.1.0.840及以上的版本。
* 场景三：

  问题现象：编译构建时，出现报错“Cannot read properties of undefined(reading 'getPluginId')”。

  解决措施：

  1. 确保hvigorfile.ts里export default的对象中的字段system的值是appTasks/hapTasks/hspTasks/harTasks之一。

     ```ts
     import { harTasks } from '@ohos/hvigor-ohos-plugin';

     export default {
         system: harTasks,  /* Built-in plugin of Hvigor. It cannot be modified. */
         plugins:
     ```
  2. 确认DevEco Studio是否有使用安全加固等三方插件。如果有，可以先禁用三方插件，看是否会复现问题，还能复现就参考下面的最终方案。
* 场景四：

  问题现象：执行hap覆盖率测试时，出现报错：“Error Message: Cannot read properties of undefined (reading 'module')”。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/92/v3/UHRNH3kbT32D4jrrRbSc-g/zh-cn_image_0000002774299982.png?HW-CC-KV=V1&HW-CC-Date=20270101T012457Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B073A4F9D8EC5BDC6E6F0AFF9C7DB384C8B1DCB45A1F060E0B2F41C86D778D1 "单击放大")

  可能原因：工程下hap和hsp模块的build-profile.json5中targets包含ohosTest，但是ohosTest目录不存在，导致构建过程获取模块的ohosTest信息失败。

  解决措施：检查工程所有模块，如果build-profile.json5下targets里配置了ohosTest，模块内确保有src/ohosTest目录及目录对应结构；如不需要ohosTest，则在targets内删除ohosTest。

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/94/v3/3UUkoLhlQLSBSHarnWN0gg/zh-cn_image_0000002774459966.png?HW-CC-KV=V1&HW-CC-Date=20270101T012457Z&HW-CC-Expire=31536000000&HW-CC-Sign=30F94BE22543980F52BBD4A7454A5DD70D30C8A7C910E78CE4DDF99A2BA56822 "单击放大")

最终方案：

如果以上场景都不符合，打开堆栈后，根据堆栈信息排查代码。

堆栈打开方法：工程根目录hvigor/hvigor-config.json5文件中配置如下内容。

```json
{
  "debugging": {
    "stacktrace": true
    /* Disable stacktrace compilation. Value: [ true | false ]. Default: false */
  },
}
```

优先排查hvigorconfig.ts文件和hvigorfile.ts文件，其他代码次之。

如果上述文件中并未排查出问题，请及时提单反馈。

请按照如下步骤进行操作：[提单链接](https://developer.huawei.com/consumer/cn/support/)，在线提单 -> 问题分类选择“HarmonyOS NEXT / 开发工具 / DevEco Studio”。

**Q：命令行手动执行构建命令时，如果构建失败并提示“ERROR: Task xxx was not found in the project xxx”，应该如何处理？**

**A**：请检查以下内容：

* 确认任务名称是否正确。
* 确认项目中是否包含该任务。
* 确认项目路径是否正确。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8a/v3/-aAOkBijRhSh-GQcDP2iaw/zh-cn_image_0000002803619777.png?HW-CC-KV=V1&HW-CC-Date=20270101T012457Z&HW-CC-Expire=31536000000&HW-CC-Sign=0D1EB13E5424344806D61DA355B5BAB8413D38711D6B46AEA2D14EA6B4E48FD5 "单击放大")

问题确认：

1. 执行hvigor tasks命令，查看该命令是否存在。
2. 查看对应工程中module.json5文件中“type”字段是否为命令执行模块。比如图中执行assembleHar命令，是对工程中的har模块进行打包，若module.json5文件中的“type”字段不是“har”类型，则会出现上述错误提示。

解决措施：

1. 执行正确命令。
2. 查看工程中 module.json5 文件的“type”字段，执行相应命令。

**Q：编译构建时，出现错误信息“Duplicated files found in module xxx. This may cause unexpected errors at runtime”。**

**A**：构建时存在不同版本的同名SO文件会导致问题。例如，将har模块产物中的SO文件拷贝到entry模块的libs目录下，此时har模块和entry模块中都有一个名为libhar.so的文件。如果再配置entry依赖har，构建entry时就会出现错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d9/v3/1mW9VgCYSbK7pRUqy6B2yg/zh-cn_image_0000002774299996.png?HW-CC-KV=V1&HW-CC-Date=20270101T012457Z&HW-CC-Expire=31536000000&HW-CC-Sign=38E0DA30C150EE4CD234C9A205EBDEA49AF94FFA1A94B3602D6C196A884E51B0 "单击放大")

使用select、pickFirsts、pickLasts等配置项选择要使用的.so文件。select提供对 native 产物的精准选择，优先级高于excludes、pickFirsts等配置项。pickFirsts和pickLasts按照.so文件的优先级顺序打包，优先级顺序基于依赖收集的顺序，越晚被收集的优先级越高。

具体可参考：[模块级build-profile.json5文件](../harmonyos-guides/ide-hvigor-build-profile.md)。

在entry/build-profile.json5中，配置select选中har模块中的so文件，package选中包名为har的模块，include选中libhar.so文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a5/v3/5w6aryXPS1ar9ztht4Qufw/zh-cn_image_0000002774300002.png?HW-CC-KV=V1&HW-CC-Date=20270101T012457Z&HW-CC-Expire=31536000000&HW-CC-Sign=B4F2A5F6BCD1E62B5551C0B6E71AD2BB57F2552B3803A0C6C42D850AC6F0E6D7 "单击放大")

**Q：Hvigor编译构建时报错“Error Code: 11204004，Error: File Resource Error”如何解决？**

**A**：执行Hvigor编译时提示“Tools execution failed”，报错“Error Code: 11204004，Error: File Resource Error”，报错信息形如“Failed to copy the file from '.../xxx/src/main/resources/rawfile/xxx.png' to '.../entry/build/.../intermediates/res/default/resources/rawfile/xxx.png', No error”。该问题多见于clean后首次全量构建，且为间歇性出现。

问题原因：[restool](../harmonyos-guides/restool.md)工具多线程并行编译资源时，所有依赖模块的[rawfile](../harmonyos-guides/resource-categories-and-access.md)文件会统一拷贝到entry模块构建产物目录下的rawfile目录。Windows下多线程并发写入同一目录时存在文件系统竞态条件，文件拷贝API返回失败但GetLastError()为0，因此报错信息末尾显示“No error”。clean后首次全量构建时，资源编译任务检测到resConfig.json不存在，触发全量资源编译，多个线程同时向同一目标目录拷贝rawfile文件，线程调度时序的不确定性导致间歇性竞态失败；增量编译时构建中间产物已存在，restool无需全量重新拷贝rawfile文件，因此不会触发该竞态。跨模块rawfile重名文件会加剧并发写入冲突的概率。

解决措施：

方案一（快速规避）：遇到报错时，手动删除entry模块的资源中间产物目录（entry/build/product/intermediates/res/default/resources/rawfile）后重新编译。此操作会清除残留的半成品目录，使下次拷贝从干净状态开始。

方案二：消除跨模块rawfile重名文件，对重名文件添加模块前缀重命名（如my\_end.png）。

方案三（降低竞态概率）：在工程根目录的[hvigor-config.json5文件](../harmonyos-guides/ide-hvigor-set-options.md)中关闭Hvigor并行执行，关闭后编译时间会有所增加，配置如下：

```json
{
  "execution": {
    "parallel": false
  }
}
```
