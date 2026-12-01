---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/ide-debug-arkts-attach-to-process
title: 等待调试
breadcrumb: 指南 > DevEco Studio（Windows/macOS版） > 编写与调试应用 > 应用调试 > 代码调试 > ArkTS代码调试 > 等待调试
category: harmonyos-guides
scraped_at: 2026-12-01T17:21:16+08:00
doc_updated_at: 2026-10-08
content_hash: sha256:30f7ca900739976d34437ea058a0ff8a76e814b6ebadb3f20411c8c39a06b955
---

开发者可以通过将某个应用设置为“等待调试模式”，需要调试时拉起应用，即可快速进入调试状态。

**说明** 

* 应用设置为“等待调试模式”后，此时如果启动debug调试，将会取消当前的等待调试模式。
* 设置“等待调试模式”前，需要将应用安装到设备上。

## 操作步骤

1. 在设备选择框中选择调试的设备，并点击**Run > Attach to Process by Name**。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2a/v3/bDIZcuN1QDiEjgT43R7i2w/zh-cn_image_0000002821743883.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=AE38AB61E253A7B639B4C70BF90368E09EA13C394132EC3AA8A7CB61F41036A5)
2. 选择需要设置为“等待调试模式”的应用（默认为当前工程），选择调试类型，点击**Attach**，即可将该应用设置为“等待调试模式”。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f/v3/pdWp03ASQka11igoqDImKw/zh-cn_image_0000002821823887.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=5D171A60BAD77AF5BC3F9B1BD9EAE5F9B50FEBE6C43D25522B1407A920F6AF44)

   此时DevEco Studio底部会显示一个等待进度条，在应用被拉起之前，一直处于等待状态。可通过进度条右侧的取消按钮进行取消。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/09/v3/zf-zQ-ulSpK74YiA16nwxA/zh-cn_image_0000002792863980.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=2FB646FE6EA99BDD616414A4721A9435C4616539D38F418F4274974F8FB51D49)
3. 拉起设备端应用，此时将会进入调试。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/81/v3/oq1ku8tfSRKTP5mQA4k5Eg/zh-cn_image_0000002793023942.png?HW-CC-KV=V1&HW-CC-Date=20261201T092116Z&HW-CC-Expire=31536000000&HW-CC-Sign=03070A44F307310BAEABF000FBAD1BA21D69E4745078BDD32F1FC129843F0706)
