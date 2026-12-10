---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/agc-harmonyos-clouddev-dataentry
title: 添加数据条目
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 开发环境搭建 > 工程创建 > 模块管理 > 端云一体化开发 > 开发端云工程 > 开发云侧工程 > 开发云数据库 > 添加数据条目
category: harmonyos-guides
scraped_at: 2026-12-10T16:47:38+08:00
doc_updated_at: 2026-10-10
content_hash: sha256:1a33e7118ee2ddaf6bda3ea9684cc0c3228af42943bd1fd6044a29fb3a8610e7
---

创建完对象类型后，您可在对象类型内添加数据条目（DataEntry），并配置数据所在的存储区。

支持手动创建和自动生成数据条目文件。

## 手动创建数据条目文件

1. 右击“clouddb/dataentry”目录，选择“New > Cloud DB Data Entry”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f2/v3/CPweyRzaSkOEKN_9vx1lrA/zh-cn_image_0000002416495669.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=AF9310BE1EDCF1CFE52CDC47D092A270613ACA85DC008C9411CB25F57CE746DD)

2. 在“Associated Cloud DB Object Type”栏选择需添加数据条目的对象类型，在“Enter Cloud DB Data Entry Name”栏定义数据条目文件名，完成后点击“OK”。

   例如，选择刚刚创建的对象类型“objecttype1”，数据条目文件取默认名“d\_objecttype1”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/23/v3/tKsdVVkRStOAVrZ7BRCiug/zh-cn_image_0000002214858965.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=CFBD1B569CB3D63DA2D0DDFDE36458E260DE06CE7B35BD20A34E8458625A7574)

   如下图，“clouddb/dataentry”目录下生成并打开新建的数据条目JSON文件“d\_objecttype1”，该文件中已为您预置好所属对象类型名称（“objecttype1”）与对象类型的字段名（“id”、“bookName”、“author”、“price”、“publishTime”、“shadowFlag”）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/57/v3/0Kpb1Y9URbucv8dhldsm7g/zh-cn_image_0000002214858961.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=1AEFB04B8F54B7FA1267CE0BC171212D364743ECD180C875E9DBAA1C9EDCB67F)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/nltcHpovT7CA8a5QdbXhcA/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=355004E3BFE0B5E99DE21C95D52D333E3C61360B6DDEF80CE19D5626EA0E9E89)

## 自动生成数据条目文件

1. 右击对象类型JSON文件，选择“Generate Data Entry”。

   依旧以对象类型“objecttype1”为例，其包含了“id”、“bookName”、“author”、“price”、“publishTime”、“shadowFlag”六个字段。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/43/v3/aij-Pb5SSZCuXeJ-_ZJ5hA/zh-cn_image_0000002485251140.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=936D779D5EAA749DE529BF3B5373CED7A230DFED64B6F679B641965D91880758)

2. 在弹出的“New Cloud DB Data Entry”框内，为即将生成的数据条目文件定义名称。此处取默认值“d\_objecttype1”为例。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/jNUJtIvfTKamqusiFP2Quw/zh-cn_image_0000002179498336.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE45DA917A304C52551D254A6B137B9CB3D4A718F6F21A96F9A6671D475ECC9C)

   如下图，“clouddb/dataentry”目录下自动为对象类型“objecttype1”生成数据条目文件“d\_objecttype1”，该文件中已为您预置好所属对象类型名称（“objecttype1”）与对象类型的字段名（“id”、“bookName”、“author”、“price”、“publishTime”、“shadowFlag”）。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/RWDhaDfdRLq1k-1UnJH1Dg/zh-cn_image_0000002179338636.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE84B33A8065B9EE454AB338CABB51A60A0D5BF7D7B5137A6A54E0E81DDCC05F)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/d/v3/uKw1LRcNTdSFw5NcQBeIPQ/zh-cn_image_0000002179338640.png?HW-CC-KV=V1&HW-CC-Date=20261210T084737Z&HW-CC-Expire=31536000000&HW-CC-Sign=80BCB020C2C00F69AEE1FB8F4DA4D289AD094D2027A626A1BD18760F11419840)
