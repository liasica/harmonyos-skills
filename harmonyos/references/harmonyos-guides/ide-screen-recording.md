---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-screen-recording
title: 录屏
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 录屏
category: harmonyos-guides
scraped_at: 2026-12-15T22:58:47+08:00
doc_updated_at: 2026-11-11
content_hash: sha256:ba10361c5ad34e7291402c5724e14b9aa5d6e2ccab00648b1f4a9888a7f026e1
---

在应用开发过程中，可以使用录屏功能录制应用的运行状态，并通过录屏文件向他人展示正在开发的应用的各种功能效果。

## 使用约束

* 如果设置了锁屏密码，录屏开始前请解锁设备屏幕，并且录屏时需要保持设备的屏幕解锁状态，锁屏会导致录屏应用无法正常拉起或退出。
* 穿戴设备、模拟器不支持录屏。

## 通过DevEco Studio录屏

1. 连接真机设备，并在其中运行应用。
2. 在DevEco Studio底部切换到**Log**页签。
3. 点击左侧工具栏中![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/97/v3/cuqkf37uQxKoODgUc8gNkA/zh-cn_image_0000002821743803.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=26B06DF4B41DFEFA46C24D708D14B1D7D88606DACF48CD41FD3F8F23F4804187 "单击放大")，即可开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a4/v3/s-Ec0Jl_R7GYMxWroWsi-Q/zh-cn_image_0000002793023860.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F1A508D2FB6AC0FF1343AC3BD1FAB120459C0749743F83D895EE21DA5E275E4D)
4. 录屏时，需要先选择录屏文件的保存路径，开发者可使用默认路径或[设置自定义路径](ide-screen-recording.md#section89111791511)。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a8/v3/ehflIhcTTRqYEh6KP7vf7Q/zh-cn_image_0000002821823811.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=F478AA3589730CD89AA3A391FF0EC7AF042B49AF54E7C43D1D80FE75F48A19B7)
5. 路径选择完毕后，点击**Start Recording**开始录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/bZPEWdqWSo6mRHd0l3bzxw/zh-cn_image_0000002821823813.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=8EFA0AD25E505523946E0F12D8642EC4518E689EF5708051A1EE1186E9CAEABC "单击放大")
6. 录制完操作流程之后，点击**Stop Recording**结束录屏。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8d/v3/k2B2i3T_S76RObHh52wt3g/zh-cn_image_0000002821743807.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=E9CBB38AA1D6227599340A763958301D38E6874264224423B5D027C0571C39D6 "单击放大")
7. 结束录屏后，录屏文件将会保存到之前选择的路径下，可以选择调用系统播放器播放视频文件或打开文件所在的文件夹。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/dkejAWdaQt2OOOX7KX8zQw/zh-cn_image_0000002792863900.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C68493912124F5006DD5A3C6C07341A355DEA5AD6F183AF415D2036CB9C055D "单击放大")

## 设置录屏自定义路径

1. 点击DevEco Studio底部**Log**页签，选择**HiLog >** **Settings** **>** **Record Screen**选项。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/21/v3/rghoTZRASjKYtmgm5xEVYQ/zh-cn_image_0000002793023866.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=5669494332611AB15CF2EE6E8BA03386660C7D7EB8448D412E46DDC5E805B178)
2. 在弹出的界面选择自定义路径，当设置好路径并勾选“Use the selected path and auto-generated file name as defaults and don't ask again”选项后，录屏时将自动使用此时设置的路径以及以录屏时的时间戳构造的文件名作为录屏文件的保存地址及文件名。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4e/v3/HmnvmTISROuG6ZeVmrFCwA/zh-cn_image_0000002821823817.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=1B3DA0DC2907FA5F395D2D7FACFCCCAEA4F624EDC83965B3AF57BCAE5D0279BA)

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

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b9/v3/64C7R514SCKMA9e-1Rqayw/zh-cn_image_0000002821823819.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=70B0601DCE11D46F63BFB28F10814DD8809187C1C8C4695C3E3D01127F95185F)

     需要再执行如下命令，指定该uri，将录屏文件复制到有下载权限的路径中（如/data/local/tmp）。

     ```bash
     hdc shell mediatool recv "file://media/Photo/2/VID_1736853237_001/test.mp4" /data/local/tmp
     ```

     命令返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/07/v3/6gw_NPCvQQipNQb8xu3qIg/zh-cn_image_0000002792863906.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=718951E9DC6C80175AA4EE450C14F2FA8A5184885A4A3A5717A3542EBA21B10C)
   * 如果查询结果不包含uri字段，则返回值第二行即为录屏文件路径{RecordFile}。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b6/v3/6XmPVbOHTY65FEvPqndGrA/zh-cn_image_0000002793023864.png?HW-CC-KV=V1&HW-CC-Date=20261215T145846Z&HW-CC-Expire=31536000000&HW-CC-Sign=95BB37EFBCF252A12893CB429C19B4AB6937A4BB05A4F1911E272A5F1EC26BB0)
4. 指定上一个步骤中获取到的录屏文件路径{RecordFile}，下载录屏文件到本地。

   ```bash
   hdc file recv {RecordFile} d:\test.mp4
   ```
