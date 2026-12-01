---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-dataentry
title: 添加数据条目
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云数据库 > 添加数据条目
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:07+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:1f8260202497dd08350658df4a2e8d9b65637dd77dfefe6aa17050b8b96f8c8b
---

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击“clouddb/dataentry”目录，选择“New > Cloud DB Data Entry”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/3CkVHtFkT4WFh4Vu7E-daQ/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=F11B73550D6AFCB1795DD9AEBB9FBA8A0E9797A4732B1DC15E90CAA898DF9FCE)

2. 在“Associated Cloud DB Object Type”栏选择需添加数据条目的对象类型，在“Enter Cloud DB Data Entry Name”栏定义数据条目文件名，完成后点击“OK”。

   例如，选择刚刚创建的对象类型“objecttype1”，数据条目文件取默认名“d\_objecttype1”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/MODRWE4uTfSYq4WjQS-8gQ/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FA3C703CE5AAA33CFE28D1781F2ADC6CA8D3EF1664800CC630A47A33F2E7340)

   如下图，“clouddb/dataentry”目录下生成并打开新建的数据条目JSON文件“d\_objecttype1”，该文件中已为您预置好所属对象类型名称（“objecttype1”）与对象类型的字段名（“id”、“bookName”、“author”、“price”、“publishTime”、“shadowFlag”）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fc/v3/ijMrL4QwSf-l-_skg0vFDw/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=74C902BC5215CA6EECE80E76A3739FDAAEF18793F47FFD5737A73EAA558B14D4)
3. 配置存储区和字段的值（即数据）。
   * “cloudDBZoneName”：配置存储区名称。上图示例中的“default”表示添加数据条目至default存储区。支持修改，如下图“cloudDBZoneName1”。另外，在使用API访问云数据库编码时需要引用该字段。
   * “objects”：配置当前对象类型中所有字段的值，即写入数据。一个对象（object）即为一条数据，您可以通过新建一个对象（object）来为字段赋新值，也可以修改某个对象（object）下字段的值（主键或加密字段的值不支持修改）。如下图，写入了两条数据。

     **说明** 

     + 如果字段的数据类型为“String”，字段值最大长度为200个字符。
     + 如果字段的数据类型为“Text”，字段值最大长度为100000000个字符。

     | 字段 | 数据条目1 | 数据条目2 |
     | --- | --- | --- |
     | author | Nancy | Peter |
     | shadowFlag | true | false |
     | bookName | My Favorite Book | Your First English Book |
     | id | 10 | 20 |
     | price | 10.5 | 20.5 |
     | publishTime | 19961007 | 19961007 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/HphLKG7YRWiHNriuegGYsQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=67D1692B37C8B42A165F3F19883788FEE373168ADAD1D6A50EB32D573B57379B)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择“Generate Data Entry”。

   依旧以对象类型“objecttype1”为例，其包含了“id”、“bookName”、“author”、“price”、“publishTime”、“shadowFlag”六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d7/v3/LSXAe0fvQKSkQTtVY7nrdw/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=843F802282A2C25A2DDD5627A957752EF1AB1428A50D26D7674940C03A303EB3)

2. 在弹出的“New Cloud DB Data Entry”框内，为即将生成的数据条目文件定义名称。此处取默认值“d\_objecttype1”为例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/1K-yGst0SwCa5PCWJ0woUw/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=E93C6F4F44B7DDA66DF282D76702D10651D0355A836F1253FD9679AE2006384B)

   如下图，“clouddb/dataentry”目录下自动为对象类型“objecttype1”生成数据条目文件“d\_objecttype1”，该文件中已为您预置好所属对象类型名称（“objecttype1”）与对象类型的字段名（“id”、“bookName”、“author”、“price”、“publishTime”、“shadowFlag”）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/3S3_0qK4RAmH-2-xrqfj0Q/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=CBEA4F3E311E2902C4DEC14D5A11C78EF96195AAA7FDBC861B4ADD3AD76B713F)
3. 配置存储区和字段的值（即数据）。
   * “cloudDBZoneName”：配置存储区名称。上图示例中的“default”表示添加数据条目至default存储区。支持修改，如下图“cloudDBZoneName1”。另外，在使用API访问云数据库编码时需要引用该字段。
   * “objects”：配置当前对象类型中所有字段的值，即写入数据。一个对象（object）即为一条数据，您可以通过新建一个对象（object）来为字段赋新值，也可以修改某个对象（object）下字段的值（主键或加密字段的值不支持修改）。如下图，写入了两条数据。

     **说明** 

     + 如果字段的数据类型为“String”，字段值最大长度为200个字符。
     + 如果字段的数据类型为“Text”，字段值最大长度为100000000个字符。

     | 字段 | 数据条目1 | 数据条目2 |
     | --- | --- | --- |
     | author | Nancy | Peter |
     | shadowFlag | true | false |
     | bookName | My Favorite Book | Your First English Book |
     | id | 10 | 20 |
     | price | 10.5 | 20.5 |
     | publishTime | 19961007 | 19961007 |

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/46/v3/GBRD_QUzRg6I64d6GMkRTQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261201T092106Z&HW-CC-Expire=31536000000&HW-CC-Sign=B28487194BDA4FBE4C05177A763953906C353EBA932CB8DC789C7585B8CF11FF)
