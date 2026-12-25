---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-map
title: ArkTS API错误码
breadcrumb: API参考 > 应用服务 > Map Kit（地图服务） > ArkTS API > ArkTS API错误码
category: harmonyos-references
scraped_at: 2026-12-25T08:05:38+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:e908ec246566fd8ead3f69b9e6573ba57f8d89c03e2816eb73a8a338de27e5d4
---

**说明** 

以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码](errorcode-universal.md)。

## 1002600001 系统内部错误

**错误信息**

System internal error.

**错误描述**

当发生系统内部错误时，将返回该错误码。

**可能原因**

其他未知错误。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600002 应用连接地图服务失败

**错误信息**

Failed to connect to the Map Kit server.

**错误描述**

应用连接地图服务失败。

**可能原因**

1. 设备网络存在问题。
2. 使用自动签名时，未连接上地图服务。

**处理步骤**

1. 检查设备网络状态，选择“设置 > 移动网络 > 流量管理 > 应用联网”，点击右上角四个点，在“显示系统程序”中找到“地图服务”，开启应用联网权限。
2. 清除旧证书配置后，重新自动签名，并配置client\_id和证书指纹；从HarmonyOS 5.0.2(14)版本开始，可参考[开发准备](../harmonyos-guides/map-config-agc.md)进行配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/Cq56MA4yTN-IGaC2Ss8VSw/zh-cn_image_0000002840748057.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=C0DACBF362DBFD76038CA06D99B14FCA84C1D3570F6388D5AFBE8DBFF91A7B23)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e7/v3/2IKWORdgSQu53p-lk7Javw/zh-cn_image_0000002840628071.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE23D942348C824CD43D227C341C8CF40E29424F5D36E56DAD35B44D252D85B3)
3. 如未解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600003 应用身份校验失败

**错误信息**

App authentication failed.

**错误描述**

应用身份校验失败。

**可能原因**

1. 项目module.json5文件中配置的client\_id与AGC上不一致。
2. AGC上公钥指纹为空或错误。
3. 设备网络状态差，身份认证超时。
4. 公钥指纹配置后还未生效。
5. 配置profile文件之前，未开通地图服务开关。
6. 配置自动签名时，重复配置导致AGC上调试证书和本地使用证书不匹配。

**处理步骤**

1. 检查module.json5文件中配置的client\_id与AGC上是否一致。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/q-4wlwbvQ6SpvXACUU9NBg/zh-cn_image_0000002812588212.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=C84B9581CC5CD4FF960925D1C5677D5B46F625C349E0DBD42E34542128E92A3A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ea/v3/wiIBXG-oSb-YpDfE7D8yug/zh-cn_image_0000002812748216.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=69421EF6F0184D0A873233D6B6952C29A9485AEA7D71123BEC90483DE4352594)
2. 重新生成公钥指纹（[自动生成签名证书指纹](../app/agc-help-signature-info-0000001628566748.md#section958212134217)/[手动生成签名证书指纹](../app/agc-help-signature-info-0000001628566748.md#section2049119231438)），然后在AGC上[配置公钥指纹](../app/agc-help-cert-fingerprint-0000002278002933.md)。
3. 检查设备网络状态后重新尝试。
4. 将设备的系统时间往后调整1天。
5. 请根据[开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)，先打开地图服务开关，然后重新[申请调试Profile](../app/agc-help-add-debugprofile-0000001914423102.md)，并[手动签名](../harmonyos-guides/ide-signing-manual.md)。
6. 自动签名证书不匹配有两种解决方案：

   方案一：将本地已生成的csr签名，通过AGC重新生成新的调试证书，然后通过新的调试证书选择生成新的指纹证书。

   自动签名默认已生成的csr签名在如下图路径下，马赛克部分为用户名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/OGwMHwAVQNyTpwvXKo0gNg/zh-cn_image_0000002840748059.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=45C34CFA4AC8D7620E5B72A546094004BBD0E36710151AAFC851429B6A46885F)

   在AGC上新增证书，将上述所选csr文件选中并生成新的调试证书。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/r8qz1JnlRWiF7BlqeXcPdA/zh-cn_image_0000002840628073.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=976D450960F059E900B803D96705F1F7B4309257C85C54621C338425FFFC5E42)

   然后添加公钥指纹，选中刚才自己生成调试证书即可。（需注意，配置完成后由于鉴权缓存，可能还是无法马上显示地图，须清除缓存或者将设备的系统时间往后调整1天，才能立刻显示地图。）

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ef/v3/yerq5xczRj6m8p-Wj6lYGg/zh-cn_image_0000002812588214.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=845C0350C6AB9FD0BD581F3F4815A432E51E3DE5AAAE2271B2909BB8D1F6D9D5)

   方案二：将本地配置自动签名证书和AGC上调试证书全部删除，重新生成新的自动签名，调试证书会自动生成，并用新的调试证书生成公钥指纹。

   将build-profile.json5文件下signingConfigs参数删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/01PcwOMaTMqonWA37RY8VQ/zh-cn_image_0000002812748218.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=8F0518B4BC326A1316535417148D1A3905D26AED9065108F930DEB92683676D1)

   将config文件夹下所有内容删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/597K9nj2T-SaPYkm9I2d4w/zh-cn_image_0000002840748061.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=1A3A58D1469225C45023D90A40F94C96552A603E7CF195157CCD7CCBCB9D6562)

   将AGC上自动签名生成的调试证书删除。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8c/v3/y5pakw8SQ5qst6KyrW3How/zh-cn_image_0000002840628075.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=3745A05990AC7D3121B4B51AB286FEB04C3CC8F5EE5C61DD1D983F030333197E)

   将旧证书删除后生成新的自动签名，调试证书会被同步创建，然后用新生成的调试证书生成新的指纹即可。（需注意，配置完成后由于鉴权缓存，可能还是无法马上显示地图，须清除缓存或者将设备的系统时间往后调整1天，才能立刻显示地图。）

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/da/v3/xFOtyly1TFy_PoIxU7NtcQ/zh-cn_image_0000002812588216.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=353457E251D711226DB5E3667AFBF6E1FB9F84A4BEAB7A3958B2C87F480EF33D)
7. 如未解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600004 应用没有开通地图服务权限

**错误信息**

The Map permission is not enabled.

**错误描述**

应用没有开通地图服务权限。

**可能原因**

1. 没有开通地图服务权限。
2. client\_id未配置。

**处理步骤**

1. [开通地图服务](../harmonyos-guides/map-config-agc.md#开通地图服务)。
2. 配置client\_id。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ce/v3/1zB-9L2OSE-gZIbBRemW_Q/zh-cn_image_0000002812748220.png?HW-CC-KV=V1&HW-CC-Date=20261225T000536Z&HW-CC-Expire=31536000000&HW-CC-Sign=5008A0B2C7FBC9F619BA193E75B2E16F0F17AB5978469600F6974DE8B2BE9416)
3. 如未解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600005 网络不可用

**错误信息**

The network is unavailable.

**错误描述**

网络不可用。

**可能原因**

网络不可用。

**处理步骤**

检查网络后尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600006 API调用量超出配额

**错误信息**

The API call times exceed the quota.

**错误描述**

API调用量超出配额。

**可能原因**

API调用量超出配额。

**处理步骤**

请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600007 API的QPS超过配额

**错误信息**

The API QPS exceeds the quota.

**错误描述**

API的QPS超过配额。

**可能原因**

API的QPS超过配额。

**处理步骤**

请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600008 接口已经欠费

**错误信息**

The API is in arrears.

**错误描述**

接口欠费。

**可能原因**

接口欠费。

**处理步骤**

请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600009 API未订购付费套餐

**错误信息**

The API has not subscribed to any pay-as-you-go package.

**错误描述**

API未订购付费套餐。

**可能原因**

未订购付费套餐。

**处理步骤**

请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600010 服务器繁忙，请稍后再试

**错误信息**

The server is busy. Please wait and try again.

**错误描述**

服务器繁忙。

**可能原因**

服务器繁忙。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600011 服务器异常

**错误信息**

Server error.

**错误描述**

当发生系统内部错误时，将返回该错误码。

**可能原因**

1.服务器异常。

2.网络不可用。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600012 国家或地区码异常

**错误信息**

The country code is not supported.

**错误描述**

当传入国家/地区码错误时，将返回该错误码。

**可能原因**

不支持该国家/地区码。

**处理步骤**

更换国家/地区码。

## 1002600013 当前路由地未知，稍后重试

**错误信息**

The current routing location is unknown. Try again later.

**错误描述**

当前路由地未知。

**可能原因**

获取当前设备的路由地失败。

**处理步骤**

1. 检查设备网络是否可用。
2. 尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600014 地图应用启动失败。

**错误信息**

Failed to start the map app.

**错误描述**

地图应用启动失败。

**可能原因**

设备未安装地图应用且拉起应用市场地图下载详情页失败。

**处理步骤**

1. 通过应用市场搜索下载地图应用。
2. 尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600015 热力图ID已存在

**错误信息**

The heatmap ID already exists.

**错误描述**

热力图ID已存在。

**可能原因**

热力图ID已存在。

**处理步骤**

尝试更换ID，如果不能解决可以[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600017 该应用缺少地图信号预测功能的权限

**错误信息**

The app lacks permission for the map signal prediction capability.

**错误描述**

该应用缺少地图信号预测功能的权限。

**可能原因**

该应用缺少地图信号预测功能的权限。

**处理步骤**

尝试[开通信号预测能力](../harmonyos-guides/map-map-signal-line.md#开通信号预测能力)。

## 1002600018 信号路线中的signalId已存在

**错误信息**

signalId in the signal route already exists.

**错误描述**

信号路线中的signalId已存在。

**可能原因**

信号路线中的signalId已存在。

**处理步骤**

更改signalId，如果不能解决可以[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600019 路线长度超过最大限制200公里

**错误信息**

The route length exceeds the maximum limit of 200 km.

**错误描述**

路线长度超过最大限制200公里。

**可能原因**

路线长度超过最大限制200公里。

**处理步骤**

减少路线长度，如果不能解决可以[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600020 无效的运营商

**错误信息**

Invalid carrier.

**错误描述**

无效的运营商。

**可能原因**

未插SIM卡。

**处理步骤**

检查SIM卡是否正常，如果不能解决可以[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002600021 路由信号不可预测

**错误信息**

The route signal is unpredictable.

**错误描述**

路由信号不可预测。

**可能原因**

传入的经纬度无法预测出路线结果。

**处理步骤**

建议检查传入的经纬度数据，然后重新调用[信号路线](map-map-mapcomponentcontroller.md#addsignalline)接口。

## 1002600999 未知错误

**错误信息**

Unknown error.

**错误描述**

当发生系统内部错误时，将返回该错误码。

**可能原因**

其他未知错误。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002601001 要操作的对象已经不存在

**错误信息**

The object to be operated does not exist.

**错误描述**

操作的对象不存在。

**可能原因**

操作的对象不存在。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002601002 自定义地图样式文件不存在

**错误信息**

The custom map style file does not exist.

**错误描述**

自定义地图样式文件不存在。

**可能原因**

1.自定义地图样式文件不存在。

2.设备网络不可用。

**处理步骤**

1.在[Petal Maps Studio](https://developer.petalmaps.com/console/studio/)网站检查样式id是否存在。

2.检查设备网络是否可用。

3.尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002601004 样式内容格式不正确

**错误信息**

The style content format is incorrect.

**错误描述**

样式内容格式不正确。

**可能原因**

样式内容格式不正确。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002601005 生成自定义组件图标失败

**错误信息**

Failed to generate the icon of the custom component.

**错误描述**

生成自定义组件图标失败。

**可能原因**

生成自定义组件图标失败。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002602001 起终点无归属国家，或服务错误

**错误信息**

The start and end points do not have home countries, or a service error occurred.

**错误描述**

起终点无归属国家，或服务错误。

**可能原因**

参数错误。

**处理步骤**

请检查起终点后尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。

## 1002602002 不支持跨区进行路径规划

**错误信息**

Cross-region route planning is not supported.

**错误描述**

不支持跨区进行路径规划。

**可能原因**

参数错误。

**处理步骤**

检查入参是否涉及跨区。

## 1002602003 起始点或结束点超过100个

**错误信息**

The number of start points or end points exceed 100.

**错误描述**

起始点或结束点超过100个。

**可能原因**

参数错误。

**处理步骤**

检查入参，起点或终点个数是否超限。

## 1002602004 两点直线距离超过限制的距离

**错误信息**

The linear distance between the start point and end point exceeds the upper limit.

**错误描述**

两点直线距离超过限制的距离。

**可能原因**

参数错误。

**处理步骤**

检查入参，两点直线距离是否超过接口限制的距离。

## 1002602005 起点/终点/途经点不支持导航

**错误信息**

The start point, end point, or waypoint does not support navigation.

**错误描述**

起点/终点/途经点不支持导航。

**可能原因**

参数错误。

**处理步骤**

检查入参。

## 1002602006 请求点位映射到道路同一点上

**错误信息**

The request point is mapped to the same point on the road.

**错误描述**

请求点位映射到道路同一点上。

**可能原因**

参数错误。

**处理步骤**

检查入参。

## 1002603001 空结果

**错误信息**

Zero result.

**错误描述**

空结果。

**可能原因**

参数错误。

**处理步骤**

检查入参。

## 1022100001 要操作的地图控制器不存在

**错误信息**

The map controller to be operated does not exist.

**错误描述**

要操作的地图控制器不存在。

**可能原因**

要操作的地图控制器不存在。

**处理步骤**

尝试重试操作或请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题。
