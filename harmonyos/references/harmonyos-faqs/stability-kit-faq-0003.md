---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/stability-kit-faq-0003
title: hilog日志查看与输出问题排查
breadcrumb: FAQ > 应用质量 > 技术质量 > 稳定性 > 常见问题 > hilog日志查看与输出问题排查
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:06+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:1f039be8d3dc4e42b0d3d6b72a24f264e0cb31cc2faa031590bd144cf1828796
---

**Q：使用hilog命令查看日志时，发现某些日志没有输出，或者日志时有时无，如何解决？**

**A：**处理方式如下：

1. 当前全局日志级别设置过高，低于该级别的日志不会被打印。

   使用hilog -b D命令开启DEBUG级别日志显示。

   ```shell
   hdc shell hilog -b D
   ```

   或者按需设置其他级别。

   ```shell
   hdc shell hilog -b I   # 只显示INFO及以上级别
   hdc shell hilog -b W   # 只显示WARN及以上级别
   ```
2. 日志打印量过大，触发了系统的流控机制。

   查看流控警告：在日志中搜索关键字LOGLIMIT、Slow reader missed、write socket failed。

   临时关闭流控（重启后失效）。

   ```shell
   # 关闭进程级流控
   hdc shell hilog -Q pidoff

   # 关闭domain级流控
   hdc shell hilog -Q domainoff
   ```

   增大缓冲区：默认hilog buffer大小为256K，可增大到最大16M。

   ```shell
   hdc shell hilog -G 16M
   ```

   减少日志量：关闭不必要的DEBUG日志，或只开启特定domain的日志。

   ```shell
   # 只显示指定domain的INFO级别日志
   hdc shell hilog -b I -D d003200
   ```

**Q：在代码中使用了hilog.debug()，但控制台看不到DEBUG日志，如何解决？**

**A：**处理方式如下：

1. 开启DEBUG开关。

   ```shell
   hdc shell hilog -b D
   ```
2. 检查代码中的日志级别：确保调用hilog.isLoggable()检查日志是否可打印。
3. 确认应用版本：DEBUG级别日志在release版本中默认不打印，需要在调试版本或开启调试开关。

**Q：命令行中显示的中文日志出现乱码，如何解决？**

**A**：处理方式如下：

* 临时解决（当前窗口生效）。

  ```shell
  chcp 65001
  hdc shell hilog
  ```
* 永久解决：创建批处理脚本，设置UTF-8编码。

  ```shell
  @echo off
  cmd /k chcp 65001
  ```

  保存为.bat文件，每次通过该脚本启动命令行。

**Q：只想查看某个应用的日志，但日志中混杂了其他应用的信息，如何解决？**

**A：**处理方式如下：

* 按进程名过滤。

  ```shell
  # 查看指定进程名的日志
  hdc shell hilog | grep "com.example.myapp"
  ```
* 按domain过滤：如果知道应用的domain ID。

  ```shell
  hdc shell hilog -D 03200
  ```
* 按tag过滤。

  ```shell
  hdc shell hilog -b D
  ```
* 组合过滤。

  ```shell
  # 查看指定domain的ERROR级别日志
  hdc shell hilog -L E -D 03200
  ```
