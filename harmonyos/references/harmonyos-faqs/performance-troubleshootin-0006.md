---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/performance-troubleshootin-0006
title: 如何获取CPU使用率
breadcrumb: FAQ > 应用质量 > 技术质量 > 性能 > 故障排查 > 如何获取CPU使用率
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:09+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:f49761dca862b824c395ae0f5ef339f8b9bb5df47afb73dff25c47331b084e68
---

**Q：如何分别获取系统、进程、线程的CPU使用率？**

**A：**获取CPU使用率分为系统的CPU使用率、进程的CPU使用率和线程的CPU使用率三种情况。

* 获取[系统的CPU](../harmonyos-references/js-apis-hidebug.md#hidebuggetsystemcpuusage12)资源占用情况。如当系统资源CPU占用为50%时，将返回0.5。代码示例如下：

  ```ts
  import { hidebug } from '@kit.PerformanceAnalysisKit';

  let systemCpuUsage = hidebug.getSystemCpuUsage(); // 获取系统的CPU资源占用情况
  ```
* 获取[进程的CPU](../harmonyos-references/js-apis-hidebug.md#hidebuggetcpuusage9)使用率，如占用率为50%，则返回0.5。代码示例如下：

  ```ts
  import { hidebug } from '@kit.PerformanceAnalysisKit';

  let cpuUsage: number = hidebug.getCpuUsage(); // 获取进程的CPU使用率
  ```

  在7.0 Beta1及之前版本中，应用冷启动几次后getCpuUsage可能偶现返回0。该问题已在7.0 Beta2版本修复，hidebug已集成独立的CPU使用率采集功能，不再依赖hiview采集。
* 获取应用[线程的CPU](../harmonyos-references/js-apis-hidebug.md#hidebuggetappthreadcpuusage12)使用情况。返回当前应用进程下所有ThreadCpuUsage数组，数组中每个ThreadCpuUsage对象包含线程号和线程CPU使用率。代码示例如下：

  ```ts
  import { hidebug } from '@kit.PerformanceAnalysisKit';

  let appThreadCpuUsage: hidebug.ThreadCpuUsage[] = hidebug.getAppThreadCpuUsage(); // 获取应用线程CPU使用情况
  let threadCpuUsage = '';
  for (let i = 0; i < appThreadCpuUsage.length; i++) {
    threadCpuUsage =
      threadCpuUsage + `threadId=${appThreadCpuUsage[i].threadId}, cpuUsage=${appThreadCpuUsage[i].cpuUsage}` +
        '\n';
  }
  ```
