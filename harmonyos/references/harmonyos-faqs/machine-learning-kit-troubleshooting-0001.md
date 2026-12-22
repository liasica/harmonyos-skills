---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/machine-learning-kit-troubleshooting-0001
title: 组件拉起智能体对话框问题排查与解决
breadcrumb: FAQ > AI功能开发 > 机器学习 > 故障排查 > 组件拉起智能体对话框问题排查与解决
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:a770055191c685028d22b0f91ff7ddb0f4a0a238e41f41e0331b8fc2634ac541
---

## queryText预设问题未生效

### 问题现象

使用FunctionComponent创建智能体，通过queryText预设问题。但是拉起智能体对话框，通过queryText预设的问题未生效。

### 定位过程

日志信息如下：

```txt
relatedApps = undefined
```

说明智能体与应用未成功关联。

### 分析结论

智能体与应用之间的关联配置存在问题。

### 修改建议

1. 确保应用接入的智能体AgentId准确，并且该智能体已完成上架，参考[快速创建智能体](../service/developing-intelligent-agents-0000002435989592.md)。
2. 在组件加载前通过[isAgentSupport](../harmonyos-references/hmaf-function-component.md#isagentsupport)来判断当前的AgentId是否可用，若AgentId有效且Agent功能支持时再加载组件。
3. 在智能体中配置了关联的应用信息，确保关联的应用包名、appId等信息一致并且在配置中开启关联应用。参考[关联应用](../service/related-applications-0000002437785706.md)。

## 拉起返回202且对话框不弹出

### 问题现象

使用FunctionComponent拉起智能体，isAgentSupport返回true，但launchAgent返回code: 202，对话框不弹出，agentDialogOpened回调未触发，日志出现no callback left和disconnectAbility。

### 定位过程

launchAgent返回code: 202表示请求已受理，不代表已成功拉起智能体。result为undefined说明拉起流程未产生有效的Agent实例句柄。202不是Agent Framework Kit错误码文档中定义的错误码，而是IPC层面的通用返回码，含义是“已接受但无法处理”。日志中出现no callback left和disconnectAbility，表明系统侧身份校验失败后主动断开连接，系统找不到该appIdentifier对应的message processor，没有可用的回调通道。排查时对比签名Profile中的appIdentifier与小艺开放平台关联应用的appIdentifier，发现两者不一致。

进一步排查智能体的发布状态：真机测试只是开发阶段的调试通道，isAgentSupport可以返回true，但FunctionComponent走的是正式关联校验流程，智能体未上架时服务端会拒绝连接。真机测试发布后，智能体处于开发态，仅白名单内账号可见，且开发态有效期为15天。

再排查FunctionController的持有方式：若controller写在aboutToAppear中作为局部变量，函数结束后会被回收，导致回调找不到接收者，同样会出现no callback left。FunctionController的on/off接口返回值类型为void，没有boolean或错误码可供判断监听注册是否成功。

可通过日志时序区分断开原因：如果连接建立后立即出现no callback left和disconnectAbility，且全程没有进入onError和agentDialogOpened回调，基本可以判定是身份校验失败；如果连接能保持一段时间、onError有触发记录，则更倾向于回调通道问题。

### 分析结论

签名Profile中的appIdentifier与小艺开放平台关联应用的appIdentifier不一致。系统按appIdentifier校验调用方身份，当不匹配时，系统找不到对应的message processor，输出no callback left并断开能力连接，导致对话框不弹出、agentDialogOpened回调不触发。

智能体未完成上架（或真机测试开发态超过15天有效期）时，服务端校验关联关系不通过，同样会返回笼统的202并断开连接。若FunctionController写在aboutToAppear中作为局部变量，函数结束后被回收，回调找不到接收者，也会出现no callback left。

### 修改建议

1. 登录小艺开放平台，进入智能体管理>关联应用，查看关联应用的appIdentifier。
2. 在DevEco Studio中，打开File > Project Structure > Signing Configs，查看当前签名Profile的appIdentifier。
3. 对比两者是否完全一致。如果不一致，选择与小艺开放平台关联应用所属团队一致的签名证书。
4. 确认关联应用的包名、appId、appIdentifier三项信息均与本地签名配置一致。
5. 确认已开启关联应用开关。
6. 使用正确的签名配置重新打包，先卸载设备上已安装的旧版本应用，再安装重新打包后的新版本。
7. 确保智能体已完成上架，而不仅仅是“真机测试已发布”。真机测试只是开发阶段的调试通道，isAgentSupport可以返回true，但FunctionComponent走的是正式关联校验流程，智能体未上架时服务端会拒绝连接，且返回的错误信息不够明确。真机测试发布后，智能体处于开发态，仅白名单内账号可见，且开发态有效期为15天。
8. 将[FunctionController](../harmonyos-references/hmaf-function-component.md)声明为struct成员变量长期持有，禁止写成局部变量或在点击时临时创建，否则函数结束后controller被回收、页面重建时监听断开，回调找不到接收者。FunctionController的on/off接口返回值类型为void，没有boolean或错误码可供判断监听注册是否成功，因此on接口必须在用户点击FunctionComponent按钮触发launchAgent之前注册完成（在aboutToAppear中注册即可），off接口在aboutToDisappear中注销。多页面场景下每个页面各自持有自己的controller和FunctionComponent实例即可，实例之间不会相互影响。参考示例如下：

   ```ts
   import { FunctionComponent, FunctionController } from '@kit.AgentFrameworkKit';
   import { BusinessError } from '@kit.BasicServicesKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';

   @Entry
   @Component
   struct AgentExample {
     private controller: FunctionController = new FunctionController();
     private agentId: string = 'your_agent_id';

     aboutToAppear() {
       this.controller.on('agentDialogOpened', this.onAgentOpenedCallback);
       this.controller.on('agentDialogClosed', this.onAgentClosedCallback);
     }

     onAgentOpenedCallback = () => {
       hilog.info(0x0001, 'AgentExample', 'agent dialog opened');
     };

     onAgentClosedCallback = () => {
       hilog.info(0x0001, 'AgentExample', 'agent dialog closed');
     };

     aboutToDisappear() {
       this.controller.off('agentDialogOpened');
       this.controller.off('agentDialogClosed');
     }

     build() {
       Column() {
         FunctionComponent({
           agentId: this.agentId,
           onError: (err: BusinessError) => {
             hilog.error(0x0001, 'AgentExample', `err: ${JSON.stringify(err)}`);
           },
           options: { title: '智能创建', queryText: '' },
           controller: this.controller
         })
       }
     }
   }
   ```
9. 若完成上述操作后对话框仍不弹出，可在设备上调用[bundleManager.getBundleInfoForSelf](../harmonyos-references/js-apis-bundlemanager.md)接口打印当前应用的签名指纹，再到小艺开放平台的关联应用配置中核对。手动签名场景下，调试证书和发布证书的fingerprint不同；使用自动签名时，appIdentifier是随机分配的，与AppGallery Connect正式Profile中的不一致：

   ```ts
   import { bundleManager } from '@kit.AbilityKit';
   import { hilog } from '@kit.PerformanceAnalysisKit';

   let bundleFlags = bundleManager.BundleFlag.GET_BUNDLE_INFO_WITH_SIGNATURE_INFO;
   bundleManager.getBundleInfoForSelf(bundleFlags).then((data) => {
     hilog.info(0x0001, 'Fingerprint', `fingerprint: ${JSON.stringify(data.signatureInfo)}`);
   });
   ```

## queryText未预填且无错误码

### 问题现象

使用FunctionComponent拉起智能体，通过queryText预设问题，拉起的对话框输入框为空，queryText未预填，且无任何错误码回调。

### 定位过程

在hilog日志中过滤OnApp鉴权相关日志，出现警告“OnApp auth failed”，表示OnApp鉴权校验appIdentifier不匹配。对比调试签名包和Release发布Profile的appIdentifier，发现调试签名Profile内含的appIdentifier与智能体关联应用列表中的appIdentifier不一致。

### 分析结论

使用调试证书签名的包，其运行时appIdentifier与智能体关联应用登记值（Release发布Profile的appIdentifier）不一致。小艺客户端基于appIdentifier进行OnApp鉴权校验，鉴权失败后wantParams.text被静默丢弃，不渲染到输入框，导致queryText未预填。

### 修改建议

1. 进行本地调试时，使用手动签名替换自动签名，确保签名Profile的appIdentifier与智能体关联应用登记值一致，参考[手动签名](../doccenter-deveco-studio/ide-signing-manual.md)。
2. 重新打包安装后，queryText可以正常预填到对话框输入框。
