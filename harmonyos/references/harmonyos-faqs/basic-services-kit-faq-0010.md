---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/basic-services-kit-faq-0010
title: 上传下载选型与任务管理常见问题
breadcrumb: FAQ > 系统开发 > 基础功能 > 基础服务（Basics Service） > 常见问题 > 上传下载选型与任务管理常见问题
category: harmonyos-faqs
scraped_at: 2026-12-26T07:54:42+08:00
doc_updated_at: 2026-12-25
content_hash: sha256:459a5d22801d0c95c51477ef0e2d0a32fb315e11de5a596d7ad3264924ecf0a7
---

**Q：如何使用request.uploadFile接口上传多个文件以及注意事项有哪些？**

**A**：使用[request.uploadFile](../harmonyos-references/js-apis-request.md#requestuploadfile9-1)接口上传文件时，通过设置[UploadConfig](../harmonyos-references/js-apis-request.md#uploadconfig)中的files参数即可实现多文件上传。上传多个文件时会发起多次请求，每个文件上传完都会触发一次[on('headerReceive')](../harmonyos-references/js-apis-request.md#onheaderreceive7)响应事件。

常见注意事项如下：

* [UploadConfig](../harmonyos-references/js-apis-request.md#uploadconfig)中的files参数中的uri仅支持"internal://cache/"，即调用方（传入的context）对应的缓存路径。
* 若后台服务将接收文件参数设置为"MultipartFile"类型，可以使用[request.agent.create](../harmonyos-references/js-apis-request.md#requestagentcreate10)接口，将[request.agent.Config](../harmonyos-references/js-apis-request.md#requestagentconfig10)里的multipart参数设置为true进行多文件上传。

除上述方法外，常见其他多文件上传方法有：

* 使用ohos.net.http模块，通过设置multiFormDataList参数进行多个文件列表上传，参考示例：[完整示例](../harmonyos-references/js-apis-http.md#完整示例)。

**Q：@ohos.request和rcp都有上传下载功能，两者的上传下载功能有什么区别？**

**A**：rcp和request都有上传下载功能，但有以下区别：

| 特性 | @ohos.request | rcp |
| --- | --- | --- |
| 多文件支持 | 支持批量上传 | 仅单文件 |
| 后台传输 | 支持后台任务 | 仅前台运行 |
| 断点续传 | 自动处理 | 需手动实现 |
| 流式传输支持 | 不支持 | 支持 |
| 自定义协议 | 不支持 | 支持 |
| 自定义证书 | 不支持 | 支持 |
| 跨设备通信 | 不支持 | 支持 |
| 使用代理 | 不支持 | 支持 |

**Q：发起多个请求时，使用rcp.createSession与http.createhttp()的区别是什么？**

**A**：具体说明如下：

* 使用rcp.createSession与http.createhttp()的区别：
  1. rcp库请求发送能力与HTTP一致，两者使用底层库能力不同（HTTP底层使用为libcurl，rcp库底层由内部开发封装），两类型库相比较rcp上具备较好的演进性，可实现自定义证书校验，场景化传输API、服务器身份校验、NTLM校验、数字签名校验等场景能力。
  2. HTTP请求没有session，如果需要用到session，只能用rcp请求了，rcp请求的session是可以复用的session。
* rcp请求相关问题：
  1. [rcp.createSession](../harmonyos-references/remote-communication-rcp.md#createsession)创建的session可以用于发送多个网络请求，可以复用。
  2. 当用户的证书发生变化时，确实可能需要重新创建session。这是因为session可能会缓存一些认证信息，如果证书改变，这些缓存的信息可能变得无效。建议在检测到用户证书变化时，注销现有的session并重新创建一个新的session。
  3. 当网络请求出现异常时，是否需要重新创建session取决于异常的性质。如果异常是由网络问题或其他临时问题引起的，可以首先尝试重新发送请求。只有当session本身可能已损坏（例如，收到了无法恢复的错误响应）时，才需要考虑重新创建session。

**Q：当有上传下载需求时，如何选择@ohos.request和rcp？**

**A**：适用场景如下：

* @ohos.request（上传下载）适用场景：需后台下载、断点续传、多文件上传、大文件上传、快速实现HTTP上传下载可选@ohos.request实现。
* rcp适用场景：需快速实现单文件传输或流式处理、自定义协议、证书校验、跨设备通信或高性能传输可选rcp实现。

**Q：多文件上传场景下使用[request.uploadFile](../harmonyos-references/js-apis-request.md#requestuploadfile9-1)，后台服务未收到文件，如何排查？**

**A**：排查步骤如下：

* 检查是否调用request.uploadFile时，文件不存在于应用缓存文件路径下。
* 检查是否UploadConfig配置参数中文件的uri不是"internal://cache/"的形式。
* 检查是否后台服务将接收文件参数设置为"MultipartFile[] file"，如果后端服务接口定义接收文件参数设置为"MultipartFile[] file"，则不应使用request.uploadFile，可以使用[request.agent.create](../harmonyos-references/js-apis-request.md#requestagentcreate10)或者三方库[@ohos/axios](https://ohpm.openharmony.cn/#/cn/detail/@ohos%2Faxios)进行多文件上传。

**Q：使用request.agent下载文件过程中因为网络问题或者手动停止后，使用request.agent.Task.resume()无法继续下载，使用request.agent.Task.start()会重新开始下载，不能从中断的进度继续下载，如何解决？**

**A**：处理步骤如下：

1. 任务中断后使用request.agent.show()接口查询传输中断的任务信息，记录文件的断点进度和文件路径；从中断的任务Task中获取配置信息，用于创建一个新的下载任务，下载断点后的文件：修改文件下载时的起点位置为断点进度位置，修改存储路径。

   ```ts
   Continue() {
       request.agent.show(this.downloadTask!.tid, (err: BusinessError, taskInfo: request.agent.TaskInfo) => {
         if (err) {
           console.error(`Failed to show a upload task, Code: ${err.code}, message: ${err.message}`);
           return;
         }
         this.oldFileLen = taskInfo.progress.processed;
         let config = this.downloadTask!.config;
         this.oldFilePath = config.saveas!;
         config.begins = taskInfo.progress.processed;
         config.saveas = `${config.saveas}.1`;
         request.agent.create(this.context, config)
           .then((task: request.agent.Task) => {
             this.downloadTask = task;
             this.InitEvent(task);
             task.start((err: BusinessError) => {
               if (err) {
                 console.error(`Start failed: ${err.message}`);
                 return;
               }
               console.info(`Succeeded in starting task. tid: ${task.tid}`);
               this.progressInfo = '下载已启动';
             });
           })
           .catch((err: BusinessError) => {
             console.error(`Create failed: ${err.message}`);
           });
       });
     }
   ```
2. 在新的下载任务完成后，将断点前的文件和断点后的临时文件拼接，获取拼接后最终文件的哈希值，检测文件完整性。

   ```ts
   setFile(length: number) {
       let oldFile: fs.File | undefined = undefined;
       let newFile: fs.File | undefined = undefined;
       try {
         oldFile = fs.openSync(this.oldFilePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
         newFile = fs.openSync(this.downloadTask?.config.saveas, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
         let bufsize = 4096;
         let buf = new ArrayBuffer(bufsize);
         let len = 0;
         let fileOffset = 0;
         len = fs.readSync(newFile.fd, buf, { offset: fileOffset, length: bufsize });
         while (len) {
           fs.writeSync(oldFile.fd, buf, { offset: this.oldFileLen + fileOffset, length: len });
           fileOffset += len;
           if ((length - fileOffset) < bufsize) {
             bufsize = length - fileOffset;
           }
           len = fs.readSync(newFile.fd, buf, { offset: fileOffset, length: bufsize });
         }
         hash.hash(this.oldFilePath, 'sha256').then((str: string) => {
           this.promptAction.showToast({
             message: `下载完成,文件哈希值${str}`
           });
           console.info('calculate file hash succeed:' + str);
         }).catch((err: BusinessError) => {
           console.error(`calculate file hash failed with error message: ${err.message}, error code: ${err.code}`);
         });
       } catch (error) {
         console.error(`getRawFdSync failed, error code: ${error.code}, message: ${error.message}.`);
       } finally {
         if (newFile) {
           fs.close(newFile.fd);
         }
         if (oldFile) {
           fs.close(oldFile.fd);
         }
       }
     }
   ```

完整示例代码参考如下：

```ts
import { BusinessError, request } from '@kit.BasicServicesKit';
import { common } from '@kit.AbilityKit';
import { fileIo as fs, hash } from '@kit.CoreFileKit';
import { PromptAction } from '@kit.ArkUI';

@Entry
@Component
struct RequestAgentDemo {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  @State taskIds: string[] = [];
  promptAction: PromptAction = this.getUIContext().getPromptAction();

  aboutToAppear(): void {
    let filter: request.agent.Filter = {
      action: request.agent.Action.DOWNLOAD
    };
    request.agent.search(filter).then((data: Array<string>) => {
      this.addTaskId(data);
    }).catch((err: BusinessError) => {
      console.error(`Failed to search a upload task, Code: ${err.code}, message: ${err.message}`);
    });
  }

  addTaskId(data: Array<string>) {
    for (let i = 0; i < data.length; i++) {
      this.taskIds.push(data[i]);
    }
  }

  build() {
    Column({ space: 20 }) {
      Row({ space: 10 }) {
        Button('创建任务')
          .onClick(() => {
            let fileName = `XXX`; //需要替换为开发者需要的资源名称
            // 配置对象
            let config: request.agent.Config = {
              action: request.agent.Action.DOWNLOAD,
              url: 'https://XXX', //需要替换为开发者需要的资源链接
              mode: request.agent.Mode.FOREGROUND,
              overwrite: true,
              method: 'POST',
              title: fileName,
              begins: 0,
              saveas: `XXXXXXXX`//需要替换为开发者需要的资源保存路径
            };
            request.agent.create(this.context, config)
              .then((task: request.agent.Task) => {
                this.taskIds.push(task.tid);
                task.start((err: BusinessError) => {
                  if (err) {
                    console.error(`Start failed: ${err.message}`);
                    return;
                  }
                  console.info(`Succeeded in starting task. tid: ${task.tid}`);
                });
              })
              .catch((err: BusinessError) => {
                console.error(`Create failed: ${err.message}`);
              });
          });
      }
      .justifyContent(FlexAlign.Center)
      .width('100%');

      List({ space: 10 }) {
        ForEach(this.taskIds, (item: string) => {
          ObjectBuild({ taskId: item });
        }, (item: string) => item);
      }
      .alignListItem(ListItemAlign.Center)
      .width('98%');
    }
    .alignRules({
      center: { anchor: '__container__', align: VerticalAlign.Top },
      middle: { anchor: '__container__', align: HorizontalAlign.Center }
    })
    .height('100%')
    .width('100%');
  }
}

@Component
struct ObjectBuild {
  context = this.getUIContext().getHostContext() as common.UIAbilityContext;
  promptAction: PromptAction = this.getUIContext().getPromptAction();
  taskId: string = '';
  @State downloadTask: request.agent.Task | null = null;
  oldFileLen: number = 0;
  oldFilePath: string = '';
  @State downloadState: request.agent.State = 0;
  @State progress: number = 0;
  @State progressInfo: string = '';
  @State downloadName: string = '';

  aboutToAppear(): void {
    request.agent.show(this.taskId, (err: BusinessError, taskInfo: request.agent.TaskInfo) => {
      if (err) {
        console.error(`Failed to show a upload task, Code: ${err.code}, message: ${err.message}`);
        return;
      }
      this.downloadName = taskInfo.title;
      this.progress =
        (taskInfo.progress.processed + this.oldFileLen) / (taskInfo.progress.sizes[0] + this.oldFileLen) * 100;
      this.downloadState = taskInfo.progress.state;
    });
    request.agent.getTask(this.context, this.taskId)
      .then((task: request.agent.Task) => {
        this.downloadTask = task;
        this.oldFileLen = task.config.begins!;
        // 注册监听
        this.InitEvent(task);
      })
      .catch((err: BusinessError) => {
        console.error(`Create failed: ${err.message}`);
      });
  }

  build() {
    Row() {
      Column() {
        Row() {
          Text(this.downloadName)
            .fontSize(16)
            .textAlign(TextAlign.Center);
          Text(this.progressInfo)
            .fontSize(16)
            .textAlign(TextAlign.Center);
        }
        .alignItems(VerticalAlign.Center)
        .justifyContent(FlexAlign.SpaceBetween)
        .width('100%');

        Progress({ value: this.progress, total: 100, type: ProgressType.Linear })
          .style({ strokeWidth: 10, enableSmoothEffect: true })
          .margin({ top: 3 });

        Row() {
          Button('断点续传')
            .onClick(() => {
              request.agent.show(this.taskId, (err: BusinessError, taskInfo: request.agent.TaskInfo) => {
                if (err) {
                  console.error(`Resume failed: ${err.message}`);
                }
                this.downloadState = taskInfo.progress.state;
                if (this.downloadState === request.agent.State.STOPPED ||
                  this.downloadState === request.agent.State.FAILED) {
                  this.Continue();
                }
              });

            });
          Button('暂停下载')
            .onClick(() => {
              if (!this.downloadTask) {
                return;
              }
              this.downloadTask.pause((err: BusinessError) => {
                if (err) {
                  this.promptAction.showToast({
                    message: `Resume failed: ${err.message}`
                  });
                  console.error(`Resume failed: ${err.message}`);
                } else {
                  console.info('Succeeded in resuming task.');
                  this.progressInfo = '暂停下载';
                }
              });
            });
          Button('恢复下载')
            .onClick(() => {
              if (!this.downloadTask) {
                return;
              }
              this.downloadTask.resume((err: BusinessError) => {
                if (err) {
                  console.error(`Resume failed: ${err.message}`);
                  this.promptAction.showToast({
                    message: `Resume failed: ${err.message}`
                  });
                } else {
                  console.info('Succeeded in resuming task.');
                  this.progressInfo = '下载中';
                }
              });
            })
            .background();
        }
        .margin({ top: 3 })
        .width('100%')
        .alignItems(VerticalAlign.Center)
        .justifyContent(FlexAlign.SpaceBetween);
      }.width('90%')
      .justifyContent(FlexAlign.Start)
      .alignItems(HorizontalAlign.Center);
    };
  }
  Continue() {
    request.agent.show(this.downloadTask!.tid, (err: BusinessError, taskInfo: request.agent.TaskInfo) => {
      if (err) {
        console.error(`Failed to show a upload task, Code: ${err.code}, message: ${err.message}`);
        return;
      }
      this.oldFileLen = taskInfo.progress.processed;
      let config = this.downloadTask!.config;
      this.oldFilePath = config.saveas!;
      config.begins = taskInfo.progress.processed;
      config.saveas = `${config.saveas}.1`;
      request.agent.create(this.context, config)
        .then((task: request.agent.Task) => {
          this.downloadTask = task;
          this.InitEvent(task);
          task.start((err: BusinessError) => {
            if (err) {
              console.error(`Start failed: ${err.message}`);
              return;
            }
            console.info(`Succeeded in starting task. tid: ${task.tid}`);
            this.progressInfo = '下载已启动';
          });
        })
        .catch((err: BusinessError) => {
          console.error(`Create failed: ${err.message}`);
        });
    });
  }

  setFile(length: number) {
    let oldFile: fs.File | undefined = undefined;
    let newFile: fs.File | undefined = undefined;
    try {
      oldFile = fs.openSync(this.oldFilePath, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
      newFile = fs.openSync(this.downloadTask?.config.saveas, fs.OpenMode.CREATE | fs.OpenMode.READ_WRITE);
      let bufsize = 4096;
      let buf = new ArrayBuffer(bufsize);
      let len = 0;
      let fileOffset = 0;
      len = fs.readSync(newFile.fd, buf, { offset: fileOffset, length: bufsize });
      while (len) {
        fs.writeSync(oldFile.fd, buf, { offset: this.oldFileLen + fileOffset, length: len });
        fileOffset += len;
        if ((length - fileOffset) < bufsize) {
          bufsize = length - fileOffset;
        }
        len = fs.readSync(newFile.fd, buf, { offset: fileOffset, length: bufsize });
      }
      hash.hash(this.oldFilePath, 'sha256').then((str: string) => {
        this.promptAction.showToast({
          message: `下载完成,文件哈希值${str}`
        });
        console.info('calculate file hash succeed:' + str);
      }).catch((err: BusinessError) => {
        console.error(`calculate file hash failed with error message: ${err.message}, error code: ${err.code}`);
      });
    } catch (error) {
      console.error(`getRawFdSync failed, error code: ${error.code}, message: ${error.message}.`);
    } finally {
      if (newFile) {
        fs.close(newFile.fd);
      }
      if (oldFile) {
        fs.close(oldFile.fd);
      }
    }
  }
  InitEvent(task: request.agent.Task) {
    task.on('progress', (progress) => {
      this.progress = (progress.processed + this.oldFileLen) / (progress.sizes[0] + this.oldFileLen) * 100;
      this.downloadState = progress.state;
      if (progress.state === request.agent.State.RUNNING) {
        this.progressInfo = '下载中';
      } else if (progress.state === request.agent.State.PAUSED) {
        this.progressInfo = '暂停下载';
      }
      console.info(`Succeeded get progress：${progress}`);
    });
    task.on('completed', (progress) => {
      this.progressInfo = '下载完成';
      this.progress = (progress.processed + this.oldFileLen) / (progress.sizes[0] + this.oldFileLen) * 100;
      this.downloadState = progress.state;
      if (this.oldFileLen > 0) {
        this.setFile(progress.processed);
      } else {
        hash.hash(this.downloadTask?.config.saveas, 'sha256').then((str: string) => {
          this.promptAction.showToast({
            message: `下载完成,文件哈希值${str}`
          });
          console.info('calculate file hash succeed:' + str);
        }).catch((err: BusinessError) => {
          console.error(`calculate file hash failed with error message: ${err.message}, error code: ${err.code}`);
        });
      }
      this.downloadTask = null; // 下载完重置
    });
    task.on('failed', (err) => {
      this.progressInfo = '下载失败';
      this.promptAction.showToast({
        message: `下载失败: ${JSON.stringify(err)}`
      });
    });
    task.on('pause', (progress) => {
      this.progressInfo = '暂停下载';
      this.downloadState = progress.state;
    });
  }
}
```

**Q：使用request.agent.show接口获取中断的任务信息，应用进程被杀死后重新进入还能获取到吗？还能断点续传吗？**

**A**：[request.agent](../doccenter-references/api/js-apis-request.md#requestagentmode10)创建的任务支持后台模式（mode: request.agent.Mode.BACKGROUND），任务由系统服务托管，而非应用进程本身。即使应用进程被杀死，任务信息仍然保存在系统侧，重新进入应用后可以通过任务ID查询恢复。建议使用pause()而非stop()暂停任务，因为stop()后任务会有被系统清理的风险。

**Q：request.agent内部是否有并发处理？一次性传入100个任务，下载器会如何处理？**

**A**：request.agent底层已实现多线程处理，可以自行处理多文件下载的并发需求，无需额外使用[TaskPool](../harmonyos-guides/taskpool-introduction.md)。单个应用运行中的后台任务（完成、失败、删除之外的状态）最多支持1000个，100个任务可以正常下载。大量并发任务会占用网络带宽和系统资源，建议根据实际场景合理控制并发数。

**Q：通过下载器下载文件，能否获取DNS解析后的IP地址、HTTP协议版本、DNS解析时间等数据？**

**A**：request.agent当前无法获取DNS解析后的IP地址、HTTP协议版本、DNS解析耗时等底层网络链路数据。这些属于网络传输层的详细信息，request.agent作为上层下载接口，并未暴露这些底层数据。

**Q：断点续传complete后，若不执行文件拼接方法，多次下载才完成的文件是否完整？拼接方法是否只是通过哈希值校验文件完整性？**

**A**：通过[request.agent.create](../harmonyos-references/js-apis-request.md#requestagentcreate10)创建新任务续传时，需要修改存储路径保存断点后的临时文件，并将断点前的文件和断点后的临时文件拼接，否则下载完成的文件不完整。setFile()方法的作用是将断点前的文件和断点后的临时文件拼接，并获取拼接后最终文件的哈希值来检测文件完整性。

**Q：第二次下载是否会自动下载到原缓存路径并自动拼接成完整文件？**

**A**：通过request.agent.Task.resume()恢复被暂停的任务，或通过request.agent.Task.start()启动被停止的任务，均会自动下载到原缓存路径并自动拼接成一个完整文件。

**Q：上传文件时需要支持断点续传，request.uploadFile不支持断点续传且只能上传缓存目录中的文件，是否有其他推荐方案？**

**A**：可以通过RCP实现文件上传断点续传功能，参考[RcpFileTransfer](https://gitcode.com/HarmonyOS_Samples/RcpFileTransfer)示例。

**Q：request.agent.create下载大文件时报错"Some other error occured"如何处理？**

**A**：该错误通常由HTTP响应体在传输过程中被截断导致，服务端提前关闭连接或网络中断造成数据传输不完整。建议配置begins参数启用断点续传，从已下载位置继续下载。确认服务端支持HTTP Range请求，可通过检查响应头中是否包含Accept-Ranges: bytes来验证。在on('failed')回调中增加重试机制，对网络不稳定场景自动重试：

```ts
// task为已创建的下载任务，context为UIAbilityContext
const MAX_RETRY = 3;
let retryCount = 0;

task.on('failed', async () => {
  try {
    let taskInfo = await request.agent.show(context, task.tid);
    console.error(`Download failed, reason: ${taskInfo.reason}, faults: ${taskInfo.faults}`);
    if (taskInfo.reason === 'Some other error occured' && retryCount < MAX_RETRY) {
      retryCount++;
      console.info(`Retrying download (${retryCount}/${MAX_RETRY})...`);
      // 重新创建任务，可配置断点续传从已下载位置继续
      let newTask = await request.agent.create(context, retryConfig);
      newTask.start();
    }
  } catch (error) {
    console.error(`Failed to get task detail: ${(error as BusinessError).code}`);
  }
});
```

同时排查服务端是否对大文件下载设置了超时时间，确认设备网络连接稳定且未开启VPN。

**Q：request.agent.create创建并开始下载任务，关闭app，为什么下载任务会继续下载不会停止？完成下载时，手机推送中心会有成功的通知，是否可以不发送该通知？尝试设置gauge参数，但无法达到预期效果。**

A：[mode](../harmonyos-references/js-apis-request.md#requestagentmode10)设置为前台任务时，在终止app或应用切后台一段时间后会失败/暂停，不会立即停止。

前台任务不显示在通知栏，对于后台任务默认会显示在通知栏，设置[gauge](../harmonyos-references/js-apis-request.md#requestagentconfig10)仅可控制后台任务的过程进度通知策略，但任务完成和失败时一定会显示，保证用户知道最后任务结果，及时做出相关处理。

可以使用[request](../harmonyos-references/js-apis-request.md)替代request.agent进行下载，避免系统默认的下载结果通知。

**Q：request.agent如何将后台下载修改为前台下载？**

A：将request.agent.config中的mode参数设置为FOREGROUND即可。
