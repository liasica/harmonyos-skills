---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-screen-recording
title: 录屏
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 录屏
category: harmonyos-guides
scraped_at: 2026-12-09T12:39:19+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:694430f3e6a62787f868ad0f779a7583267128b2c835e52f2e5b2a0c7558c5da
---

在应用开发过程中，可以使用录屏功能录制应用的运行状态，并通过录屏文件向他人展示正在开发的应用的各种功能效果。

## 使用约束

* 如果设置了锁屏密码，录屏开始前请解锁设备屏幕，并且录屏时需要保持设备的屏幕解锁状态，锁屏会导致录屏应用无法正常拉起或退出。
* 穿戴设备、模拟器不支持录屏。

## 通过DevEco Studio录屏

1. 连接真机设备，并在其中运行应用。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bb/v3/KcsAez8JRbCrO5qZwkiD0A/zh-cn_image_0000002821743803.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=54DDADF19CF33E1C8D76C83CAE94F434135E6E6B484D6779A88C546F0A8AB7F1 "单击放大")，即可开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/df/v3/cLA3fIHAS8ul6zj6axhiCg/zh-cn_image_0000002793023860.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=1D86D77F7E95E7677A758CABD98E0107A4D376965F85E9D560C714648205B610)
4. 录屏时，需要先选择录屏文件的保存路径，开发者可使用默认路径或[设置自定义路径](ide-screen-recording.md#section89111791511)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b0/v3/FvKzkdyIQmizZrtbYEYOdw/zh-cn_image_0000002821823811.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA285A11C3DB022E344FE948B01C2065068F853BCEB1B542D521D5497BDC89AB)
5. 路径选择完毕后，点击**Start Recording**开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/85/v3/2IHKZUhbRLey3cJraV6R2Q/zh-cn_image_0000002821823813.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=C8DC4B2E813C95287EDC26FAFADB91476F8F0DD30FBB15162A716A3391FA4739 "单击放大")
6. 录制完操作流程之后，点击**Stop Recording**结束录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/16/v3/gQ2KdHhrSGWamDeA8E9eFA/zh-cn_image_0000002821743807.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=87E466694F04B4BE658B7F363CDA7960848BD051CE35F70DE6157290F02FC8A7 "单击放大")
7. 结束录屏后，录屏文件将会保存到之前选择的路径下，可以选择调用系统播放器播放视频文件或打开文件所在的文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/PTff4wn-Q5i7xZLPFZaZBw/zh-cn_image_0000002792863900.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=A64BBB4B665F73AC2A6CCC644F9C196F77C980E4B94E484A8F48E7D39364B5D7 "单击放大")

## 设置录屏自定义路径

1. 点击DevEco Studio底部**Log**页签，选择**HiLog >** **Settings** **>** **Record Screen**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/ZCVvYXacQNW29tNPgfKrXA/zh-cn_image_0000002793023866.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8FF1D0D716226E100F2118679A03DA149DA2AB603569F9C16A9C53A76C09CDD)
2. 在弹出的界面选择自定义路径，当设置好路径并勾选“Use the selected path and auto-generated file name as defaults and don't ask again”选项后，录屏时将自动使用此时设置的路径以及以录屏时的时间戳构造的文件名作为录屏文件的保存地址及文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/fb/v3/Jn5gm4MDRyadY6bxcv1yhw/zh-cn_image_0000002821823817.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=355BE9E0D2B79428C9098C980FD598367E8CEE0E7448723A23504C126D1FFF38)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1a/v3/6oTSpkFMRXaGVzelMtxMJw/zh-cn_image_0000002821823819.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=F8382B230EB415FCB0A13EB23B0E8B293ECE33932B6E481376A4DB078D6AF25F)

     需要再执行如下命令，指定该uri，将录屏文件复制到有下载权限的路径中（如/data/local/tmp）。

     ```bash
     hdc shell mediatool recv "file://media/Photo/2/VID_1736853237_001/test.mp4" /data/local/tmp
     ```

     命令返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/oJWf1wvaQZWdmTabu5mg-w/zh-cn_image_0000002792863906.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=BBF5E63852216310BCA6801F4FE4C74F1649B7B10FDF199DE04ED6FDDC1FA720)
   * 如果查询结果不包含uri字段，则返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/Blw5OA9wRkyg7QC9XqOugA/zh-cn_image_0000002793023864.png?HW-CC-KV=V1&HW-CC-Date=20261209T043919Z&HW-CC-Expire=31536000000&HW-CC-Sign=EEDDB63F6EF6C51F31B7F36BCC3F7F8ED3EFFF2637B1910771C179E634B9B1D1)
4. 指定上一个步骤中获取到的录屏文件路径{RecordFile}，下载录屏文件到本地。

   ```bash
   hdc file recv {RecordFile} d:\test.mp4
   ```
