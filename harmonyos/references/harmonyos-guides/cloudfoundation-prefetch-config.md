---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/cloudfoundation-prefetch-config
title: 配置预加载
breadcrumb: 指南 > 应用服务 > Cloud Foundation Kit（云开发服务） > 预加载 > 配置预加载
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:06+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:24a2841806e0e5582c80ee74d64d629555360458f3153e1099969532da6a457e
---

安装预加载、周期性预加载和跳链安装预加载需分别进行配置，且三者均可通过云函数和开发者服务器（即HTTPS请求）两种数据来源方式来实现。

对于不同类型的开发者，支持的数据来源方式有所不同：

* 个人开发者：数据来源默认选择云函数，且仅支持通过云函数来实现预加载。需要开通云函数服务并创建函数才可以配置。
* 非个人开发者：数据来源支持云函数和开发者服务器两种。可根据实际需要进行选择。

下文介绍如何配置两种数据来源方式的预加载实现。

## 数据来源为云函数

### 前提条件

* 已[开通预加载服务](cloudfoundation-enable-prefetch.md)。
* 已[创建函数](cloudfoundation-create-and-config-function.md)。

### 绑定云函数

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中选择需要配置预加载的HarmonyOS应用/元服务。
3. 在左侧导航栏选择“开放能力配置 > 预加载”，进入预加载页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/5rmYb1tPShO1LwPvcztN-w/zh-cn_image_0000002806146302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=C569D316E49EAA5B47F5D1527DCDB6D8E6923A54CB72B3EBF0774F0FE4E70F9A)
4. 根据实际需要，在“周期性预加载”、“安装预加载”或者“跳链安装预加载”区域，“数据来源”选择“云函数”，然后点击“函数名称”后的“修改”。

   **说明** 

   * 跳链安装预加载仅支持在HarmonyOS应用中调用。
   * 由于跳链安装预加载功能需要使用App Linking Kit提供的延迟链接能力，因此在配置跳链安装预加载之前，请务必先完成延迟链接的开发。具体请参见[通过延迟链接跳转至应用详情页](applinking-deferredlink.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/ysPZ9UkiQNyiynUtQYwBVA/zh-cn_image_0000002834386061.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D2A204436E17DC9C1A8D6C20A71DAB7B9C88650ABE3559A1BDB19F5311BCF9A)
5. 以“周期性预加载”为例，在“函数名称”下拉框选择实现周期性预加载的函数名称。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/72/v3/yUjALQ8SQ3mAoEmdO8VsKA/zh-cn_image_0000002805986374.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=775E8F672E131855F3D161D41EEA1A02E5FA9AD65A6919B4C182FAB9F344276A)
6. 点击“保存”完成周期性预加载配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/dhBtpbm4RX6jfAUlkX75rw/zh-cn_image_0000002834466055.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=E7A56F954E325FF17B4031C591648E4B5381E12C25AEBC91D14136A4EED6E046)
7. 若配置“安装预加载”或“跳链安装预加载”，重复步骤4-6即可。
8. （可选）若后续需要修改绑定的云函数，只需点击“函数名称”后的“修改”进行更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/zdL9C6Q5R0Ct8UkwFw7LkQ/zh-cn_image_0000002806146304.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=4AD2CC3963A468073C4E0FD2F5741BE3AED154840A5D9F35AAC438013F075F77)

## 数据来源为开发者服务器

### 前提条件

已[开通预加载服务](cloudfoundation-enable-prefetch.md)。

### 配置服务器地址

1. 登录[HarmonyOS 开发者中心](https://developer.huawei.com/consumer/cn/hdc-console#/)，进入“应用管理”页面。
2. 在左上角的应用列表中选择需要配置预加载的HarmonyOS应用/元服务。
3. 在左侧导航栏选择“开放能力配置 > 预加载”，进入预加载页面。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/VHu3Sl-NQkqzJc1NmmF2nQ/zh-cn_image_0000002806146302.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=4F6EDECCA658C1E22331A3E9975C8B67EA1F6C6CA2D00C17FD40F71EF7D74566)
4. 根据实际需要，在“周期性预加载”、“安装预加载”或者“跳链安装预加载”区域，“数据来源”选择“开发者服务器”。

   **说明** 

   * 跳链安装预加载仅支持在HarmonyOS应用中调用。
   * 由于跳链安装预加载功能需要使用App Linking Kit提供的延迟链接能力，因此在配置跳链安装预加载之前，请务必先完成延迟链接的开发。具体请参见[通过延迟链接跳转至应用详情页](applinking-deferredlink.md)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/vpei-6MHQAuERTm1ZmlW2g/zh-cn_image_0000002834386063.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=79296E5B19A01B1A811F8D2F6DAD76332DE42907DF18C1A054E3CD837577B943)
5. 点击“下载地址”后的“修改”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/9T8iUKNBTWCQVgaBAW8wNw/zh-cn_image_0000002805986376.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FC5F6DF04D3D4C019285983EF675937233C1D425A6C40F8411E74004F6BF430)
6. 以“周期性预加载”为例，“下载地址”以“https://”开头，输入框中输入服务器地址，配置完成后点击“保存”。

   需要注意以下几点：

   * 仅支持填写一个服务器地址，需包含预加载资源接口路径，如图中示例：prefetchData。
   * 域名：须填写完整的域名。例如www.example.com，不可写为example.com。
   * IP地址：须填写准确的IP地址，确保没有输入错误。
   * 端口号：如果要指定端口号，可在服务器地址后面以冒号分隔，例如https://www.example.com:443。HTTPS协议的默认端口号（443）可以省略。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/fcmab05HQV-V8eo6XtbwuA/zh-cn_image_0000002834466057.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=6A1646FD9F653598719715BA9092EAE5DEDEEA8627014311BEA84DDC43663BA0)

   后续HarmonyOS 开发者中心会周期性地向该处配置的开发者服务器（即下载地址）发起一个HTTP GET请求，其中包含的query参数请参考[开发者服务器接口规范](cloudfoundation-prefetch-cloud-interdev.md#开发者服务器接口规范)，获取到数据后会将整个HTTP body缓存在本地。

   **说明** 

   * 开发者服务器接口返回的数据内容需仅包含文本、图片、视频、音频等供页面展示的静态资源，不支持包含代码、脚本等动态数据。
   * 开发者服务器接口返回的数据类型为其自定义格式的JSON或字符串数据，大小需限定在3MB以内。
7. 若配置“安装预加载”，重复步骤4-6即可。
8. （可选）若后续需要修改下载地址，只需点击“下载地址”后的“修改”进行更新。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/VayYdVNMSS-fx9lThqjCEQ/zh-cn_image_0000002806146306.png?HW-CC-KV=V1&HW-CC-Date=20261215T145806Z&HW-CC-Expire=31536000000&HW-CC-Sign=66B6C7678C9912FA9D5F77E09F466BCE4DC79A1EEF66A0A786682C89CF38EB47)
