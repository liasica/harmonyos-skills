---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/e2e-verification
title: 端到端验证
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 应用文件 > 应用数据备份恢复 > 设备升级应用数据迁移适配指导 > 验证应用数据迁移 > 端到端验证
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:58+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:ad05c1c1e31bc187d50d20a131640318ef09feb9cb343db44fac1f9f8a6c25a7
---

应用适配完成并[上架到华为应用市场](../app/agc-help-releaseharmony-0000001933963166.md)之后，开发者需要模拟终端用户将终端设备从HarmonyOS 4.X升级到HarmonyOS 5.0及以上版本的场景，端到端验证应用数据迁移结果。

1. 在应用适配完成并上架到华为应用市场之后，开发者可以端到端验证应用数据迁移结果。当前开发者持有的终端设备为HarmonyOS 5.0及以上版本。开发者在验证升级前，需要将设备从HarmonyOS 5.0及以上版本回退到HarmonyOS 4.X。系统回退的入口为：**设置** > **系统** > **开发者选项** > **系统回退**。
2. 将终端设备回退到HarmonyOS 4.X后，需要预置APK应用的数据。在数据预置完成后，开发者需要将终端设备从HarmonyOS 4.X升级到HarmonyOS 5.0及以上版本。系统更新的入口为：**设置** > **系统和更新** > **软件更新**。
3. 终端设备成功从HarmonyOS 4.X升级到HarmonyOS 5.0及以上版本，走过开机向导界面后，开始执行应用数据迁移。开发者请在应用数据迁移结束后，验证应用数据迁移的结果。
