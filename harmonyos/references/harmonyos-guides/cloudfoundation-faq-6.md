---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-faq-6
title: 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > Cloud Foundation Kit常见问题 > 云存储 > 调用云存储业务接口失败，app日志提示“"state":65”，upload进程日志提示“404 Not Found”
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:54+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:5cec240dc200d17bcba40aaefc53095d7b3863c437b0c2c8ad60a42ba38223d9
---

**问题现象**

通过“使用指定的实例”方式初始化云存储实例时，调用业务接口（如调用uploadFile接口上传文件）失败，出现如下错误提示：

* app日志提示“"state":65”

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/10/v3/namclY4ATTydleDO_aBP9g/zh-cn_image_0000002843778741.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F046CA8CBC4E310215D218C4DAF199E0FC116E78286CAC6E897F131A682D6BA)
* upload进程的日志提示“404 Not Found”（通过设置“No filters”模式、过滤“C01C50”关键字查找）

  ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/ltyECqKERlCpsl7smrIpVA/zh-cn_image_0000002815578980.png?HW-CC-KV=V1&HW-CC-Date=20261226T232854Z&HW-CC-Expire=31536000000&HW-CC-Sign=BB1CB7FABC0998FE3CDD24F43A93C02FC628F53AA43EFC04AC1D9502CCB6335C)

**解决措施**

出现此问题，原因是当前云侧不存在该存储实例，或传入的存储实例名称错误。

请检查您传入的存储实例名称，确保云侧存在该存储实例，且传入的存储实例名称与云侧存储实例名称完全一致。
