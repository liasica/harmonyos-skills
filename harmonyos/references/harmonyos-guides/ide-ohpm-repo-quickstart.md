---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-ohpm-repo-quickstart
title: 快速开始
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > ohpm-repo私仓搭建工具 > 快速开始
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:04+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:4362c2db13f98ba45a529366d513fe391ad6531075f2e8d1a62bd6ff20b6798e
---

**说明** 

ohpm-repo私仓不允许在Linux或macOS系统中使用root用户启动，请使用普通用户安装运行。

## 如何安装

1. ohpm-repo依赖于Node运行，请提前安装Node.js，并完成环境变量的配置。具体安装请参考[Node.js官方网站](https://nodejs.org/download/release/latest/)。

   **说明** 

   ohpm-repo和Node.js的配套版本如下：

   1. ohpm-repo 5.4.4之后版本，推荐使用Node.js 24.x版本。
   2. ohpm-repo 5.4.4及之前版本，当数据存储类型为mysql且文件存储类型为sftp模式时，支持Node.js版本范围为[18.x,22.x]。
2. 下载ohpm-repo私仓工具包。请在[下载中心](https://developer.huawei.com/consumer/cn/download/ohpm-repo)获取最新的ohpm-repo，并根据下载中心页面**工具完整性**指导进行完整性校验。
3. 解压ohpm-repo私仓工具包。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2f/v3/B0kKDi9QSSmfyKOmzjdaIw/zh-cn_image_0000002821823405.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=9F0F023DA64911B9FAC378745D07F9A177AACCC1DA8D4B812DF15ABE85CC63DD)
4. 请将ohpm-repo工具包解压目录中bin目录的路径配置到[系统环境变量](ide-ohpm-repo-faq.md#section1270373714319)path中，执行如下查询命令:

   ```screen
   ohpm-repo -v
   ```

   终端输出版本号（如：2.0.0），则表示安装包解压无问题。如有报错，请参考[常见问题FAQ](ide-ohpm-repo-faq.md)解决。

   **注意** 

   针对Linux和Mac系统，建议使用bash或zsh作为命令行界面。如果使用其他类型shell，写入ohpm-repo部署根目录[deploy\_root](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_deploy_root)的环境变量时，默认写入.bashrc文件中。
5. 在启动ohpm-repo前，需要先按照如下方式完成配置修改：进入ohpm-repo解压目录的conf目录内，打开config.yaml[配置文件](ide-ohpm-repo-configuration.md)。

   **说明** 

   **ohpm-repo成功启动后修改配置文件方法**：

   * 首次启动ohpm-repo时执行**install**命令已指定配置文件：找到指定的配置文件进行文件内容修改，然后重新执行install指定修改后的配置文件，再执行start启动ohpm-repo。
   * 首次启动ohpm-repo时执行**install**命令未指定配置文件：默认使用ohpm-repo压缩包解压路径下conf目录中的配置文件，修改该文件内容，然后重新执行install和start操作。
6. 检查[listen](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_listen)配置，默认配置为localhost:8088，表示仅支持监听本机地址；如果希望其他机器通过ip/域名访问，则建议修改listen配置为ohpm-repo部署机器的ip：

   ```yaml
   listen: <部署ohpm-repo机器的ip>:8088
   ```
7. 检查[deploy\_root](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_deploy_root)配置：如果不配置，会存储在默认地址中。该路径不允许配置为ohpm-repo解压根目录。
8. 检查[db](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_db)和[store](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_store)配置，db是元数据存储的配置项，store是文件存储的配置项。db支持fileDB本地存储和mysql数据库存储，store支持file storage本地存储，sftp storage存储和custom storage自定义插件存储。db和store不能随意搭配，需要符合表1的匹配规范。配置文件默认db使用fileDB本地存储，store使用file storage本地存储。

   **表1** db配置项与store配置项的搭配选择

   | db：元数据存储 | 与db所适配的store类型 |
   | --- | --- |
   | fileDB | file storage |
   | mysql | file storage，sftp storage， custom storage |
9. 检查是否配置了[store.config.server](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_store)，用于指定ohpm-repo仓库内容的下载地址、不配置取默认值，详情见：[server: 仓库内容的下载地址](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_li922300957171146)。如果[listen](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_listen)的host为0.0.0.0，且本机存在多个网络接口，那么该值必须配置，建议手动修改host为本机指定的ip/域名，例如listen为0.0.0.0:8088，故server需配置为http://<指定部署机器的ip/域名>:8088。

   **说明** 

   * 如果为ohpm-repo服务配置了反向代理服务器，则该地址需要填写为反向代理服务器的地址。
   * 如果ohpm-repo以多实例方式启动，必须配置反向代理服务器，多个实例之间需要统一的下载地址。
   * config.yaml中各项配置的详细描述请见：[配置文件](ide-ohpm-repo-configuration.md)。
10. 进入ohpm-repo工具包解压目录中的bin目录下，执行安装命令:

    ```screen
    ohpm-repo install
    ```

    结果实例：

    ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/JQSUGjG4TvuuiCX0ifI9EA/zh-cn_image_0000002821743409.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=651FA1B088A6B7D8C96C5B7519207B6ADCB594329F0ABFD5DF5D81AD770B4A7A "点击放大")
11. 安装成功后，**必须**根据给出的提示信息刷新部署目录的环境变量，针对Windows系统和Linux/Mac系统，有不同处理方式：
    * Windows系统：关闭当前窗口，重新开启一个窗口。
    * Linux/Mac系统：在命令行中执行刷新命令：当shell为bash时执行*source ~/.bashrc*或者.*~/.bashrc*；当shell为zsh时执行*source ~/.zshrc*或者. *~/.zshrc*。

## 如何启动

ohpm-repo安装成功后，进入ohpm-repo工具包解压目录下的bin目录下，执行如下命令，启动ohpm-repo：

```screen
ohpm-repo start
```

启动成功，将会出现以下日志信息：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5e/v3/JxGraSM6T8a9Mj4ZqZ2lOw/zh-cn_image_0000002821743389.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=FBC13A7E369F1D964DE487DF47FDDEFBD6D9244974F6C719B3796E8368CDBDBB "点击放大")

**说明** 

ohpm-repo首次启动时，默认创建一个管理员账号，账号名称：***admin***，密码：***12345Qq!***。该账号在首次登录时，需要修改其密码，请修改密码后，重新登录该账号。

## 从ohpm-repo获取三方库

可以为所有项目配置该私有仓，例如执行以下命令：

```screen
ohpm config set registry <配置的ohpm-repo私仓服务地址>/repos/ohpm
ohpm install
```

或者在命令行中配置参数--registry使用，例如以下命令：

```screen
ohpm install @ohos/lottie --registry <配置的ohpm-repo私仓服务地址>/repos/ohpm
```

**说明** 

<配置的ohpm-repo私仓服务地址>：配置文件中[store.config.server](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_store)的地址信息，例如：*[store.config.server](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_store):为http://127.0.0.1:8088*，故registry为：*http://127.0.0.1:8088/repos/ohpm。*如果[store.config.server](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_store)没有配置，取默认值。

## 将三方库发布到ohpm-repo

三方库包含静态共享包HAR和动态共享包HSP，可以通过ohpm命令行工具和使用Web页面两种方式发布。

**说明** 

从ohpm命令行工具1.3.0版本和ohpm-repo私仓1.1.0版本开始，支持动态共享包HSP包以.tgz文件形式发布到ohpm-repo，之前版本仅支持发布以.har文件形式的静态共享包。

### 使用命令行工具发布

1. 利用工具ssh-keygen生成公、私钥，可执行以下命令：

   ```screen
   ssh-keygen -m PEM -t RSA -b 4096 -f <your_key_path>
   ```

   **说明** 

   * <your\_key\_path>：配置公钥和私钥的名称和存放路径，仅包含名称时，以当前命令行工作路径为存储目录。
   * ohpm包管理器只支持加密密钥认证，请在生成公私钥时输入密码。

   示例：

   ```screen
   ssh-keygen -m PEM -t RSA -b 4096 -f D:\path\my_key_path
   ```

   **说明** 

   公钥和私钥存储在D盘的path目录下，公钥和私钥名称分别为my\_key\_path.pub和my\_key\_path。

2. 登录ohpm-repo私仓管理地址，单击主页右上角的个人中心 > 认证管理，新增公钥，将公钥文件（<your\_key\_path>.pub）的内容粘贴到公钥输入框中。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d4/v3/QTGA3l4CS1SxdNsWccBv7A/zh-cn_image_0000002821743393.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=4FF5A0854645AADC1912913A61D6F3273803FDD02A642D13EA0B3773A03C9EB0 "点击放大")

3. 打开命令行工具，执行如下命令设置私钥路径。

   ```screen
   ohpm config set key_path <your_key_path>
   ```

4. 登录ohpm-repo私仓管理地址，单击主页右上角的个人中心，复制发布码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/HbBsIRgyT12sGI7mg0a-wg/zh-cn_image_0000002792863498.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A820C236DCA45CA6BD853FD31969E3022B77FD6E789E33147CBA4284DED5AE68 "点击放大")

5. 将发布码配置到.ohpmrc文件中，可执行如下命令：

   ```screen
   ohpm config set publish_id <your_publish_id>
   ```

6. 三方库包含静态共享包HAR包和动态共享包HSP包，发布方式存在不同。
   * 静态共享包HAR包

     执行 ''ohpm publish <HAR包路径>'' 命令发布HAR包，<HAR包路径> 指向的文件后缀需为.har文件的具体路径。例如执行以下命令：

     ```screen
     ohpm config set publish_registry <ohpm-repo私仓管理地址>/repos/ohpm
     ohpm publish demo.har
     ```

     或在命令行中配置参数--publish\_registry使用，例如以下命令：

     ```screen
     ohpm publish demo.har --publish_registry <ohpm-repo私仓管理地址>/repos/ohpm
     ```
   * 动态共享包HSP包

     动态共享包HSP包不能直接发布在ohpm-repo内，需要先转换为.tgz包，转换方法见：[编译HSP模块](ide-hsp.md#section1833373964217)。TGZ包的发布流程同HAR一致。

     执行 ''ohpm publish <TGZ包路径>'' 命令发布TGZ包，< TGZ 包路径> 指向的文件后缀需为.tgz文件的具体路径。例如执行以下命令：

     ```screen
     ohpm config set publish_registry <ohpm-repo私仓管理地址>/repos/ohpm
     ohpm publish demo.tgz
     ```

     或在命令行中配置参数--publish\_registry使用，例如以下命令：

     ```screen
     ohpm publish demo.tgz --publish_registry <ohpm-repo私仓管理地址>/repos/ohpm
     ```

   **说明** 

   * 开发HAR包和HSP包，HSP生成.tgz包和.tgz格式共享包转换为.har格式等更详细内容请参考：[开发及引用共享包](ide-creating-har-api9.md)。
   * 发布时ohpm-repo私仓管理地址填写规则如下：
     + listen的host不为0.0.0.0时， 管理地址使用[listen](ide-ohpm-repo-configuration.md#zh-cn_topic_0000001745376470_listen)的完整格式，例如：当listen：localhost:8088，此处ohpm-repo私仓管理地址应填写：http://localhost:8088。
     + listen的host为0.0.0.0时，host需更改为ohpm-repo私仓部署机器的ip/域名，例如：当listen：0.0.0.0:8088，此处ohpm-repo私仓管理地址应填写：http://<ohpm-repo私仓部署机器的ip/域名>:8088。

### 使用Web页面发布

在Web页面用管理员账号登录ohpm-repo私仓管理地址，在个人中心 > 仓库管理中，点击管理三方包 > 上传三方包，包的后缀名必须为.har或者.tgz。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/42/v3/paUi95c5Q--gN_sC5WrKtQ/zh-cn_image_0000002792863484.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B9A0322E89A78DD33BF082C0B5531F1F0A84D20492F289CDFF9BB0534720CE6 "点击放大")

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ac/v3/TPQCv30vQ6WI9nrM4Nkh4Q/zh-cn_image_0000002821823409.png?HW-CC-KV=V1&HW-CC-Date=20261201T092104Z&HW-CC-Expire=31536000000&HW-CC-Sign=A5531AF54C72CDDE0FFDDB08F44BF28B6C3CC7EAB4C636B736B7976F3E44D489 "点击放大")
