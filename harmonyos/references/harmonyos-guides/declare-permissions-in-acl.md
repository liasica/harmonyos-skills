---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/declare-permissions-in-acl
title: 申请受限权限
breadcrumb: 指南 > 系统 > 安全 > 程序访问控制 > 应用权限管控 > 申请应用权限 > 申请受限权限
category: harmonyos-guides
scraped_at: 2026-12-27T07:28:03+08:00
doc_updated_at: 2026-12-18
content_hash: sha256:53f42add41bae9525f67ccdd20cdaf66fa0e05bae330de39970d33e6987aa914
---

受限开放的权限通常是不允许三方应用申请的。如果有特殊场景需要使用，请提供相关申请材料到[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)申请相应权限证书。

在申请前，请审视是否符合受限权限的使用场景。为避免应用的上架申请被驳回，开发者应优先使用Picker/控件等替代方案，仅少量符合特殊场景的应用被允许申请受限权限。

**注意** 

受限权限（ACL权限）的不当使用会严重影响消费者使用体验，请在申请阶段如实填写业务使用场景并按要求提交相关举证材料。

应用上架时华为将校验应用是否严格按照申请场景合规使用该权限。若存在违规使用，将驳回应用上架申请；情节严重者，将撤销该受限权限的使用授权。

## 申请步骤

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f8/v3/S5TMIPR-SP6rqMJaLyWzrQ/zh-cn_image_0000002843778087.png?HW-CC-KV=V1&HW-CC-Date=20261226T232803Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD4F1494DD6DAD355CC139FC1C64C0FE89F630A4D4C459212B6BB7EDD114AB5F)

针对上图中的数字标注，补充说明如下：

1. 开发者可根据[受限开放权限列表](restricted-permissions.md)，确认自己准备申请的权限，是否受限开放，仅受限开放权限需要经过HarmonyOS开发者中心审核。

   受限开放权限申请将在限定的审核时长内处理，每个权限的审核时长可查询[受限开放权限列表](restricted-permissions.md)。

   审核结果将通过互动中心消息和邮件发送给您，请耐心等待。
2. 每个受限开放权限的介绍、可用场景及其建议方案均可参考[受限开放权限列表](restricted-permissions.md)。

   **说明** 

   开发者**必须查询[受限开放权限列表](restricted-permissions.md)确认开发的应用是否符合使用场景，如果不符合要求，应用的上架申请将被驳回**。
3. 在[HarmonyOS开发者中心](https://developer.huawei.com/consumer/cn/hdc-console)侧申请Profile文件并同步申请使用相应受限权限。

   申请的Profile文件，将用于后续的应用签名信息配置。申请Profile的操作需在HarmonyOS开发者中心完成，详细步骤请参阅[申请ACL权限和创建试用调试Profile](../doccenter-getting-started/agc-help-apply-acl-0000002394212138.md#section109611630104318)。

   应用因特殊场景要求使用受限开放权限，请务必在申请发布Profile“添加Profile页面”时，申请使用相应权限，否则应用将在审核时被驳回。

   **注意** 

   * 请确保应用申请受限开放权限时提供的场景和功能信息准确。
   * 如果应用内使用的受限开放权限超出您申请的范围，或申请权限后使用的功能和场景超出可使用的范围，将影响您的应用上架。

   **说明** 

   * 在调试阶段，除下述方式外，还可以通过DevEco Studio自动签名完成申请。在自动签名的过程中，将由DevEco Studio完成向HarmonyOS开发者中心申请受限权限的步骤，开发者可直接使用，具体请参考[自动签名-操作步骤](ide-signing-auto.md#section1172562862811)。
   * 在发布阶段，必须根据[申请ACL权限和创建试用调试Profile](../doccenter-getting-started/agc-help-apply-acl-0000002394212138.md#section109611630104318)完成受限权限的手动申请。
4. 在配置文件中[声明权限](declare-permissions.md)。
5. 通过[权限列表](restricted-permissions.md)中的“**授权方式**”字段，判断是否需要用户授权。
6. （可选）如果权限的授权方式为user\_grant（用户授权）时，还需要通过弹窗[向用户申请权限](request-user-authorization.md)。
