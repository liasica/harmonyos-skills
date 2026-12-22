---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/network-kit-faq-0010
title: 本地HTTP服务与投屏资源常见问题
breadcrumb: FAQ > 系统开发 > 网络 > 网络（Network） > 常见问题 > 本地HTTP服务与投屏资源常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:33+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:11d0b2531c14f4de113de2cc1bd4ffee9aa15bed64dfc4d3c30fee92fdaf5a01
---

**Q：如何实现一个基于HarmonyOS API的HTTP服务器？**

**A：**用TCPSocket在服务端开启TCP监听，启动服务器来监听指定端口，接收客户端连接。当客户端发送消息时，服务器接收并返回响应。停止服务器时关闭连接监听，释放资源。

```ts
import { socket } from '@kit.NetworkKit';
import { BusinessError } from '@kit.BasicServicesKit';
import { util } from '@kit.ArkTS';

// 全局变量
let tcpServer: socket.TCPSocketServer = socket.constructTCPSocketServerInstance();

@Entry
@Component
struct Index {
  @State port: number = 8080;
  @State running: boolean = false;
  @State msgHistory: string = '';
  // 监听的ip地址，此处地址实际使用过程中替换为真实地址
  @State webUrl: string = 'xx.xx.xx';
  scroller: Scroller = new Scroller();

  build() {
    Column() {
      Text('HTTP服务器')
        .fontSize(20)
        .fontWeight(FontWeight.Bold)
        .margin(10);

      Row() {
        Text('端口:')
          .fontSize(16)
          .margin(5);

        TextInput({ text: this.port.toString() })
          .onChange((value) => {
            this.port = parseInt(value) || 8080;
            this.webUrl = `${this.webUrl}:${this.port}`;
          })
          .type(InputType.Number)
          .width(80)
          .height(40)
          .margin(5);
      };

      Button(this.running ? '停止服务器' : '启动服务器')
        .onClick(() => {
          this.running = !this.running;
          if (this.running) {
            this.startServer();
          } else {
            this.stopServer();
          }
        })
        .width(200)
        .margin(10);

      Text('访问地址:')
        .fontSize(16)
        .margin(5);

      Text(this.webUrl)
        .fontSize(14)
        .textAlign(TextAlign.Start)
        .margin(5);

      Scroll(this.scroller) {
        Text(this.msgHistory)
          .textAlign(TextAlign.Start)
          .fontSize(12);
      }
      .height(300)
      .width('100%')
      .padding(10)
      .border({ width: 1, color: Color.Gray })
      .margin(10);
    }
    .width('100%')
    .height('100%')
    .padding(10);
  }

  // 开启服务
  startServer() {
    let listenAddr: socket.NetAddress = {
      address: '0.0.0.0',
      port: this.port,
      family: 1
    };

    tcpServer.listen(listenAddr, (err: BusinessError) => {
      if (err) {
        this.msgHistory += 'listen fail \r\n';
        return;
      }
      this.msgHistory += 'listen success \r\n';
    });

    // 连接后得到了clientSocket对象，然后继续订阅clientSocket对象的收到客户端消息事件
    tcpServer.on('connect', (clientSocket: socket.TCPSocketConnection) => {
      clientSocket.on('message', (msgInfo: socket.SocketMessageInfo) => {
        let requestMsg = buf2String(msgInfo.message);
        this.msgHistory += requestMsg + '\r\n';
        let resp = buildRespString(requestMsg);
        clientSocket.send({ data: resp });
      });
    });
  }

  stopServer() {
    tcpServer.off('connect');
  }
}

// 构造给客户端的应答内容
function buildRespString(content: string) {
  let result: string = '';
  let bodyContent = '<html>';
  bodyContent += '<head>';
  bodyContent += '<title>';
  bodyContent += 'HTTP服务器模拟';
  bodyContent += '</title>';
  bodyContent += '</head>';
  bodyContent += '<body>';
  bodyContent += '<h1>';
  bodyContent += '浏览器发送的请求信息';
  bodyContent += '</h1>';
  bodyContent += '<pre><h2>';
  bodyContent += content;
  bodyContent += '</h2></pre>';
  bodyContent += '</body>';
  bodyContent += '</html>';

  let textEncoder = new util.TextEncoder();
  let contentBuf = textEncoder.encodeInto(bodyContent);

  result += 'HTTP/1.1 200 OK \r\n';
  result += 'Content-Type: text/html; charset=utf-8 \r\n';
  result += `Content-Length: ${contentBuf.length} \r\n`;
  result += '\r\n';
  result += bodyContent;

  return result;
}

// ArrayBuffer转字符串
function buf2String(buf: ArrayBuffer): string {
  const msgArray = new Uint8Array(buf);
  const textDecoder = util.TextDecoder.create('utf-8');
  return textDecoder.decodeToString(msgArray);
}
```

**Q：投屏SDK仅支持http/https协议的资源链接，如何将应用沙盒中的本地视频文件通过本地HTTP服务映射为局域网可访问的网络地址，并兼容流媒体Range请求分块传输？**

**A：**针对投屏SDK仅支持http/https在线资源的限制，在本地利用@ohos.net.socket搭建轻量级TCP HTTP服务器，将应用沙盒中的本地视频文件映射为局域网内可访问的HTTP URL。具体步骤如下：

1. 在module.json5中声明ohos.permission.INTERNET与ohos.permission.GET\_WIFI\_INFO权限。
2. 由于rawfile资源无法直接通过路径被HTTP服务读取，需在页面初始化时利用fs.readSync配合rawFd.offset和length将视频数据从HAP包中分块释放到应用的沙盒filesDir路径下。
3. 通过wifiManager.getIpInfo()获取的32位整型IP为网络字节序（大端序），拼接URL时需采用高位在前的位移方式进行转换。
4. 创建TCPSocketServer监听指定端口，解析客户端请求报文。若包含Range请求头，则返回HTTP/1.1 206 Partial Content状态码，并分块读取沙盒文件对应区间的数据进行发送。
5. 在数据传输的try-catch-finally结构中，对客户端嗅探或快进时引发的2303109（Bad file descriptor）和2303132（Broken pipe）正常流控断开进行合流兼容，并在finally块中强制关闭文件句柄与Socket会话，防止FD泄漏。

服务端核心类实现如下：

```ts
import { socket } from '@kit.NetworkKit';
import { fs } from '@kit.FileKit';
import { util } from '@kit.ArkTS';

export class LocalVideoServer {
  private tcpServer: socket.TCPSocketServer;
  private isRunning: boolean = false;
  private port: number = 8080;
  // 对外提供访问的本地视频文件路径（沙盒路径）
  private targetVideoPath: string = '';

  constructor(filePath: string) {
    this.targetVideoPath = filePath;
    this.tcpServer = socket.constructTCPSocketServerInstance();
  }

  // 启动服务
  async start() {
    if (this.isRunning) return;

    let bindAddr: socket.NetAddress = {
      address: '0.0.0.0', // 监听所有网卡，允许局域网访问
      port: this.port,
      family: 1 // IPv4
    };

    try {
      await this.tcpServer.listen(bindAddr);
      this.isRunning = true;
      console.info(`[VideoServer] 启动成功，监听端口: ${this.port}`);

      // 监听客户端连接
      this.tcpServer.on('connect', (clientConnection: socket.TCPSocketConnection) => {
        console.info(`[VideoServer] 客户端已连接: ${clientConnection.clientId}`);
        this.handleClient(clientConnection);
      });
    } catch (err) {
      console.error(`[VideoServer] 启动失败: ${JSON.stringify(err)}`);
    }
  }

  // 停止服务
  stop() {
    if (this.isRunning) {
      this.tcpServer.off('connect');
      // 注意：实际项目中还需要管理并断开所有已连接的clientSocket
      this.isRunning = false;
      console.info('[VideoServer] 服务已停止');
    }
  }

  // 处理单个客户端的请求
  private async handleClient(clientSocket: socket.TCPSocketConnection) {
    clientSocket.on('message', (value: socket.SocketMessageInfo) => {
      // 将接收到的ArrayBuffer转换为字符串（解析HTTP请求头）
      let textDecoder = new util.TextDecoder('utf-8');
      let requestString = textDecoder.decodeWithStream(new Uint8Array(value.message));

      // 仅记录请求行，避免敏感头部信息泄露
      let requestLine = requestString.split('\r\n')[0];
      console.info(`[VideoServer] 收到请求: ${requestLine}`);

      // 检查是否是GET请求（简单校验）
      if (requestString.startsWith('GET')) {
        this.sendVideoData(clientSocket, requestString);
      } else {
        // 忽略非GET请求
        clientSocket.close();
      }
    });
  }

  private async sendVideoData(clientSocket: socket.TCPSocketConnection, requestString: string) {
    // 将file声明在外部，以便finally块可以访问
    let file: fs.File | null = null;

    try {
      let stat = fs.statSync(this.targetVideoPath);
      let fileSize = stat.size;
      let start = 0;
      let end = fileSize - 1;

      let rangeMatch = requestString.match(/Range: bytes=(\d+)-(\d*)/i);
      let isPartial = false;

      if (rangeMatch) {
        isPartial = true;
        start = parseInt(rangeMatch[1], 10);
        if (rangeMatch[2]) {
          end = parseInt(rangeMatch[2], 10);
        }
      }

      if (start >= fileSize) start = fileSize - 1;
      if (end >= fileSize) end = fileSize - 1;
      let contentLength = end - start + 1;

      let headerStr = '';
      if (isPartial) {
        headerStr = `HTTP/1.1 206 Partial Content\r\n` +
          `Content-Type: video/mp4\r\n` +
          `Accept-Ranges: bytes\r\n` +
          `Content-Length: ${contentLength}\r\n` +
          `Content-Range: bytes ${start}-${end}/${fileSize}\r\n` +
          `Connection: close\r\n\r\n`;
      } else {
        headerStr = `HTTP/1.1 200 OK\r\n` +
          `Content-Type: video/mp4\r\n` +
          `Accept-Ranges: bytes\r\n` +
          `Content-Length: ${contentLength}\r\n` +
          `Connection: close\r\n\r\n`;
      }

      let textEncoder = new util.TextEncoder('utf-8');
      // 兼容写法，直接将Uint8Array的buffer取出
      let headerBuffer = textEncoder.encode(headerStr).buffer;
      await clientSocket.send({ data: headerBuffer });

      // 打开文件并赋值给外部变量
      file = fs.openSync(this.targetVideoPath, fs.OpenMode.READ_ONLY);

      const CHUNK_SIZE = 512 * 1024;
      let currentOffset = start;
      let bytesLeft = contentLength;

      while (bytesLeft > 0) {
        let readLength = Math.min(CHUNK_SIZE, bytesLeft);
        let buffer = new ArrayBuffer(readLength);

        let readLen = fs.readSync(file.fd, buffer, { offset: currentOffset, length: readLength });
        if (readLen === 0) break;

        // 如果客户端强行断开，这一行会抛出Bad file descriptor异常
        await clientSocket.send({ data: buffer });

        currentOffset += readLen;
        bytesLeft -= readLen;
      }

      console.info(`[VideoServer] 数据发送完毕，范围: ${start}-${end}`);

    } catch (err) {
      // 将2303109（Bad file descriptor）和2303132（Broken pipe）均作为正常客户端流控断开处理
      if (err && (err.code === 2303109 || err.code === 2303132)) {
        console.warn(`[VideoServer] 客户端分段读取完毕或主动断开了连接 (错误码: ${err.code}，属于正常的流媒体交互)`);
      } else {
        // 只有非网络中断的其他代码级崩溃才打印error级别的致命异常
        console.error(`[VideoServer] 发生致命异常: ${JSON.stringify(err) || err}`);
      }
    } finally {
      // 无论是否发生异常，绝对保证关闭文件句柄和Socket
      if (file !== null) {
        try {
          fs.closeSync(file);
        } catch (closeErr) {
          console.error(`[VideoServer] 关闭文件失败: ${JSON.stringify(closeErr)}`);
        }
      }
      clientSocket.close();
    }
  }
}
```

页面调用示例：

```ts
// 注意：LocalVideoServer类定义见上方服务端核心类实现代码块，实际项目中请将类放入对应路径文件
import { LocalVideoServer } from '../utils/LocalVideoServer';
import wifiManager from '@ohos.wifiManager';
import { fs } from '@kit.FileKit';
import { common } from '@kit.AbilityKit';

@Entry
@Component
struct CastDemo {
  private videoServer: LocalVideoServer | null = null;
  // 目标沙盒路径
  private testVideoPath: string = getContext(this).filesDir + '/test_movie.mp4';

  @State isFileReady: boolean = false;
  @State uiTips: string = '正在将视频从rawfile释放到沙盒...';

  aboutToAppear() {
    // 初始化Server实例（此时未启动）
    this.videoServer = new LocalVideoServer(this.testVideoPath);

    // 异步执行文件准备工作，不阻塞页面渲染
    this.prepareTestVideo();
  }

  aboutToDisappear() {
    if (this.videoServer) {
      this.videoServer.stop();
    }
  }

  async prepareTestVideo() {
    try {
      if (fs.accessSync(this.testVideoPath)) {
        fs.unlinkSync(this.testVideoPath);
      }

      let context = getContext(this) as common.UIAbilityContext;
      let resourceManager = context.resourceManager;

      // 获取rawfile描述符
      let rawFd = await resourceManager.getRawFd('video.mp4');

      // 使用CREATE和TRUNC模式创建沙盒文件
      let targetFile = fs.openSync(this.testVideoPath, fs.OpenMode.READ_WRITE | fs.OpenMode.CREATE | fs.OpenMode.TRUNC);

      // 基于offset和length，精准分块读取真实视频数据
      const CHUNK_SIZE = 512 * 1024; // 每次复制512KB
      let bytesLeft = rawFd.length;  // 视频的真实总大小
      let readOffset = rawFd.offset; // 视频在HAP包中的起始位置
      let writeOffset = 0;           // 写入沙盒文件的起始位置

      while (bytesLeft > 0) {
        let currentReadLength = Math.min(CHUNK_SIZE, bytesLeft);
        let buffer = new ArrayBuffer(currentReadLength);

        // 从HAP包的指定偏移量读取一段
        fs.readSync(rawFd.fd, buffer, { offset: readOffset, length: currentReadLength });

        // 写入沙盒文件
        fs.writeSync(targetFile.fd, buffer, { offset: writeOffset, length: currentReadLength });

        readOffset += currentReadLength;
        writeOffset += currentReadLength;
        bytesLeft -= currentReadLength;
      }

      // 关闭句柄释放内存
      fs.closeSync(targetFile);
      resourceManager.closeRawFd('video.mp4');

      console.info(`[CastDemo] 视频精准释放成功! 真实大小: ${rawFd.length} 字节`);

      // 刷新UI状态
      this.isFileReady = true;
      this.uiTips = '视频文件已就绪';

    } catch (err) {
      console.error(`复制视频失败: ${JSON.stringify(err)}`);
      this.uiTips = '文件准备失败，请检查rawfile目录';
    }
  }

  getLocalIp(): string {
    try {
      let ipInfo = wifiManager.getIpInfo();
      let ip = ipInfo.ipAddress;
      return ((ip >> 24) & 0xFF) + '.' +
        ((ip >> 16) & 0xFF) + '.' +
        ((ip >> 8) & 0xFF) + '.' +
        (ip & 0xFF);
    } catch (e) {
      console.error(`获取IP失败: ${JSON.stringify(e)}`);
      return '127.0.0.1';
    }
  }

  startCasting() {
    // 双重校验，增加健壮性
    if (!this.isFileReady) return;

    // 启动本地HTTP服务
    this.videoServer?.start();

    // 获取本机IP拼接URL
    let localIp = this.getLocalIp();
    let videoUrl = `http://${localIp}:8080/video.mp4`;
    console.info(`[CastDemo] 生成的播放链接为: ${videoUrl}`);

    // 将videoUrl传给投屏SDK进行投屏
    // ...
  }

  build() {
    Column({ space: 20 }) {
      // 状态提示文本
      Text(this.uiTips)
        .fontSize(16)
        .fontColor(this.isFileReady ? Color.Green : Color.Grey)
        .margin({ top: 50 })

      Button('启动本地服务并投屏')
        .onClick(() => {
          this.startCasting();
        })
        .width('80%')
        // 核心交互：只有当文件复制完成后，按钮才可用
        .enabled(this.isFileReady)
        // 利用透明度区分可用/不可用状态
        .opacity(this.isFileReady ? 1.0 : 0.5)
    }
    .width('100%')
    .height('100%')
    // 居中对齐
    .justifyContent(FlexAlign.Center)
  }
}
```

HarmonyOS API10提供了TCPSocketServer类，包含了如下几个关键接口：

* 监听方法，绑定IP地址和端口，端口可以指定或由系统随机分配。成功调用该方法后，[TCPSocketServer](../harmonyos-references/js-apis-socket.md#tcpsocketserver10)对象监听并接收与此套接字建立的TCPSocket连接。

  ```screen
  listen(address: NetAddress): Promise<void>
  ```
* 订阅TCPSocketServer的连接事件，在新的客户端套接字连接上以后，会触发callback回调，在回调中包含TCPSocketConnection对象，该对象就表示TCPSocket客户端与服务端的连接。

  on(type: 'connect', callback: Callback<TCPSocketConnection>): void

TCPSocketConnection是服务端和客户端通讯的基础。

* 提供了发送数据到客户端的方法：send(options: TCPSendOptions): Promise<void>
* 订阅客户端消息接收的事件：on(type: 'message', callback: Callback<SocketMessageInfo>): void在这个事件的callback回调里，包含了SocketMessageInfo参数，该参数的属性message就是客户端发送过来的消息。

新增以下关键接口：

* [wifiManager.getIpInfo](../harmonyos-references/js-apis-wifimanager.md#wifimanagergetipinfo)：获取本机IPV4信息，返回IpInfo对象。
* [resourceManager.getRawFd](../harmonyos-references/js-apis-resource-manager.md#getrawfd9)：获取rawfile文件所在HAP的文件描述符，使用完毕后需调用closeRawFd关闭。
* [fs.readSync](../harmonyos-references/js-apis-file-fs.md#readsync)：同步读取文件数据，支持指定偏移量和读取长度。
