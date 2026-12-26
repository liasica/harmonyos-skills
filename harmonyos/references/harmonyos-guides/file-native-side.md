---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/file-native-side
title: Native侧实现文件访问
breadcrumb: 指南 > 应用框架 > Core File Kit（文件基础服务） > 文件基础服务开发实践 > Native侧实现文件访问
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:59+08:00
doc_updated_at: 2026-12-26
content_hash: sha256:9653460033f530dc99736318978ebeffc261fedf48f5e5ac8f1821b9f930a132
---

## 概述

在对文件处理性能要求高的场景中，Native侧访问文件处理数据比在ArkTS侧操作文件（详见[应用文件访问(ArkTS)](app-file-access.md)）有更高的效率和更快的响应，例如处理大文件、复杂的文件操作以及实时通信等低时延场景。根据文件位置的不同，应用在Native侧访问文件可以分为以下两种类型：

* 类型一：访问应用沙箱内的文件进行读写操作，主要是通过沙箱路径进行访问。
* 类型二：访问系统公共目录中的文件进行读写操作，可以使用文件picker来获取文件描述符。

本文将针对这两种场景给出具体的实现方案。

## 访问应用沙箱文件

应用沙箱（详见[应用沙箱目录](app-sandbox-directory.md)）是一种以安全防护为目的的隔离机制，避免数据受到恶意路径穿越访问。在这种沙箱的保护机制下，应用可见的目录范围即为“应用沙箱目录”，沙箱中的文件就需要通过沙箱路径去进行访问。Native侧获取沙箱路径的方案有两种：

* 方案一：ArkTS侧获取沙箱路径（详见[获取应用文件路径](application-context-stage.md#获取应用文件路径)）传递给Native侧访问文件。
* 方案二：Native侧直接拼接沙箱路径（详见[应用沙箱路径和真实物理路径的对应关系](app-sandbox-directory.md#应用沙箱路径和真实物理路径的对应关系)）访问文件。

### 方案一：ArkTS侧获取沙箱路径传递给Native侧访问文件

**图 1** ArkTS侧获取沙箱路径传递给Native侧访问文件示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/l19L7aAAQHSom54aZp1Q_g/zh-cn_image_0000002843777965.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=54B7F5F2445B69339CD967344C1DF3532B71A6507F4D678A1ED6267B79FBD8A6)

**实现方案**

这里以访问沙箱文件并写入文本的场景为例，实现方案分为Native侧定义操作文件的方法和ArkTS侧调用该方法两部分。

第一部分：在Native侧定义一个方法，用于接收沙箱路径并将文本写入到文件中。

1. 通过Node-API接口将沙箱路径和要写入文本的内容传递到Native侧。

   ```cpp
   napi_get_value_string_utf8(env, argv[0], pathBuf, sizeof(pathBuf), &pathSize);
   napi_get_value_string_utf8(env, argv[1], contentsBuf, sizeof(contentsBuf), &contentsSize);
   ```
2. 通过指定的路径打开文件。

   ```cpp
   FILE *fp;
   fp = fopen(pathBuf, "w");
   ```
3. 使用C标准库的文件操作函数写入文件。

   ```cpp
   // Write a file using the file operation function of the C standard library.
   fprintf(fp, "%s", contentsBuf);
   ```
4. 完整代码如下所示：

   ```cpp
   // entry/src/main/cpp/FileAccessMethods.cpp
   static napi_value TransferSandboxPath(napi_env env, napi_callback_info info) {
       size_t argc = 2;
       napi_value argv[2] = {nullptr};
       napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr);
       // Convert the sandbox path and the contents of the text to be written into C-side variables
       // through the Node-API interface.
       size_t pathSize, contentsSize;
       char pathBuf[BUFFER_SIZE], contentsBuf[BUFFER_SIZE];
       napi_get_value_string_utf8(env, argv[0], pathBuf, sizeof(pathBuf), &pathSize);
       napi_get_value_string_utf8(env, argv[1], contentsBuf, sizeof(contentsBuf), &contentsSize);
       // Open the file through the specified path.
       snprintf(pathBuf, sizeof(pathBuf), "%s/TransferSandboxPath.txt", pathBuf);
       FILE *fp;
       fp = fopen(pathBuf, "w");
       if (fp == nullptr) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, DOMAIN, TAG, "Open file error!");
           return nullptr;
       }
       OH_LOG_Print(LOG_APP, LOG_INFO, DOMAIN, TAG, "Open file successfully!");
       // Write a file using the file operation function of the C standard library.
       fprintf(fp, "%s", contentsBuf);
       fclose(fp);
       return nullptr;
   }
   ```
5. 将该C++接口与ArkTS接口进行绑定和映射（详见[Native侧方法的实现](use-napi-process.md#native侧方法的实现)），同时在index.d.ts文件中，提供该接口方法以便于ArkTS侧调用。

   ```ts
   export const transferSandboxPath: (path: string, contents: string) => void;
   ```

第二部分：在Native侧访问沙箱文件写数据的功能实现后，在ArkTS侧调用该方法。

1. 引用Native侧相应的so库。

   ```ts
   import FileAccess from 'libfile_access.so';
   ```
2. 在ArkTS侧获取沙箱路径。

   ```ts
   private sandboxFilesDir: string = this.getUIContext().getHostContext()!.filesDir;
   ```
3. 获取到沙箱路径后，将该路径传递给Native侧，同时传递需要写入的内容。

   ```ts
   FileAccess.transferSandboxPath(this.sandboxFilesDir, content);
   ```

通过上述步骤，实现了在Native侧通过ArkTS侧传递的沙箱路径访问与操作应用沙箱文件的方案。

**效果展示**

**图 2** ArkTS侧传递沙箱路径到Native侧方案效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9e/v3/aRLT7P7DT46glFJhTBQ3ag/zh-cn_image_0000002815738176.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=0B5330E5395E2ADC9BAF4F085D177E59C29C3517C8F9634E49C6A5529D8FF615)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/SzhvLYAFQIWQbGJWlgNUQQ/zh-cn_image_0000002815578206.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=418FFF25F68547F2545B00956B0119A75B69B16D0C89B04842AA5FCBB9115BD5)

### 方案二：Native侧直接拼接沙箱路径访问文件

**图 3** Native侧直接拼接沙箱路径访问文件示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bf/v3/mvJq5CULQiq8QGl39C4LEQ/zh-cn_image_0000002843857949.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=A9ECA5393A223D834AE5093B8CF57E8599192CC835914B4645F9EFEF051BEB15)

**实现方案**

这里同样以访问沙箱文件并写入文本的场景为例，实现方案分为Native侧定义操作文件的方法和ArkTS侧调用该方法两部分。

第一部分：在Native侧定义一个方法，用于拼接沙箱路径并将文本写入到文件中。

1. 根据实际文件位置拼接沙箱路径（详见[应用沙箱路径和真实物理路径的对应关系](app-sandbox-directory.md#应用沙箱路径和真实物理路径的对应关系)）。

   ```cpp
   char pathBuf[READ_SIZE] = {0};
   strncpy(pathBuf,FILE_PATH,READ_SIZE);
   ```
2. 将要写入文本的内容通过Node-API接口传递到Native侧。

   ```cpp
   napi_get_value_string_utf8(env, argv[0], contentsBuf, sizeof(contentsBuf), &contentsSize);
   ```
3. 通过指定的路径打开文件。

   ```cpp
   // Open the file through the specified path.
   FILE *fp;
   fp = fopen(pathBuf, "w");
   ```
4. 使用C标准库的文件操作函数写入文件。

   ```cpp
   // Write a file using the file operation function of the C standard library.
   fprintf(fp, "%s", contentsBuf);
   ```
5. 完整代码如下所示：

   ```cpp
   static napi_value SplicePath(napi_env env, napi_callback_info info) {
       size_t argc = 1;
       napi_value argv[1] = {nullptr};
       napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr);
       // Splice the sandbox path according to the actual file location.
       size_t contentsSize;
       char pathBuf[READ_SIZE] = {0};
       strncpy(pathBuf,FILE_PATH,READ_SIZE);
       // Convert the contents of the text to be written into C-side variables through the Node-API interface.
       char contentsBuf[BUFFER_SIZE];
       napi_get_value_string_utf8(env, argv[0], contentsBuf, sizeof(contentsBuf), &contentsSize);
       // Open the file through the specified path.
       FILE *fp;
       fp = fopen(pathBuf, "w");
       if (fp == nullptr) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, DOMAIN, TAG, "Open file error!");
           return nullptr;
       }
       OH_LOG_Print(LOG_APP, LOG_INFO, DOMAIN, TAG, "Open file successfully!");
       // Write a file using the file operation function of the C standard library.
       fprintf(fp, "%s", contentsBuf);
       fclose(fp);
       return nullptr;
   }
   ```
6. 将该C++接口与ArkTS接口进行绑定和映射（详见[Native侧方法的实现](use-napi-process.md#native侧方法的实现)），同时在index.d.ts文件中，提供该接口方法。

   ```ts
   export const splicePath: (contents: string) => void;
   ```

第二部分：Native侧访问沙箱文件写数据的功能实现后，在ArkTS侧调用该方法。

1. 引用Native侧相应的so库。

   ```ts
   import FileAccess from 'libfile_access.so';
   ```
2. 在ArkTS侧调用该接口实现文件写入的操作。

   ```ts
   FileAccess.splicePath(content);
   ```

通过上述步骤，实现了在Native侧通过拼接沙箱路径访问与操作应用沙箱文件的方案。

**效果展示**

**图 4** Native侧拼接沙箱路径方案效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/9-Kc3718Qc2KrP6buULOgg/zh-cn_image_0000002843777967.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=7BC68EAC4C54C8AE7916B9205DE0EA63BF82A5A2BA2950D0CFB798732C52DA3E)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4a/v3/Rult01eTQN6QBRjDcKktuQ/zh-cn_image_0000002815738178.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=1432500B2041D4E0B1CC1650BF97025259A2D99B91A92A9D95785B71E89406F6)

## 访问公共目录文件

系统公共目录下储存的是用户文件（详见[用户文件概述](user-file-overview.md)），应用对用户文件的操作需要提前获取用户授权，或由用户操作完成。可以通过系统预置的文件选择器（FilePicker）（详见[选择文档类文件](select-user-file.md#选择文档类文件)）实现该能力，目前主要有创建文件、写入和读取三类操作，创建文件（详见[save](../harmonyos-references/js-apis-file-picker.md#save))可以直接使用picker，针对Native侧，有如下两种场景：

* 场景一：写数据到公共目录文件。
* 场景二：从公共目录文件中读取数据。

### 场景一：写数据到公共目录文件

**场景描述**

ArkTS侧通过文件picker在公共目录下创建文件，并传递文件描述符到Native侧，Native侧通过文件描述符打开文件并将数据写入到文件中。

**图 7** Native侧写入公共目录文件场景示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/de/v3/HkP4aLztQTKRfr2Gqk6QUg/zh-cn_image_0000002815578208.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=6BDDFF90D59E503F76B8AA9AECDB7BC9E19D5F8899A8C3A0471809117FCE726D)

**实现方案**

实现方案分为Native侧定义操作文件的方法和ArkTS侧调用该方法两部分。

第一部分：在Native侧定义一个方法，用于接收文件描述符并将数据写入到文件中，注意使用文件描述符操作文件需要引用头文件unistd.h。

1. 将传入的文件描述符和要写入文件的内容通过Node-API接口传递到Native侧。

   ```cpp
   // Convert the incoming file descriptor and the contents to be written into the file into C-side variables.
   napi_get_value_uint32(env, argv[0], &fd);
   napi_get_value_string_utf8(env, argv[1], contentsBuf, sizeof(contentsBuf), &contentsSize);
   ```
2. 使用C标准库的文件操作函数写入文件。

   ```cpp
   // Write a file using the file operation function of the C standard library.
   ssize_t buffSize = write(fd, contentsBuf, contentsSize);
   ```
3. 根据write函数的返回值判断操作是否成功。

   ```
   std::string res;
   // According to the return value of the write function, judge whether
   // the operation returns the result successfully.
   napi_value contents;
   if (buffSize == -1) {
       res = "Write File Failed!";
       OH_LOG_Print(LOG_APP, LOG_ERROR, DOMAIN, TAG, "%s", res.c_str());
   } else {
       res = "Write File Successfully!!!";
       OH_LOG_Print(LOG_APP, LOG_INFO, DOMAIN, TAG, "%s", res.c_str());
   }
   napi_create_string_utf8(env, res.c_str(), sizeof(res), &contents);
   return contents;
   ```
4. 完整代码如下所示：

   ```
   static napi_value WriteFileUsingPickerFd(napi_env env, napi_callback_info info) {
       size_t argc = 2;
       napi_value argv[2] = {nullptr};
       napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr);

       unsigned int fd = -1;
       size_t contentsSize;
       char contentsBuf[BUFFER_SIZE];
       // Convert the incoming file descriptor and the contents to be written into the file into C-side variables.
       napi_get_value_uint32(env, argv[0], &fd);
       napi_get_value_string_utf8(env, argv[1], contentsBuf, sizeof(contentsBuf), &contentsSize);
       ftruncate(fd, 0);
       // Write a file using the file operation function of the C standard library.
       ssize_t buffSize = write(fd, contentsBuf, contentsSize);
       std::string res;
       // According to the return value of the write function, judge whether
       // the operation returns the result successfully.
       napi_value contents;
       if (buffSize == -1) {
           res = "Write File Failed!";
           OH_LOG_Print(LOG_APP, LOG_ERROR, DOMAIN, TAG, "%s", res.c_str());
       } else {
           res = "Write File Successfully!!!";
           OH_LOG_Print(LOG_APP, LOG_INFO, DOMAIN, TAG, "%s", res.c_str());
       }
       napi_create_string_utf8(env, res.c_str(), sizeof(res), &contents);
       return contents;
   }
   ```
5. 将该C++接口与ArkTS接口进行绑定和映射（详见[Native侧方法的实现](use-napi-process.md#native侧方法的实现)），同时在index.d.ts文件中，提供该接口方法。

   ```ts
   export const writeFileUsingPickerFd: (fd: number, contents: string) => string;
   ```

第二部分：Native侧访问公共目录文件写数据的功能实现后，在ArkTS侧调用该方法。

1. 引用Native侧相应的so库。

   ```ts
   import FileAccess from 'libfile_access.so';
   ```
2. 在ArkTS侧拉起picker选择文件并将文件描述符传入Native接口中。

   ```typescript
   async function WriteFileByPicker(contents: string): Promise<string> {
     // Configure picker Selection Information
     const documentSelectOptions = new picker.DocumentSelectOptions();
     documentSelectOptions.maxSelectNumber = 1;
     documentSelectOptions.fileSuffixFilters = ['.txt'];

     let uris: Array<string> = [];
     const documentViewPicker = new picker.DocumentViewPicker();
     // Pull up the picker selection file
     return await documentViewPicker.select(documentSelectOptions).then((documentSelectResult: Array<string>) => {
       uris = documentSelectResult;
       let uri: string = uris[0];
       let path: string = new fileUri.FileUri(uri).path;
       Logger.info(`Open The File path is [${uri}]`);
       let file = fileIo.openSync(path, fileIo.OpenMode.WRITE_ONLY);
       // Call the native method to write a file
       let res = FileAccess.writeFileUsingPickerFd(file.fd, contents);
       fileIo.closeSync(file.fd);
       return res;
     }).catch((error: BusinessError) => {
       Logger.error(`Open The file failed, error code is [${error.code}], error message is [${error.message}]`);
       return 'Write Failed by Picker';
     })
   }
   ```

通过上述步骤，实现了在Native侧通过ArkTS侧picker传递的文件资源描述符访问公共目录文件并写入内容的方案。

**效果展示**

**图 8** Native侧写公共目录文件场景方案效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e3/v3/1orGZ9yRSc2aH4UKXyjarQ/zh-cn_image_0000002843857951.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=925ECAA6185C2FE202FB7E88E5AF3D7BEA72D86F9A5B722C7A6B028401FF65CF)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/f1/v3/Xh-vmDWKQmOW_2isvuXk-g/zh-cn_image_0000002843777969.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=C5F2B3976564A51CB60E0486F777E1AF847596923578FA7F581167AF6061368C)

### 场景二：从公共目录文件中读取数据

**场景描述**

ArkTS侧通过文件picker选择文件，并传递文件描述符到Native侧，Native侧通过文件描述符打开文件并读取文件数据。

**图 9** Native侧读取公共目录文件场景示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/38/v3/cEJAAiILQl-FmOaraq4Sig/zh-cn_image_0000002815738180.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=C32CA486CF7707EDEB0FE484D16A325D67FD03FC1F3D43B96E44DCA976C09C6E)

**实现方案**

实现方案分为Native侧定义操作文件的方法和ArkTS侧调用该方法两部分。

第一部分：在Native侧定义一个方法，用于接收文件描述符并从文件中读取数据，注意使用文件描述符操作文件需要引用头文件unistd.h。

1. 将传入的文件描述符通过Node-API接口传递到Native侧。

   ```cpp
   // Convert the incoming file descriptor into a C-side variable.
   napi_get_value_uint32(env, argv[0], &fd);
   ```
2. 使用C标准库的文件操作函数读取文件。

   ```cpp
   // Use the file operation function of the C standard library to read the file.
   char buff[READ_SIZE];
   ssize_t buffSize = read(fd, buff, sizeof(buff));
   ```
3. 判断读取是否成功并返回文件内容。

   ```cpp
   // Judge whether the reading is successful or not and return the file content.
   napi_value contents;
   if (buffSize == -1) {
       OH_LOG_Print(LOG_APP, LOG_ERROR, DOMAIN, TAG, "Read File Failed!!!");
   } else {
       OH_LOG_Print(LOG_APP, LOG_INFO, DOMAIN, TAG, "Read File Successfully!!!");
       napi_create_string_utf8(env, buff, buffSize, &contents);
   }
   return contents;
   ```
4. 完整代码如下所示：

   ```cpp
   // entry/src/main/cpp/FileAccessMethods.cpp
   static napi_value ReadFileUsingPickerFd(napi_env env, napi_callback_info info) {
       size_t argc = 1;
       napi_value argv[1] = {nullptr};
       napi_get_cb_info(env, info, &argc, argv, nullptr, nullptr);

       unsigned int fd = -1;
       // Convert the incoming file descriptor into a C-side variable.
       napi_get_value_uint32(env, argv[0], &fd);
       // Use the file operation function of the C standard library to read the file.
       char buff[READ_SIZE];
       ssize_t buffSize = read(fd, buff, sizeof(buff));
       // Judge whether the reading is successful or not and return the file content.
       napi_value contents;
       if (buffSize == -1) {
           OH_LOG_Print(LOG_APP, LOG_ERROR, DOMAIN, TAG, "Read File Failed!!!");
       } else {
           OH_LOG_Print(LOG_APP, LOG_INFO, DOMAIN, TAG, "Read File Successfully!!!");
           napi_create_string_utf8(env, buff, buffSize, &contents);
       }
       return contents;
   }
   ```
5. 将该C++接口与ArkTS接口进行绑定和映射（详见[Native侧方法的实现](use-napi-process.md#native侧方法的实现)），同时在index.d.ts文件中，提供该接口方法。

   ```ts
   export const readFileUsingPickerFd: (fd: number) => string;
   ```

第二部分：Native侧访问公共目录文件读数据的功能实现后，在ArkTS侧调用该方法。

1. 引用Native侧相应的so库。

   ```ts
   import FileAccess from 'libfile_access.so';
   ```
2. 在ArkTS侧拉起picker选择文件并将文件描述符传入Native接口中。

   ```typescript
   async function ReadFileByPicker(): Promise<string> {
     // Configure picker Selection Information
     const documentSelectOptions = new picker.DocumentSelectOptions();
     documentSelectOptions.maxSelectNumber = 1;
     documentSelectOptions.fileSuffixFilters = ['.txt'];
     // Pull up the picker selection file
     let uris: Array<string> = [];
     const documentViewPicker = new picker.DocumentViewPicker();
     return await documentViewPicker.select(documentSelectOptions).then((documentSelectResult: Array<string>) => {
       uris = documentSelectResult;
       let uri: string = uris[0];
       let path: string = new fileUri.FileUri(uri).path;
       Logger.info(`The Opened File path is [${uri}]`);
       let file = fileIo.openSync(path, fileIo.OpenMode.READ_ONLY);
       // Call the native method to read the file.
       let res = FileAccess.readFileUsingPickerFd(file.fd);
       fileIo.closeSync(file.fd);
       return res;
     }).catch((error: BusinessError) => {
       Logger.error(`Open The file failed, error code is [${error.code}], error message is [${error.message}]`);
       return 'Read Failed by Picker!';
     })
   }
   ```

通过上述步骤，实现了在Native侧通过ArkTS侧picker传递的文件资源描述符访问公共目录文件并读取内容的方案。

**效果展示**

**图 10** Native侧读公共目录文件场景方案效果展示

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/af/v3/GKJNQrqJS_aN1NIH3J8kSA/zh-cn_image_0000002815578210.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=3E687EB006A23CA02007F52B2957B1D96865EF578905DFA143887E61A0BD9AB7)

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/Y42T6eKkQCmURYFszjGxmA/zh-cn_image_0000002843857953.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=C24DFDF323ECF0A0E9AC7312F858C1B0F47F1585B20D2217A696F83894569F2F)

## 示例代码

[实现Native侧文件访问](https://gitcode.com/harmonyos_samples/NativeFileAccess)
