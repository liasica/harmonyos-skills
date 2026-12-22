---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/arkui-kit-faq-0039
title: PersistenceV2持久化保存数据如何实现整体赋值
breadcrumb: FAQ > 应用框架开发 > UI框架 > 组件使用 > 常见问题 > PersistenceV2持久化保存数据如何实现整体赋值
category: harmonyos-faqs
scraped_at: 2026-12-22T10:08:27+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:5928d72c4f17b9d20a43da500ec46728a4637ca1f25c8313331353ee6f4b3507
---

**Q：单个属性的赋值是可以保存成功的，但是整个model赋值保存会失败。如果用户的信息的字段较多，不能逐一对属性进行赋值，该如何实现整体赋值？**

**A：**PersistenceV2实现持久化的方式是利用connect绑定一个key，返回一个对象，通过修改对象中的属性实现自动持久化存储数据。如果当前场景一次修改的值较多，逐一修改属性会导致多次[自动持久化](../harmonyos-guides/arkts-new-persistencev2.md#概述)，影响应用性能。直接用新值覆盖对象会导致新的值和之前持久化的数据失去联系，导致保存失效。这时可以先删除之前持久化的数据，再把新的值持久化到本地，实现整体赋值。以下是实现步骤：

1. 首先利用JSON.parse(this.jsonStr)将JSON字符串转化为普通对象。
2. 使用PersistenceV2.remove删除之前持久化的数据。
3. 把新的值利用connect持久化到本地，通过构造器用新的值创建对象，且需要自动持久化（或者UI动态渲染）的属性要有@Trace装饰。
4. 可以实现整体赋值的效果，后续也可以对对象中单个属性值进行修改让UI渲染刷新。

参考代码：

```ts
import { JSON } from '@kit.ArkTS';
import { PersistenceV2, Type } from '@kit.ArkUI';

@Entry
@ComponentV2
struct PersistentPage {
  @Local jsonStr: string =
    `{
      "answerQuestion":false,
      "customerId":"930772319746404352",
      "firstLogin":false,
      "lastLoginDeviceName":"HUAWEI",
      "lastLoginIp":"192.168.61.37",
      "lastLoginTime":"2024-12-17 09:25:13",
      "msgValidate":false,
      "needWindow":false,
      "ticketString":"95ce6acb-f9a3-446f-8b32-81480bc8c01c",
      "userBaseInfo":{
        "id":930772319746404422,
        "idCard":"xxxxxxx",
        "laborUnionId":0,
        "lastLoginTime":1734398772793,
        "memberType":1,
        "mobile":"xxxx",
        "modelWorkerType":0,
        "nickName":"R202qMeZ2o",
        "openWalletBankCode":"102",
        "realName":"李四",
        "status":10101,
        "verifyStatus":true,
        "walletState":false
        }
      }`;
  @Local user: UserInfoModel = PersistenceV2.connect(UserInfoModel, 'LocalUserInfoModelKey', () => new UserInfoModel())!;

  aboutToAppear(): void {
    console.info(JSON.stringify(this.user));
  }

  build() {
    Column({ space: 15 }) {
      Text(`用户名:${this.user.userBaseInfo?.nickName}`)
        .margin({
          top: 40
        });
      Text(`真名:${this.user.userBaseInfo?.realName}`);
      Text(`是否登录:${this.user.isLogin}`);
      Text(`token:${this.user.ticketString}`);

      // 保存用户信息
      Button('登录').onClick(() => {
        const model = JSON.parse(this.jsonStr) as UserInfoModel;
        model.isLogin = true;
        // 重新持久化存储UI状态
        PersistenceV2.remove('LocalUserInfoModelKey');
        this.user = PersistenceV2.connect(UserInfoModel, 'LocalUserInfoModelKey', () => new UserInfoModel(model))!;
        console.info(JSON.stringify(this.user));
      });

      Button(`修改用户名:${this.user.userBaseInfo?.nickName}`)
        .onClick(() => {
          this.user.userBaseInfo!.nickName = '测试张三';
        });
      Button(`修改token:${this.user.ticketString}`)
        .onClick(() => {
          this.user.ticketString = 'xxxxxx';
        });
      Button(`退出登录:${this.user.isLogin}`)
        .onClick(() => {
          this.user.isLogin = false;
        });
    }
    .height('100%')
    .width('100%');
  }
}

@ObservedV2
export class UserBaseInfoModel {
  @Trace id?: number = 0;
  @Trace idCard?: string = '';
  @Trace laborUnionId?: number = 0;
  @Trace lastLoginTime?: number = 0;
  @Trace memberType?: number = 0;
  @Trace mobile?: string = '';
  @Trace modelWorkerType?: number = 0;
  @Trace nickName?: string = '';
  @Trace openWalletBankCode?: string = '';
  @Trace realName?: string = '';
  @Trace status?: number = 0;
  @Trace verifyStatus?: boolean = false;
  @Trace walletState?: boolean = false;

  constructor(baseInfo?: UserBaseInfoModel) {
    this.id = baseInfo?.id || 0;
    this.idCard = baseInfo?.idCard || '';
    this.laborUnionId = baseInfo?.laborUnionId || 0;
    this.lastLoginTime = baseInfo?.lastLoginTime || 0;
    this.memberType = baseInfo?.memberType || 0;
    this.mobile = baseInfo?.mobile || '';
    this.modelWorkerType = baseInfo?.modelWorkerType || 0;
    this.nickName = baseInfo?.nickName || '';
    this.openWalletBankCode = baseInfo?.openWalletBankCode || '';
    this.realName = baseInfo?.realName || '';
    this.status = baseInfo?.status || 0;
    this.verifyStatus = baseInfo?.verifyStatus || false;
    this.walletState = baseInfo?.walletState || false;
  }
}

@ObservedV2
export class UserInfoModel {
  @Trace answerQuestion?: boolean = false;
  @Trace customerId?: string = '';
  @Trace firstLogin?: boolean = false;
  @Trace lastLoginDeviceName?: string = '';
  @Trace lastLoginIp?: string = '';
  @Trace lastLoginTime?: string = '';
  @Trace msgValidate?: boolean = false;
  @Trace needWindow?: boolean = false;
  @Trace ticketString?: string = '';
  @Trace isLogin?: boolean = false;
  @Type(UserBaseInfoModel)
  @Trace userBaseInfo?: UserBaseInfoModel = new UserBaseInfoModel();

  constructor(user?: UserInfoModel) {
    this.answerQuestion = user?.answerQuestion || false;
    this.customerId = user?.customerId || '';
    this.firstLogin = user?.firstLogin || false;
    this.lastLoginDeviceName = user?.lastLoginDeviceName || '';
    this.lastLoginIp = user?.lastLoginIp || '';
    this.lastLoginTime = user?.lastLoginTime || '';
    this.needWindow = user?.needWindow || false;
    this.ticketString = user?.ticketString || 'aaa';
    this.isLogin = user?.isLogin || false;
    this.userBaseInfo = new UserBaseInfoModel(user?.userBaseInfo);
  }
}
```
