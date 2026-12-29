---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-file-transmission-based-on-sfft
title: 基于SFFT的大文件高速并发传输
breadcrumb: 最佳实践 > 网络 > 基于SFFT的大文件高速并发传输
category: best-practices
scraped_at: 2026-12-29T10:56:49+08:00
doc_updated_at: 2026-12-28
content_hash: sha256:0049c9ba48c21205d967e66ec58dcd1980f2f862cced14e6956e445f2b04b169
---

## 概述

文件传输（包括上传和下载）是应用程序中极为常见的功能。然而，当应用使用HTTP协议传输长视频、数据集、压缩包等通常超过100MB的大文件时，由于网络不稳定等因素，传输过程可能会耗时较长或直接失败。因此，针对大文件传输的性能优化尤为必要，开发者需要采用特定的策略来确保传输的高效性和可靠性。

目前，super\_fast\_file\_trans（以下简称SFFT）库提供了针对大文件传输过程中的多线程下载、分片上传、断点续传、断点续下及自动重试等特性的完整封装，帮助开发者快速实现大文件传输场景，提高开发效率，开发者可参考[super\_fast\_file\_trans](https://gitcode.com/openharmony-sig/super_fast_file_trans)进行安装配置与快速上手。下文将以上述SFFT支持的各个特性为例，介绍SFFT的使用。

## 多线程下载

### 场景描述

多线程下载是一种通过同时开启多个线程，并行下载文件不同部分的文件传输特性，能够充分利用带宽资源，显著提升下载速度，尤其适用于下载大文件或在网络带宽受限的环境下下载文件。其核心原理是将文件分割为多个小块，由多个线程同时下载这些部分，并发写入到本地文件中，从而实现高效、稳定的下载。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/GOGNEdD1Qfa31qhXd5WqIw/en-us_image_0000003600141437.png?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=F24F055C603BC4BA129CBBDED2F31F92085032CE8D0207EBAEBCF4A31D890B34)

### 实现原理

SFFT基于[@ohos.taskpool (启动任务池)](../harmonyos-references/js-apis-taskpool.md)和[rcp（数据请求）](../harmonyos-references/remote-communication-rcp.md)实现了多线程下载，实现流程如下：

当使用多线程下载时：

1. 对于每一个下载任务，SFFT都会在正式下载前发送一个“试连”请求。请求使用RCP的[fetch()](../harmonyos-references/remote-communication-rcp.md#fetch)接口发送，使用的HTTP请求方法为“HEAD”，该请求仅用于获取文件资源的元数据而不会获取实际文件数据。
2. 当试连成功后，SFFT会从HEAD请求响应头中的“content-length”字段中获取文件大小，并根据开发者设置的下载策略将远端文件分成包含起始字节和结束字节的若干个数据块。
3. 对于每一个块，SFFT都会向TaskPool的[TaskGroup](../harmonyos-references/js-apis-taskpool.md#taskgroup10)中添加一个请求任务，该请求任务请求头中的[transferRange](../harmonyos-references/remote-communication-rcp.md#transferrange)字段与文件块中的起始字节和结束字节相对应，在HTTP请求中，transferRange的值会被转为HTTP请求中的Range请求头字段。
4. SFFT使用TaskPool的[taskpool.execute()](../harmonyos-references/js-apis-taskpool.md#taskpoolexecute)接口启用多个线程并发执行TaskGroup中的任务，获取服务端文件数据。
5. 通过指定RCP的[Request](../harmonyos-references/remote-communication-rcp.md#request)的[ResponseBodyDestination](../harmonyos-references/remote-communication-rcp.md#responsebodydestination)字段中数据流的写入位置和偏移量，将每个线程请求获取的传输数据并发写入到本地的同一文件中。

### 开发步骤

**说明** 

SFFT三方库使用RCP发送HTTP请求，因此使用了以下权限。权限设置详情参考[开发准备](../harmonyos-guides/remote-communication-preparations.md)。

* ohos.permission.INTERNET：允许应用访问互联网。
* ohos.permission.GET\_NETWORK\_INFO：允许应用获取数据网络信息。

以下代码默认应用已经安装并导入了SFFT三方库，详细的三方库安装教程可以参考“[如何使用ohpm引入三方库](../harmonyos-faqs/faqs-command-line-tool-13.md)”。

* 下载初始化。

  ```typescript
  await DownloadManager.getInstance().init(context);
  ```
* 开发者开启多线程下载，并指定使用的线程数。

  ```typescript
  let downloadConfig: DownloadConfig = {
    url: this.url, // URL of the remote file.
    fileName: this.fileName, // Local file name.
    concurrency: this.concurrency, // Number of download threads. The value is an integer ranging from 1 to 8.
    // ...
  };
  // Create a download task, with downloadListener specified as an optional callback.
  const downloadTask = DownloadManager.getInstance().createDownloadTask(downloadConfig, downloadListener);
  if (downloadTask === undefined) {
    hilog.error(0x0000, 'DownloadItem', 'create download task failed');
    return;
  }
  this.downloadInstance = downloadTask;
  // ...
  await this.downloadInstance?.start(); // Enable multi-threaded download.
  ```
* 当开发者未指定下载线程数（concurrency）时，SFFT会根据试连响应中的文件大小信息自动计算启用的线程数。详情可见[super\_fast\_file\_trans](https://gitcode.com/openharmony-sig/super_fast_file_trans)。

### 实现效果

当使用SFFT进行大文件多线程下载时，下载速率相比于单线程下的普通下载，可以得到明显地提升。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/3Y5Ew0sCQIuAwSKlTpyHkQ/en-us_image_0000003600199979.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=FB5158B6CE656724221C902F20C43A5201D85123292DCB31E13D0A76A68546B2)

## 分片上传

### 场景描述

分片上传是一种将本地大文件分成多个小块（分片）后，分别上传的特性，可提升传输效率并减少网络波动的影响。若某个分片上传失败，只需重传该分片，无需重新上传整个文件。结合断点续传技术，即使传输被中断也能继续上传，确保上传过程的稳定性，特别适合复杂的网络环境。分片上传需要服务端支持将多个小文件合并成完整文件。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/24/v3/vP3I5W7DSm-FnICmcvGKkA/en-us_image_0000003600081491.png?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=A724AB0EAFE9E42DF4C4E6EC245CCAAC60C127C40662D19CFE4C7F9AF26370F5)

### 实现原理

SFFT基于RCP实现了分片上传，实现步骤如下：

1. 对于每一个上传任务，SFFT会先使用[fileIo.createStream()](../harmonyos-references/js-apis-file-fs.md#fileiocreatestream)创建一个基于本地文件路径的文件流。
2. 根据分片策略，SFFT会将本地文件分成若干个小块（分片），并创建与分片数量对等的Promise请求，每个Promise将计算对应分片在文件中的字节偏移量，使用Stream对象的[fileIo.read()](../harmonyos-references/js-apis-file-fs.md#fileioread)接口读取对应的分片数据。
3. SFFT控制Promise的并发度，使用RCP的[fetch()](../harmonyos-references/remote-communication-rcp.md#fetch)接口并发发送上传请求。

### 开发步骤

* 上传初始化。

  ```typescript
  await UploadManager.getInstance().init(context);
  ```
* 开发者主动启用分片上传，并设置了分片大小。

  ```typescript
  let uploadConfig: UploadConfig = {
    url: this.isChunk ? CONSTANTS_CONFIG.urls.chunkUploadUrl :
         CONSTANTS_CONFIG.urls.ordinaryUploadUrl, // URL of the upload request
    filePath: this.filePath, // Local file path.
    // Enable chunk upload by setting isChunk to true, which also activates download functionality.
    isChunk: this.isChunk,
    chunkSize: 1024 * 1024 * 10, // Set chunk size to 10MB. This field is effective only when isChunk is set to true.
  // ...
  };
  // Create a upload task, with uploadListener specified as an optional callback.
  const uploadTask = UploadManager.getInstance().createUploadTask(uploadConfig, uploadListener);
  if (uploadTask === undefined) {
    hilog.error(0x0000, 'UploadItem', 'create upload task failed');
    return;
  }
  this.uploadInstance = uploadTask;
  // ...
  await this.uploadInstance?.start(); // Enable chunk upload.
  ```
* 当开发者开启分片上传（isChunk），但并未设置分片大小（chunkSize）时，SFFT会根据本地待上传文件的大小采用默认策略自动计算分片大小，详情可见[super\_fast\_file\_trans](https://gitcode.com/openharmony-sig/super_fast_file_trans)。

### 实现效果

当使用SFFT进行大文件分片上传时，上传速率相比于不使用分片上传，可以得到明显地提升。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/2wG0qfIJRW6hKz2dme4vmw/en-us_image_0000003600141438.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=5AF4B43C3D5AD2DFB8005D7273A3D4DC883B7907A7A0575C6CFD39BBBE857469)

## 断点续传/断点续下

### 场景描述

断点续传/断点续下是指在文件下载或上传过程中，因网络中断、程序崩溃等异常导致传输中断后，应用能够从中断处继续传输剩余文件数据的特性。

这一特性尤其适用于大文件传输场景。在数据传输过程中，应用会周期性地自动保存断点信息，以应对突发中断。当应用再次恢复到正常运行状态时，即可从本地读取断点信息，继续传输文件的剩余部分。这种传输方式能有效应对网络不稳定的问题，减少因网络波动而造成的传输失败，节省流量消耗，为用户提供流畅、可靠的传输体验。

### 实现原理

**断点续下**

在SFFT中，断点续下基于上述多线程下载原理，结合关系型数据库[@ohos.data.relationalStore (关系型数据库)](../harmonyos-references/js-apis-data-relationalstore.md)实现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6d/v3/lsY5bWS_TxyjLPOAkbvqEQ/en-us_image_0000003600199980.png?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=03182C4E319B9EFBBBE12267046E6B77D81C083856310CAA8A7646F565C1A01D)

当使用断点续下时：

1. 对于每个下载任务，为记录完整的下载任务信息，SFFT会调用RDB接口在本地持久化保存完整的任务信息，任务信息包括：任务ID、下载URL、文件名、下载到的文件路径、使用的线程数等。
2. 对于每个下载任务，为记录每个线程的下载状况，SFFT会调用RDB接口在本地持久化保存与使用线程数数量相等的“块信息”，每个块信息包括：块ID、对应的任务ID、块序号、该块在完整文件中的起始字节偏移、当前已下载的字节偏移、该块需要下载的完整字节大小等。
3. 在多线程下载过程中，SFFT会根据实际下载信息周期性地更新上述字段。
4. 当遇到网络中断或程序崩溃等情况，应用再恢复下载时，SFFT会从RDB数据库读取任务信息和块信息，重新设置每个线程对应请求的transferRange，从断点处继续下载。

**断点续传**

在SFFT中，断点续传基于上述分片上传原理，结合RDB实现。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/dd/v3/MZ0SBkdARVeSrlF10TyCoQ/en-us_image_0000003600081492.png?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=734070A682AF1CF56AE587D4AC3704D8FE54081BB3B130ECFE37E22C510362C5)

当使用断点续传时：

1. 对于每个上传任务，为记录完整的上传任务信息，SFFT会调用RDB接口在本地持久化保存完整的任务信息，任务信息包括：任务ID、上传URL、本地文件路径、文件哈希值、是否启用分片上传、分片大小、未成功上传的分片序号集合等。
2. 在分片上传过程中，SFFT会根据实际上传信息周期性地更新上述字段。
3. 当遇到网络中断或程序崩溃等情况，应用再恢复上传时，SFFT会从RDB数据库读取任务信息，遍历还未上传成功的分片序号集合并将这些序号对应的分片数据重新上传。

### 开发步骤

* 断点续下。

  ```typescript
  let downloadConfig: DownloadConfig = {
    url: this.url, // URL of the remote file.
    fileName: this.fileName, // Local file name.
    concurrency: this.concurrency, // Number of download threads. The value is an integer ranging from 1 to 8.
    isBreakpointResume: this.isResumable, // Enable resumable download by setting isBreakpointResume to true.
  // ...
  };
  // Create a download task, with downloadListener specified as an optional callback.
  const downloadTask = DownloadManager.getInstance().createDownloadTask(downloadConfig, downloadListener);
  if (downloadTask === undefined) {
    hilog.error(0x0000, 'DownloadItem', 'create download task failed');
    return;
  }
  this.downloadInstance = downloadTask;
  // ...
  await this.downloadInstance?.start(); // Enable multi-threaded download.
  // ...
  await this.downloadInstance?.pause(); // Pause the download manually or through other methods.
  // ...
  await this.downloadInstance?.resume(); // Resume the download.
  ```
* 断点续传。

  ```typescript
  let uploadConfig: UploadConfig = {
    url: this.isChunk ? CONSTANTS_CONFIG.urls.chunkUploadUrl :
         CONSTANTS_CONFIG.urls.ordinaryUploadUrl, // URL of the upload request
    filePath: this.filePath, // Local file path.
    // Enable chunk upload by setting isChunk to true, which also activates download functionality.
    isChunk: this.isChunk,
    chunkSize: 1024 * 1024 * 10, // Set chunk size to 10MB. This field is effective only when isChunk is set to true.
  // ...
  };
  // Create a upload task, with uploadListener specified as an optional callback.
  const uploadTask = UploadManager.getInstance().createUploadTask(uploadConfig, uploadListener);
  if (uploadTask === undefined) {
    hilog.error(0x0000, 'UploadItem', 'create upload task failed');
    return;
  }
  this.uploadInstance = uploadTask;
  // ...
  await this.uploadInstance?.start(); // Enable chunk upload.
  // ...
  await this.uploadInstance?.pause(); // Pause the upload manually or through other methods.
  // ...
  await this.uploadInstance?.resume(); // Resume the upload.
  ```

### 实现效果

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/67/v3/Or_AmXMyQBqUR4DppH63Tg/en-us_image_0000003600141439.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=32211D80912BB0BF5482CB3FCB9CB7DDE792ACE2F72E1F4935593D48BAF0949B) | ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/77/v3/_3a6XgSsT26bvg5RHbP_ig/en-us_image_0000003600199981.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=0099D1C3BDBE4C914618BAA30DDB20D2CFC357534E424960A0D6BFE20C4C607C) |

## 自动重连

### 场景描述

自动重连是指当文件传输失败时，应用根据异常类型自动尝试重新连接服务端，并继续传输文件数据的特性，目的是为了减少异常情况下的人工干预，确保任务顺利完成。该特性需要断点续下或断点续传支持。

### 实现原理

当使用自动重连时：

* 若在文件传输时遇到网络波动、服务器宕机等导致传输中断的状况，SFFT会自动捕捉到异常。
* 根据异常的类型，SFFT会自动判断是否需要自动重连，并根据开发者设置的重试间隔、重试次数，周期性地尝试发起连接请求，从断点处继续传输。

### 开发步骤

* 以文件下载为例，下面的代码使用了自动重连特性。在下载失败时，将自动尝试进行3次重连，重连间隔为2000毫秒。

  ```typescript
  let downloadConfig: DownloadConfig = {
    url: this.url, // URL of the remote file.
    fileName: this.fileName, // Local file name.
    concurrency: this.concurrency, // Number of download threads. The value is an integer ranging from 1 to 8.
    isBreakpointResume: this.isResumable, // Enable resumable download by setting isBreakpointResume to true.
    maxRetries: 3, // Set the maximum retry attempts to 3.
    retryInterval: 2000, // Set the retry interval to 2000 ms.
    // ...
  };
  // Create a download task, with downloadListener specified as an optional callback.
  const downloadTask = DownloadManager.getInstance().createDownloadTask(downloadConfig, downloadListener);
  if (downloadTask === undefined) {
    hilog.error(0x0000, 'DownloadItem', 'create download task failed');
    return;
  }
  this.downloadInstance = downloadTask;
  ```

### 实现效果

当使用SFFT进行大文件传输时，应用能在网络条件恢复时自动重新连接。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/26/v3/s1VThuOpQr-2YzfIsHpBVA/en-us_image_0000003600081493.gif?HW-CC-KV=V1&HW-CC-Date=20261229T025648Z&HW-CC-Expire=31536000000&HW-CC-Sign=A130742CB7A5C2F8CEFB9F72565D824DC5E75C8B6C2C6CB146BFC4ADB4ED246A)

## 服务端要求

### 下载文件

SFFT依赖服务端支持实现多线程下载，因此服务端需满足以下要求：

1. 服务端支持HEAD请求。
2. 服务端必须支持HTTP协议中的Range请求头，支持分块下载。该字段允许客户端在请求中指定所需数据块的字节范围，而非一次性获取整个文件。

### 上传文件

SFFT依赖服务端支持实现分片上传，因此服务端需满足以下要求：

1. 服务端必须支持“multipart/form-data”类型的请求，这种格式允许文件数据与其他表单数据在同一个HTTP请求中同时上传。
2. 服务端需要具备接收并解析分片数据的能力，能够准确提取上传请求中的表单数据（如分片内容、分片信息等），并将这些数据保存到指定的存储位置。此外，服务端还需确保分片数据的完整性和顺序性，以便能够正确合并还原为完整的文件。

## 示例代码

* [基于SFFT的大文件高速并发传输](https://gitcode.com/harmonyos_samples/SuperFastTrans)
