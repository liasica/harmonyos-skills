---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-troubleshooting-0007
title: WIFI环境下无法检测出IPv6地址
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 故障排查 > WIFI环境下无法检测出IPv6地址
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:34+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:2f5a16c0c3a626737b66590879caa86032d2e93b06e8b07c2a8f5659d07e5224
---

## 问题现象

在WIFI环境下，WIFI设置页面显示已经分配了IPv6相关的地址，但是使用测试网站无法检测出IPv6地址。

## 定位过程

* HarmonyOS具备IPv6的能力，无法检测出IPv6地址需要检查公网上的IPv6分配。
* 有本地IPv6地址，但是没有公网IPv6，通常无法通过IPv6的网络检测。
* 使用NetAddress类获取当前网络的地址信息。
* 在浏览器中输入在线IPv6测试网址查询当前网络连接信息。

## 分析结论

基于以上定位，使用NetAddress类获取当前网络的地址信息，可以使用NetAddress类的family属性判定IP地址的版本，family属性的值为1表示IPv4，为2表示IPv6。

## 修改建议

* 使用NetAddress类获取当前网络的地址信息，NetAddress类的family属性用于指定IP地址的版本，family属性的值为1表示IPv4，为2表示IPv6。

  参考代码如下：

  ```ts
  import { connection } from '@kit.NetworkKit';

  @Entry
  @Component
  struct Index {
    @State message: string = 'Wifi点击';

    build() {
      RelativeContainer() {
        Button(this.message)
          .id('click')
          .fontSize($r('app.float.page_text_font_size'))
          .fontWeight(FontWeight.Bold)
          .alignRules({
            center: { anchor: '__container__', align: VerticalAlign.Center },
            middle: { anchor: '__container__', align: HorizontalAlign.Center }
          })
          .onClick(() => {
            this.message = 'Welcome';
            this.getNetwork();
          })
      }
      .height('100%')
      .width('100%')
    }

    getNetwork() {
      try {
        let netHandle = connection.getDefaultNetSync();
        let connectionproperties = connection.getConnectionPropertiesSync(netHandle);
        if (connectionproperties !== undefined) {
          let arr_linkAddresses = connectionproperties.linkAddresses;
          if (arr_linkAddresses !== undefined && arr_linkAddresses instanceof Array && arr_linkAddresses.length > 0) {
            for (let i = 0; i < arr_linkAddresses.length; i++) {
              let address: connection.NetAddress = arr_linkAddresses[i].address;
              if (address !== undefined) {
                console.warn('log debug : address = ', `${address}`);
                if (address.family === 1) {
                  console.warn('log debug : address is ipv4');
                } else if (address.family === 2) {
                  console.warn('log debug : address is ipv6');
                }
              }
            }
          }
        }
      } catch (e) {
        console.error(`Get exception: ${e}`);
      }
    }
  }
  ```
* 使用浏览器访问在线网址测试。
