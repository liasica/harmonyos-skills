---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/command-line-tool-faq-0001
title: OHPM依赖安装异常与使用常见问题
breadcrumb: FAQ > DevEco Studio > 命令行工具 > 常见问题 > OHPM依赖安装异常与使用常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:23+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:fcaa177edbf21597f34ec9201247ea1d045ee3593291dc41af07b53f4445005e
---

**Q：报错Error: 00617101 Fetch Pkg Info Failed.**

**Error Message: FetchPackageInfo: "@ohos/lottie" failed.**

**Original Error: NOTFOUND package '@ohos/lottie@latest' not found from all the registries. 如何解决？**

**A**：处理方式如下：

1. 排查.ohpmrc中是否配置了正确的中心仓地址。

   项目级配置文件：/path/to/my/project/.ohpmrc。

   用户级配置文件：~/.ohpm/.ohpmrc。

   MacOS默认位置：~/.ohpm/.ohpmrc。

   windows操作系统默认位置：C:\Users\用户名\.ohpm\.ohpmrc。

   HarmonyOS官方仓库地址：registry=https://ohpm.openharmony.cn/ohpm/。

   支持多个仓库地址，以英文逗号间隔，且优先级大于registry配置，多个仓库地址的优先级按照配置顺序排序。

   registry=https://ohpm.openharmony.cn/ohpm/,https://repo.example.com/ohpm
2. 若无法访问中心仓，需要确认当前网络连接是否正常，保证可以访问公网。
3. 排查网络代理问题，如网络环境需要使用代理，参考[配置OHPM代理。](../harmonyos-guides/ide-environment-config.md#section10372836765)
4. 确认以上配置成功后，正常就可以下载[OpenHarmony三方库中心仓](https://ohpm.openharmony.cn/#/cn/home)中的库，如果仍然下载失败，检查库名和版本号在仓库中是否存在。
5. 如果想要下载的库没有上传到官方中心仓，例如阿里云的mPaas，需要在.ohpmrc中根据group指定组织的仓库地址。

   ```txt
   # 指定仓库地址
   @mpaas:registry=https://mpaas-ohpm.example.com/meta
   ```
6. strict\_ssl默认值为true，即默认开启HTTPS证书校验。如果证书校验导致下载失败，可以在.ohpmrc中配置strict\_ssl=false关闭证书校验。

   ```txt
   strict_ssl=false
   ```

   如果需要开启证书校验，则需要在.ohpmrc中配置有效的证书路径：

   ```txt
   strict_ssl=true
   ca_files=/path/to/cert
   ```

   同时，将用户目录下.npmrc文件中的strict\_ssl也设置为false。

**Q：报错ohpm ERROR: Invalid dependency entry@...\entry -> entry@1.0.0.**

**ohpm ERROR: Found exception: Error: Invalid dependency, reached retry limit or non retryable error encountered.**

**ohpm ERROR: Install failed, detail: Error: Invalid dependency. 如何解决？**

**A**：源码依赖方式存在"依赖名称不能与其所在的模块名称相同"的校验规则，当出现这种依赖时，ohpm在安装时会报ohpm ERROR: Invalid dependency错误。如题中报错，entry模块依赖了entry@1.0.0。

* 该报错可能会发生在远程仓库管理时，在分支代码中该模块错误依赖主干代码中该模块本身的情况。解决方案是找到对应报错的模块，在模块的oh-package.json5的dependencies，devDependencies以及dynamicDependencies中检查是否存在标红报错，并删除这种依赖项。
* 如果该依赖项确实存在，解决方案是修改该模块名称，或者在该模块的oh-package.json5中修改该依赖项名称，并找到该依赖项所在模块，用修改模块名称的方法做出相应修改。
* ohpm缓存的问题导致，执行以下命令：

  ```txt
  ohpm cache clean；
  ohpm clean；
  ```

**Q：报错ohpm ERROR: Run install command failed.**

**Error: 00622008 Forbidden Install Error.**

**Error Message: The "ohpm install " command cannot be executed when the "parameterFile" configuration exists in the project-level oh-package.json5 file. 如何解决？**

**A**：在工程级oh-package.json5文件中配置了parameterFile字段后，不再支持使用ohpm i 命令指定包名安装，应该在parameterFile文件中配置相应依赖，具体参考[parameterFile。](../harmonyos-guides/ide-oh-package-json5.md#section122411462820)

**Q：报错Error: 00604006 Inconsistent Dep Names.**

**Error Message: There are some dependency names that are inconsistent with the actual package names.**

**Original Error: local dependency "har2" found in "D:\XXX\XXX\oh-package.json5" does not match the actual name "har1" of its oh-package.json5. 如何解决？**

**A**：当工程级build-profile.json5文件中的useNormalizedOHMUrl被配置为true时，或当.ohpmrc文件中配置enforce\_dependency\_key=true时，oh-package.json5中依赖的包使用的别名需要和依赖包的oh-package.json5的name保持一致。

**Q：windows系统报错Cannot run program ""C:\DevEco\DevEco Studio\tools\ohpm\bin\ohpm.bat"" (in directory "C:\Users\XXX\DevEcoStudioProjects\MyApplication"): CreateProcess error=5, 拒绝访问。如何解决？**

**A**：原因是系统没有找到执行bat脚本的程序，尝试增加系统环境变量。

变量名：ComSpec;

变量值：%SystemRoot%\system32\cmd.exe;

**Q：报错ENOENT: no such file or directory, realpath 'oh\_modules/@ohos/hypium'，项目依赖@ohos/hypium但未安装。如何解决？**

**A**：处理方式如下：

1. 在DevEco Studio中点击File > Sync and Refresh Project。
2. 或在项目根目录执行ohpm install。
3. 如果仍然失败，检查模块的oh-package.json5中依赖的版本声明是否与当前SDK版本匹配，然后删除oh\_modules目录后重新执行ohpm install。

**Q：三方库已安装到oh\_modules目录中，但导入时提示找不到该库且编译报错，如何处理？**

**A**：可能存在以下两种原因。

原因一：依赖未声明到使用该库的模块级oh-package.json5的dependencies中。打开使用该库的模块目录下的oh-package.json5（通常为entry/oh-package.json5，而非工程根目录的oh-package.json5），检查dependencies中是否包含该依赖声明。若缺少该依赖，在DevEco Studio Terminal中切换到该模块目录执行ohpm install安装依赖，然后执行File > Sync and Refresh Project同步项目索引。若报错仍未消失，重启DevEco Studio。若存在缓存异常，执行ohpm cache clean和ohpm clean清理缓存后重新同步并编译。模块级oh-package.json5正确配置示例：

```json
{
  "name": "entry",
  "version": "1.0.0",
  "dependencies": {
    "@ohos/axios": "^2.2.6"
  }
}
```

原因二：三方库文件缺失。进入oh\_modules目录下对应库的目录，确认存在index.ets或package.json等入口文件。如果文件缺失，删除oh\_modules和node\_modules文件夹后重新执行ohpm install。

**Q：执行ohpm install XXX命令下载库失败。**

```txt
fetch meta info of package '@mpaas/antui' failed - GET https://repo.harmonyos.com/ohpm/@mpaas/antui 404( Not Found )
```

如何解决？

**A**：处理方式如下：

1. 排查.ohpmrc中是否配置了正确的中心仓地址。

   项目级配置文件：/path/to/my/project/.ohpmrc。

   用户级配置文件：

   MacOS默认位置：~/.ohpm/.ohpmrc。

   windows操作系统默认位置：C:\Users\用户名\.ohpm\.ohpmrc。

   仓库配置，支持配置多个地址，使用英文逗号分隔。

   registry=https://ohpm.example.com/ohpm,https://repo.example.com/ohpm
2. 若无法访问中心仓，需要确认当前网络连接是否正常，保证可以访问公网。
3. 排查网络代理问题，如网络环境需要使用代理，ohpm代理信息，在http\_proxy和https\_proxy中，将user、password、proxyserver和port按照实际代理服务器进行修改。示例如下:

   ```txt
   http_proxy=http://用户名:密码@域名或IP:端口
   https_proxy=http://用户名:密码@域名或IP:端口
   ```

   如果password中存在特殊字符，如@、#、\*等符号，可能导致配置不生效，建议将特殊字符替换为ASCII码，并在ASCII码前加百分号%。常用符号替换为ASCII码对照表如下：

   | 特殊符号 | ASCII码 |
   | --- | --- |
   | ! | %21 |
   | @ | %40 |
   | # | %23 |
   | $ | %24 |
   | & | %26 |
   | \* | %2A |
4. 确认以上配置成功后，正常就可以下载[OpenHarmony三方库中心仓](https://ohpm.openharmony.cn/#/cn/home)中的库，但是如果想要下载的库没有上传到官方中心仓，例如阿里云的mPaas，需要在.ohpmrc中根据group指定组织的仓库地址。支持多个仓库地址，以英文逗号间隔，且优先级大于registry配置，多个仓库地址的优先级按照配置顺序排序。

   ```txt
   registry=https://ohpm.example.cn/ohpm,https://repo.example.com/ohpm
   ```

   指定仓库地址

   ```txt
   @mpaas:registry=https://mpaas-ohpm.example.com/meta
   ```
5. ohpm默认忽略SSL证书校验，如果需要开启，则需要在.ohpmrc中配置有效的证书路径，否则也会导致下载失败。

   ```txt
   strict_ssl=true
   ca_files=/path/to/cert
   ```

**Q：执行ohpm install安装依赖成功，但是没看到安装的依赖。**

**A**：注意执行ohpm install的路径，oh-package.json5分为模块级和工程级，需要在执行安装命令的路径下查看oh-package.json5和oh\_modules。

**Q：显示connect ETIMEDOUT连接超时是什么原因？怎么解决？**

**A**：ETIMEDOUT表示客户端在尝试连接远程服务器时，在指定时间内未能建立连接。具体可能原因和解决方法如下，开发者可以按序排查：

1. 代理配置问题：

   代理设置错误或未生效：

   表现：[环境诊断](../harmonyos-guides/ide-environment-config.md#section1912218441119)报错。

   解决方案：[配置Proxy代理](../harmonyos-guides/ide-environment-config.md#section10369436568)，[配置NPM代理](../harmonyos-guides/ide-environment-config.md#section197296441787)，[配置OHPM代理](../harmonyos-guides/ide-environment-config.md#section10372836765)。
2. 网络与连接问题：
   * 网络不通或不稳定：

     表现：ping ohpm.openharmony.cn超时，curl请求失败。

     解决方案：切换网络（如改用手机热点）。
   * 防火墙或安全软件拦截：

     表现：即使网络正常，仍无法连接。

     解决方案：临时关闭防火墙或杀毒软件测试。
3. 服务端与本地环境问题：
   * ohpm服务端暂时不可用：

     表现：https://ohpm.openharmony.cn无法打开，或返回5xx/4xx错误。

     解决方法：建议稍后重试。
   * ohpm本地缓存损坏：

     表现：重复报错，清理后恢复正常。

     解决方法：运行指令：ohpm cache clean。

**Q：使用command line tools 6.X及以上版本从ohpm-repo私仓执行ohpm install下载包时报错response.status = 401, Unauthorized和Error: 00640001 System Error，而使用5.X版本可以正常下载，如何解决？**

**A**：该问题是ohpm-repo私仓后台未开启匿名访问导致。登录ohpm-repo管理后台，进入个人中心>系统设置>系统安全，将"是否支持匿名访问"设为"是"，然后重新执行ohpm install命令验证。如果问题修复，可以将http地址改用https仓库地址。详细配置参考[ohpm系统设置](../doccenter-deveco-studio/ide-ohpm-system-settings.md#section71112584105)。

**Q：DevEco Studio编译有以下报错：**

```txt
ohpm ERROR: Invalid dependency entry@...\entry -> entry@1.0.0.
ohpm ERROR: Found exception: Error: Invalid dependency, reached retry limit or non retryable error encountered.
...
ohpm ERROR: Install failed, detail: Error: Invalid dependency.
```

如何解决？

**A**：源码依赖方式存在“依赖名称不能与其所在的模块名称相同”的校验规则，当出现这种依赖时，ohpm在安装时会报ohpm ERROR: Invalid dependency错误。如题中报错，entry模块依赖了entry@1.0.0。

* 场景一：该报错可能会发生在远程仓库管理时，在分支代码中该模块错误依赖主干代码中该模块本身的情况。解决方案是找到对应报错的模块，在模块的oh-package.json5的dependencies，devDependencies以及dynamicDependencies中检查是否存在标红报错，并删除这种依赖项。
* 场景二：如果该依赖项确实存在，解决方案是修改该模块名称，或者在该模块的oh-package.json5中修改该依赖项名称，并找到该依赖项所在模块，用修改模块名称的方法做出相应修改。
* 场景三：ohpm缓存的问题导致，执行以下命令：

  ```txt
  ohpm cache clean；
  ohpm clean；
  ```

  再同步一下工程(File -> Sync and Refresh Project)，最后编译运行即可。

**Q：DevEco Studio编译时报错，报错信息如下：**

```txt
ohpm ERROR: NOTFOUND package '@ohos/hamock@1.0.1-rc2' not found from all the registries
ohpm ERROR: missing: @ohos/hamock@1.0.1-rc2, required by @
ohpm ERROR: Found exception: Error: FetchPackageInfo: "@ohos/hamock" failed, reached retry limit or non retryable error encountered.
ohpm ERROR: Install failed, detail: Error: FetchPackageInfo: "@ohos/hamock" failed
```

**A**：处理步骤如下：

* 步骤一：修改ohpm代理信息，详情请参考：[配置OHPM代理](../harmonyos-guides/ide-environment-config.md#section10372836765)。
* 步骤二：将工程级目录下的oh-package.json5中的devDependencies中的@ohos/hamock版本修改为"1.0.0"。
* 步骤三：执行Build -> Clean Project操作后，再重新Build。
