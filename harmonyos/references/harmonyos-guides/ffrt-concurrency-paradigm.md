---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ffrt-concurrency-paradigm
title: Function Flow Runtime并发范式
breadcrumb: 指南 > 系统 > 基础功能 > Function Flow Runtime Kit（任务并发调度服务） > Function Flow Runtime并发范式
category: harmonyos-guides
scraped_at: 2026-12-01T17:19:56+08:00
doc_updated_at: 2026-10-28
content_hash: sha256:9ef34d9458c0e104909a83a2d78fcb7da7a67bc175552eda8ec1847f5c3809f5
---

为了应对实际业务中，任务执行顺序固定、灵活优先级调度以及复杂的任务依赖关系等场景，FFRT支持串行队列、并发队列和图依赖三种不同的并发范式。

## 串行队列（Serial Queue）

串行队列并发范式常用于解决以下场景中的问题：

1. **顺序执行**：某些任务需要按特定顺序执行，串行队列可以确保任务按添加的顺序逐一执行，避免了乱序执行带来的数据不一致性和错误。
2. **数据安全**：在并发环境中访问和修改共享资源时，容易出现竞争条件。使用串行队列可以避免多个线程同时访问共享资源，确保数据的一致性和安全性。
3. **任务协调**：串行队列可以用来协调复杂任务的执行顺序，例如在进行多个依赖关系的任务时，确保前一个任务完成后再开始下一个任务。
4. **简化开发**：相较于手动管理锁和同步机制，串行队列的使用更加简洁明了。开发者只需将任务添加到队列中，系统会自动处理任务的调度和执行顺序，减少了开发和调试的复杂性。
5. **资源管理**：在某些情况下，限制并发任务的数量可以避免资源争用和过载。串行队列可以控制并发任务的数量，优化系统资源的使用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/CSqMqOJOQvCyyGcMLyI9kw/zh-cn_image_0000002797992182.png?HW-CC-KV=V1&HW-CC-Date=20261201T091956Z&HW-CC-Expire=31536000000&HW-CC-Sign=AEC6E9D9F180DA9DA23C06A1BF9BEC9A1D2BDED608D287C7205B86F654F67D26)

串行队列并发范式开发样例可以参考[串行队列(C)](ffrt-concurrency-serial-queue-c.md)/[串行队列(C++)](ffrt-concurrency-serial-queue-cpp.md)

## 并发队列（Concurrent Queue）

并发队列并发范式常用于解决以下场景中的问题：

1. **提高并发度**：并发队列允许多个任务同时执行，充分利用多核处理器的计算能力，显著提高系统的并发度和整体性能。
2. **资源高效利用**：并发队列能将任务分配到可用的CPU核心上，优化资源的使用，减少任务的等待时间和资源争用。
3. **任务调度灵活**：并发队列允许任务按照不同的优先级（Priority）和QoS进行调度，确保关键任务能够及时执行，提高系统的响应速度。
4. **避免资源冲击**：并发队列允许设置最大并发度，避免任务并发过多对系统资源造成的冲击，从而保证系统的稳定性和性能。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/t9xvq_6wRO-rZY_wUKJiQw/zh-cn_image_0000002826632049.png?HW-CC-KV=V1&HW-CC-Date=20261201T091956Z&HW-CC-Expire=31536000000&HW-CC-Sign=D519C3038CDA6FFFE7C36226858219F60C87F12E422099AD6B6E83478C9F57F7)

并发队列并发范式开发样例可以参考[并发队列(C)](ffrt-concurrency-concurrent-queue-c.md)/[并发队列(C++)](ffrt-concurrency-concurrent-queue-cpp.md)

## 图依赖并发（Task Graph）

图依赖并发范式常用于解决以下场景中的问题：

1. **复杂任务依赖关系**：在许多实际应用中，任务之间存在复杂的依赖关系。图依赖并发范式通过使用有向图来表示任务及其依赖关系，能够清晰地管理和调度这些任务。
2. **动态任务调度**：当任务的依赖关系和执行顺序需要根据运行时的条件动态决定时，图依赖并发范式可以灵活地调整任务的调度，确保任务按正确的顺序执行。
3. **并行任务执行**：图依赖并发范式允许多个不相互依赖的任务并行执行，从而最大化利用系统的计算资源，提高并发度和执行效率。
4. **结构化并发**：图依赖并发范式中可以通过明确的任务生命周期和依赖关系，确保并发任务的创建和完成在代码结构中清晰可见，减少并发编程的复杂性和错误。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/65/v3/Z-7Y-A1fTvGD0BZS0k8L3A/zh-cn_image_0000002826512109.png?HW-CC-KV=V1&HW-CC-Date=20261201T091956Z&HW-CC-Expire=31536000000&HW-CC-Sign=99895C61846C94E7728800C9332554EF55E273268E38B067D9EAA1D728CF4089)

图依赖并发范式开发样例可以参考[图依赖并发(C)](ffrt-concurrency-graph-c.md)/[图依赖并发(C++)](ffrt-concurrency-graph-cpp.md)

## 任务伙伴（Job Partner）

从API version 20开始，FFRT支持Job Partner(任务伙伴)功能。任务伙伴并发范式常用于解决以下场景中的问题：

1. **多线程协作**：在许多实际应用中，某些功能需要在特定环境进行运行，而其他功能可以在任何环境运行，这个时候需要多线程协作，部分功能在A线程运行，然后回到B线程，最后再回到A线程。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/66/v3/orjUi3AXQoO9dmXbyDofmg/zh-cn_image_0000002798152110.png?HW-CC-KV=V1&HW-CC-Date=20261201T091956Z&HW-CC-Expire=31536000000&HW-CC-Sign=90B3DE09F63460E52D4EA4623C465E05A8C7B53F40F770CC64D244A842E06491)
2. **动态并发调度**：有些场景并发任务数量动态变化，时多时少，所以可以通过动态调整worker数量来最大提升性能，降低调度开销。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/2_PUXaF6Q9q2A6BKDT5LJw/zh-cn_image_0000002797992184.png?HW-CC-KV=V1&HW-CC-Date=20261201T091956Z&HW-CC-Expire=31536000000&HW-CC-Sign=F9A73B4905832662C07CEDC1F610F0BD8B33F158F3F38180D7DF5478063BD324)

   图中的参数如下所示：

   * job\_num 提交的任务数。
   * partner\_num worker数量。
   * threshold 表示任务堆积到指定数量后才会启动worker。
   * ratio 表示任务数和worker数的比例。
   * max 表示最大worker数。

协作并发范式开发样例可以参考[任务伙伴(C++)](ffrt-concurrency-job-partner-cpp.md)
