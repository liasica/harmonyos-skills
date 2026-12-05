---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/development-environment-faq-0002
title: npm包安装失败问题排查
breadcrumb: FAQ > DevEco Studio > 环境准备 > 常见问题 > npm包安装失败问题排查
category: harmonyos-faqs
scraped_at: 2026-12-05T10:29:41+08:00
doc_updated_at: 2026-12-04
content_hash: sha256:b6addbd268bfd9ff092f16d6eb86bb105e4d65b32b3d480656b749d4c17a9ade
---

**Q：执行npm install命令安装npm包时，可能会提示安装失败。**

**A**：安装失败的原因有多种，排查方案如下。

1. 可能原因：未配置鸿蒙npm仓库地址，默认源中不存在@ohos域名下的包，导致npm install拉取鸿蒙专属包失败

   排查方法：执行 npm config get @ohos:registry 检查是否已配置鸿蒙npm仓库地址；若未配置，执行以下代码后重新执行 npm install。

   ```bash
      npm config set @ohos:registry=https://repo.harmonyos.com/npm/
   ```
2. 可能原因：DevEco Studio内置Node.js安装在系统目录下，普通用户无写入权限，全局安装时报EPERM错误（operation not permitted, mkdir）

   排查方法：检查报错信息中是否包含 EPERM 或 operation not permitted；若在DevEco Studio中执行npm install -g 时出现该报错，以管理员身份重新运行DevEco Studio后再执行安装命令。
3. 可能原因：npm与Node.js版本组合不在支持范围内（报错信息包含 npm warn cli npm vX does not support Node.js vY）

   排查方法：执行 npm -v 和 node -v 查看当前版本组合；若存在版本不匹配警告，先卸载不匹配的node，执行 npm install -g npm@版本号 安装与node版本对齐的npm，再重新安装依赖。
4. 可能原因：网络无法连接镜像源，处于代理环境或.npmrc镜像源配置异常，导致连接超时（报错包含 ETIMEDOUT）

   排查方法：检查报错信息中是否包含 ETIMEDOUT；检查用户目录下 .npmrc 文件中的registry配置是否正确；可切换为镜像源后重试安装。

   ```bash
      npm config set registry https://registry.npmmirror.com
   ```
