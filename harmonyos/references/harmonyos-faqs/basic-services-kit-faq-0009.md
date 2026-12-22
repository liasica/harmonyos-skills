---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/basic-services-kit-faq-0009
title: USB设备与串口访问报错排查常见问题
breadcrumb: FAQ > 系统开发 > 基础功能 > 基础服务（Basics Service） > 常见问题 > USB设备与串口访问报错排查常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:09:40+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:24e7269ed5da37510f94c9aa01287daf27ad5834befa34506986c9bda3f284f4
---

**Q：USB设备调用libusb库的ioctl函数进行设备读写时失败，返回错误码16，提示“文件已存在”或“资源已被占用”。**

```
ioctl(hpriv->fd, IOCTL_USBFS_SUBMITURB, urb);  // 失败，errno=16
```

涉及到接口占用部分的问题代码：

ArkTS侧USB初始化：

```ts
initUUBar(device: usbManager.USBDevice){
  if(this.usbPipe != null){
    return
  }
  this.initEndpoints(device)
  this.usbPipe = usbManager.connectDevice(device)
  usbManager.claimInterface(this.usbPipe,device.configs[0].interfaces[0])
  usbManager.setConfiguration(this.usbPipe,device.configs[0])
  usbManager.setInterface(this.usbPipe,device.configs[0].interfaces[0])
  this.usbPipeFd = usbManager.getFileDescriptor(this.usbPipe)
}
```

C++侧调用libusb库的ioctl函数进行设备读写：

```
r = ioctl(hpriv->fd, IOCTL_USBFS_SUBMITURB, urb); // 这里返回错误码16
if (r < 0) {
    free(urb);
    tpriv->urbs = NULL;
    if (errno == ENODEV)
        return LIBUSB_ERROR_NO_DEVICE;
    usbi_err(TRANSFER_CTX(transfer), "submiturb failed, errno=%d", errno); // 这里返回错误码16
    return LIBUSB_ERROR_IO;
}
```

**A：**处理方式如下：

* 使用usbManager的claimInterface方法时，系统会独占该接口。其他进程（包括使用libusb的进程）将无法再访问该接口。所以使用libusb场景，不要调用usbManager提供的claimInterface等接口，否则会造成USB服务进程占用接口，其他进程使用时会报错。

**Q：NAPI开发USB-串口应用（CH340转换），打开/dev/bus下文件提示Error: Permission denied。**

**A：**/dev下文件的读写权限不对外开放，如果需要对设备操作，可以用[usbManager.getFileDescriptor](../harmonyos-references/js-apis-usbmanager.md#usbmanagergetfiledescriptor)接口。
