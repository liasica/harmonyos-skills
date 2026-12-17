---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-screen-recording
title: 录屏
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 录屏
category: harmonyos-guides
scraped_at: 2026-12-18T07:27:33+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:5f90c0fc890254cbb5a7345bccedf095950fb6ffd344d5c7fd1c2df997ba41d9
---

在应用开发过程中，可以使用录屏功能录制应用的运行状态，并通过录屏文件向他人展示正在开发的应用的各种功能效果。

## 使用约束

* 如果设置了锁屏密码，录屏开始前请解锁设备屏幕，并且录屏时需要保持设备的屏幕解锁状态，锁屏会导致录屏应用无法正常拉起或退出。
* 穿戴设备、模拟器不支持录屏。

## 通过DevEco Studio录屏

1. 连接真机设备，并在其中运行应用。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/mSslq31aTNy7P83XrvljAA/zh-cn_image_0000002821743803.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8E7B8CF634C33BA1F08ADBB708FB02274201B6C6A29C6DEC314ED4DF4992922 "单击放大")，即可开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/d4RqPww8TEq31a7Qh6PWbA/zh-cn_image_0000002793023860.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=68A8D519C2FE6A8DDF031EDC9BE6C3A9E198A46C8F5467E282100FF17581D90F)
4. 录屏时，需要先选择录屏文件的保存路径，开发者可使用默认路径或[设置自定义路径](ide-screen-recording.md#section89111791511)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/TZK8dKILRPWhuRCavrTrKw/zh-cn_image_0000002821823811.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=9376F38D30B20B3F1FFA84E00A50651AC28E54C9E2C70D05A3165A362B2C208A)
5. 路径选择完毕后，点击**Start Recording**开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/XRtaUs3mQ521caTQfj24Xg/zh-cn_image_0000002821823813.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C6D9148DF8BCE23FB48CF615A2805B4C1E5195585BF080164F15CFCE51405BD0 "单击放大")
6. 录制完操作流程之后，点击**Stop Recording**结束录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/64/v3/Hn_6WQhMRzyJz5NtCgaw3g/zh-cn_image_0000002821743807.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BD9650CCC2BD890BC71223244A8CC01E63AC684EE9E1226CF7748CC046AE05D "单击放大")
7. 结束录屏后，录屏文件将会保存到之前选择的路径下，可以选择调用系统播放器播放视频文件或打开文件所在的文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/r3hjT1VpQFSDBwD0BZs9wg/zh-cn_image_0000002792863900.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=B24BB0D58BFD39720DBD2C1995824E52A6E6505CB259D1A90ECA99567DF4ABF8 "单击放大")

## 设置录屏自定义路径

1. 点击DevEco Studio底部**Log**页签，选择**HiLog >** **Settings** **>** **Record Screen**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/jE69PRaMRQq74QZz8ehtvw/zh-cn_image_0000002793023866.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=F48A9C6CD189A4D10CF13B02399137230352132A8D2109C9C1699C0700FB0029)
2. 在弹出的界面选择自定义路径，当设置好路径并勾选“Use the selected path and auto-generated file name as defaults and don't ask again”选项后，录屏时将自动使用此时设置的路径以及以录屏时的时间戳构造的文件名作为录屏文件的保存地址及文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/3b/v3/XfodYQMETUKeXUEDXQVmPQ/zh-cn_image_0000002821823817.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=DE218DCC48A3F0FFADB547CF31779E58C8834568FACEADFB4646F84C6855019C)

## 通过命令行方式录屏

hdc是可以用于调试的命令行工具，通过该工具可以实现录屏功能。更多关于命令行工具hdc的说明请参见[hdc工具使用指导](hdc.md)。

1. 启动录屏。

   ```bash
   hdc shell aa start -b com.huawei.hmos.screenrecorder -a com.huawei.hmos.screenrecorder.ServiceExtAbility --ps "CustomizedFileName" "test.mp4"   // 指定录屏文件名称为test.mp4
   ```
2. 停止录屏。

   ```bash
   hdc shell aa start -b com.huawei.hmos.screenrecorder -a com.huawei.hmos.screenrecorder.ServiceExtAbility
   ```
3. 获取录屏文件位置，记录为{RecordFile}。

   ```bash
   hdc shell mediatool query test.mp4 -u
   ```

   * 如果查询的结果中包含uri字段，则返回值第三行对应的录屏文件路径不允许直接下载。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/50/v3/6M-1kLf5S2-CPhoSrtvLUQ/zh-cn_image_0000002821823819.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE117E3F177875AA4332B4A1B3977849C8B3BC65BD8D6FF26365C5B4A8D01D62)

     需要再执行如下命令，指定该uri，将录屏文件复制到有下载权限的路径中（如/data/local/tmp）。

     ```bash
     hdc shell mediatool recv "file://media/Photo/2/VID_1736853237_001/test.mp4" /data/local/tmp
     ```

     命令返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/YUYSKk-RR3OuP-H-TwNbOA/zh-cn_image_0000002792863906.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=B9E1F4B7BC5C40A4A09DF1AB308349DB2D30D95EEC7ED2C188A1D431649DFD36)
   * 如果查询结果不包含uri字段，则返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/KGB_t6AsTbapgIlmvjXzgQ/zh-cn_image_0000002793023864.png?HW-CC-KV=V1&HW-CC-Date=20261217T232733Z&HW-CC-Expire=31536000000&HW-CC-Sign=C7EF9B6F7CA4C11F9A0E5FC769FAF79BED3D83FDE1FE78DEC58B330E4C88C5E8)
4. 指定上一个步骤中获取到的录屏文件路径{RecordFile}，下载录屏文件到本地。

   ```bash
   hdc file recv {RecordFile} d:\test.mp4
   ```
