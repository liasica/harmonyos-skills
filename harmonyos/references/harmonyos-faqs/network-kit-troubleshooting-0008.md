---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-troubleshooting-0008
title: 如何解决Socket bind失败问题
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 故障排查 > 如何解决Socket bind失败问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:34+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:cdb5cf16fd443db3149dabaabcc65d881875665722a9e76721f267d88c6b4b1c
---

## 问题现象

1. 使用TCPSocket\UDPSocket bind失败，报错：
   * 报错场景一：2301013 Permission denied。
   * 报错场景二：2301099 Address not available。
2. bind绑定指定端口未报错，但是分配到一个随机端口。
3. 使用TCPSocketServer的listen方法监听已被占用的端口时，listen方法不会报错，而是自动切换到系统随机分配的可用端口完成监听。

## 定位过程

* 错误信息提示Permission denied拒绝访问，需检查port参数设置是否过低，属于系统保留端口。
* 错误信息提示Address not available不能分配的地址，检查是否误绑了目标服务端IP地址或其他无效地址，Socket连接bind方法需要绑定本机IP地址。
* 使用TCPSocketServer的listen方法监听指定端口时未报错但端口被占用，原因是listen方法内部完成bind、listen、accept操作，bind失败后系统会随机分配可用端口号，不会直接报错。

## 分析结论

* bind时设置了系统保留端口，普通应用没有权限，应改设较大数值的端口。
* Socket连接bind方法入参地址有误，应绑定本机IP地址而非目标服务端IP地址。
* 可以在Socket进行bind时传入手机客户端的IP和默认端口(默认端口可不填)解决上述问题。
* listen方法在端口冲突时不报错，是因为其内部bind失败后系统自动rebind随机分配了可用端口，需要通过getLocalAddress或getSystemNetPortStates接口自行判断实际绑定端口。

## 修改建议

1. 报错2301013 Permission denied，建议客户端bind更大的端口，避免使用系统保留端口。
2. 报错2301099 Address not available，可以使用0.0.0.0（IPv4通配符）或::（IPv6通配符）绑定本地所有地址：

   ```ts
   // socket绑定0.0.0.0作为本机IP地址，参考样例:
     bindAllAddress() {
       let udp: socket.UDPSocket = socket.constructUDPSocketInstance();
       let bindAddr: socket.NetAddress = {
         address: '0.0.0.0', // 本端地址
         port: 1234
       };
       udp.bind(bindAddr)
         .then(() => {
           console.info('bind success');
         })
         .catch((err: BusinessError) => {
           console.error('bind fail', err);
         });
     }
   ```

   如果是通过[wifiManager.getIpInfo](../harmonyos-references/js-apis-wifimanager.md#wifimanagergetipinfo)接口获取到的IpInfo.ipAddress地址，需要转换为IP常用格式，参考示例：

   ```ts
   // 获取WiFi IPV4地址，参考样例:
     getWifiIp() {
       let localAddress = this.resolveIP(wifiManager.getIpInfo().ipAddress) as string;
       console.info(`localAddress: ${localAddress}`);
       console.info(`IP校验结果为: ${this.checkIp(localAddress)}`);
     }

     resolveIP(ip: number): string {
       if (ip < 0 || ip > 0xFFFFFFFF) {
         console.info('The number is not normal!');
       }
       return (ip >>> 24) + '.' + (ip >> 16 & 0xFF) + '.' + (ip >> 8 & 0xFF) + '.' + (ip & 0xFF);
     }

     checkIp(ip: string): boolean {
       let ipRegex = /^((2[0-4]\d|25[0-5]|[01]?\d\d?)\.){3}(2[0-4]\d|25[0-5]|[01]?\d\d?)$/;
       return ipRegex.test(ip);
     }
   ```
3. 对于绑定指定端口失败，由于系统具备自动rebind机制随机分配端口，需要通过[getLocalAddress](../harmonyos-references/js-apis-socket.md#getlocaladdress12)接口自行判断是否绑定指定端口：

   ```ts
   bindWithoutRandomPort(address: socket.NetAddress) {
       let udp: socket.UDPSocket = socket.constructUDPSocketInstance();
       udp.bind(address, (error: BusinessError) => {
         if (error) {
           console.error(`:${JSON.stringify(error)}`);
           return;
         }
         if (!address.port) {
           console.info('应用绑定成功');
           return;
         }
         udp.getLocalAddress().then((localAddress: socket.NetAddress) => {
           console.info(`成功获取UDP Socket地址Address=${JSON.stringify(localAddress)}`);
           if (address.port === localAddress.port) {
             console.info('应用绑定的端口正确');
           } else {
             console.error(`应用重新绑定了另外的端口: ${localAddress.port}`);
             // ...
           }
         }).catch((err: Error) => {
           console.error(`获取UDP Socket地址失败: ${JSON.stringify(err)}`);
         });
       });
     }
   ```
4. 若需在监听前判断端口是否被占用，可调用[connection.getSystemNetPortStates](../harmonyos-references/js-apis-net-connection.md#connectiongetsystemnetportstates24)接口获取系统当前监听的所有TCP、UDP端口信息，按本地端口号过滤判断：

   ```ts
   import { connection } from '@kit.NetworkKit';
   import { BusinessError } from '@kit.BasicServicesKit';

   connection.getSystemNetPortStates().then((data: connection.NetPortStatesInfo) => {
     console.info(`Succeeded to get data: ${JSON.stringify(data)}`);
     if (data.tcpPortStatesInfo?.length) {
       data.tcpPortStatesInfo?.forEach(item => {
         console.info(`Succeeded to get Tcp data: ${JSON.stringify(item)}`);
       });
     } else {
       console.info('TcpPortStatesInfo is undefined');
     }
     if (data.udpPortStatesInfo?.length) {
       data.udpPortStatesInfo?.forEach(item => {
         console.info(`Succeeded to get Udp data: ${JSON.stringify(item)}`);
       });
     } else {
       console.info('UdpPortStatesInfo is undefined');
     }
   }).catch((error: BusinessError) => {
     console.error(`Error fetching getSystemNetPortStates. Code: ${error.code}, message: ${error.message}`);
   });
   ```

完整示例如下：

**说明** 

需要在module.json5文件中申请[ohos.permission.INTERNET](../harmonyos-guides/permissions-for-all.md#ohospermissioninternet)和[ohos.permission.GET\_WIFI\_INFO](../harmonyos-guides/permissions-for-all.md#ohospermissionget_wifi_info)权限。

```ts
import { wifiManager } from '@kit.ConnectivityKit';
import { socket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';

@Entry
@Component
struct SocketBindExample {

  // 获取WiFi IPV4地址，参考样例:
  getWifiIp() {
    let localAddress = this.resolveIP(wifiManager.getIpInfo().ipAddress) as string;
    console.info(`localAddress: ${localAddress}`);
    console.info(`IP校验结果为: ${this.checkIp(localAddress)}`);
  }

  resolveIP(ip: number): string {
    if (ip < 0 || ip > 0xFFFFFFFF) {
      console.info('The number is not normal!');
    }
    return (ip >>> 24) + '.' + (ip >> 16 & 0xFF) + '.' + (ip >> 8 & 0xFF) + '.' + (ip & 0xFF);
  }

  checkIp(ip: string): boolean {
    let ipRegex = /^((2[0-4]\d|25[0-5]|[01]?\d\d?)\.){3}(2[0-4]\d|25[0-5]|[01]?\d\d?)$/;
    return ipRegex.test(ip);
  }

  // socket绑定0.0.0.0作为本机IP地址，参考样例:
  bindAllAddress() {
    let udp: socket.UDPSocket = socket.constructUDPSocketInstance();
    let bindAddr: socket.NetAddress = {
      address: '0.0.0.0', // 本端地址
      port: 1234
    };
    udp.bind(bindAddr)
      .then(() => {
        console.info('bind success');
      })
      .catch((err: BusinessError) => {
        console.error('bind fail', err);
      });
  }

  bindWithoutRandomPort(address: socket.NetAddress) {
    let udp: socket.UDPSocket = socket.constructUDPSocketInstance();
    udp.bind(address, (error: BusinessError) => {
      if (error) {
        console.error(`:${JSON.stringify(error)}`);
        return;
      }
      if (!address.port) {
        console.info('应用绑定成功');
        return;
      }
      udp.getLocalAddress().then((localAddress: socket.NetAddress) => {
        console.info(`成功获取UDP Socket地址Address=${JSON.stringify(localAddress)}`);
        if (address.port === localAddress.port) {
          console.info('应用绑定的端口正确');
        } else {
          console.error(`应用重新绑定了另外的端口: ${localAddress.port}`);
          // ...
        }
      }).catch((err: Error) => {
        console.error(`获取UDP Socket地址失败: ${JSON.stringify(err)}`);
      });
    });
  }

  build() {
    Column({ space: 16 }) {
      Button('获取WiFi分配的IP地址').onClick(() => {
        this.getWifiIp();
      });
      Button('通配符绑到所有本地地址').onClick(() => {
        this.bindAllAddress();
      });
      Button('绑定指定端口').onClick(() => {
        this.bindWithoutRandomPort({ address: '::', family: 2, port: 3000 });
      });
    }.width('100%').height('100%').justifyContent(FlexAlign.Center);
  }
}
```
