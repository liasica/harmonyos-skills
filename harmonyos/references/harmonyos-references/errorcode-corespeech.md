---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-references/errorcode-corespeech
title: ArkTS API错误码
breadcrumb: API参考 > AI > Core Speech Kit（基础语音服务） > ArkTS API错误码
category: harmonyos-references
scraped_at: 2026-12-09T12:44:16+08:00
doc_updated_at: 2026-12-08
content_hash: sha256:9a7cc6a14f7610d9f4badd6e2d7ea3a2c6c1161272d339e23ae3aef6b1448495
---

**说明** 

以下仅介绍本模块特有错误码，通用错误码请参考[通用错误码说明文档](errorcode-universal.md)。

## 1002200001 创建引擎失败

**错误信息**

Create engine failed.

**错误描述**

创建引擎失败。

**可能原因**

1. 语种不支持。
2. 模式不支持。
3. 资源不存在或初始化超时。
4. 频繁创建、销毁引擎引起资源竞争，导致创建失败。

**处理步骤**

1. 调用[listLanguages](hms-ai-speechrecognizer.md#listlanguages)方法查询支持的语种，确认语种后请重新尝试。
2. 当前仅支持[CreateEngineParams](hms-ai-speechrecognizer.md#createengineparams)，确认模式后请重新尝试。
3. 资源不存在及初始化超时时，建议稍后重新尝试。
4. 将创建成功的引擎实例进行存储，创建引擎参数相同的场景复用引擎实例，避免使用完立即销毁引擎，等到后续无需再使用时销毁引擎。

## 1002200002 开始识别失败

**错误信息**

Start listening failed.

**错误描述**

开始识别失败。

**可能原因**

已启动语音识别，重复启动时触发。

**处理步骤**

检测语音识别是否已经启动，不要重复启动。

## 1002200003 超过最大音频

**错误信息**

Exceeded the maximum audio length supported.

**错误描述**

超过支持的最大音频长度。

**可能原因**

超过支持的最大音频长度。

**处理步骤**

建议音频长度不要超过60000ms，重新尝试。

## 1002200004 结束识别失败

**错误信息**

Finish recognition failed.

**错误描述**

结束识别失败。

**可能原因**

当前没有正在识别的任务。

**处理步骤**

调用[startListening](hms-ai-speechrecognizer.md#startlistening)方法先启动语音识别任务，重新尝试。

## 1002200005 取消识别失败

**错误信息**

Cancel recognition failed.

**错误描述**

取消识别失败。

**可能原因**

当前没有正在识别的任务。

**处理步骤**

调用[startListening](hms-ai-speechrecognizer.md#startlistening)方法先启动语音识别任务，重新尝试。

## 1002200006 服务忙碌

**错误信息**

The engine of SpeechRecognition is busy.

**错误描述**

识别服务忙碌。

**可能原因**

引擎正在识别中。

**处理步骤**

调用[isBusy](hms-ai-speechrecognizer.md#isbusy)方法查询服务状态，建议服务空闲时重新尝试。

## 1002200007 引擎未初始化

**错误信息**

The engine is not initialized.

**错误描述**

引擎未初始化。

**可能原因**

引擎未初始化。

**处理步骤**

调用[speechRecognizer.createEngine](hms-ai-speechrecognizer.md#speechrecognizercreateengine)方法先初始化引擎，重新尝试。

## 1002200008 引擎已被销毁

**错误信息**

The engine of SpeechRecognition is being destroyed.

**错误描述**

引擎已被销毁。

**可能原因**

引擎已被销毁。

**处理步骤**

调用[speechRecognizer.createEngine](hms-ai-speechrecognizer.md#speechrecognizercreateengine)方法先初始化引擎，重新尝试。

## 1002200009 内部服务错误

**错误信息**

Internal Service Error.

**错误描述**

内部服务错误。

**可能原因**

1.内部服务错误原因导致无法调用引擎功能。

2.系统异常，导致服务进程被中止。

**处理步骤**

可以重新调用接口重试，根据具体错误信息情况处理。

若您的问题仍无法解决，请通过[在线提单](https://developer.huawei.com/consumer/cn/support/feedback/#/)提交问题，华为支持人员会及时处理。

## 1002200010 语音识别未启动

**错误信息**

Write audio failed because the start listening is failed.

**错误描述**

引擎未启动识别。

**可能原因**

引擎未启动识别。

**处理步骤**

调用[startListening](hms-ai-speechrecognizer.md#startlistening)方法先启动语音识别任务，重新尝试。

## 1002200011 语音识别异常

**错误信息**

Error in recognition.

**错误描述**

引擎识别中出现异常。

**可能原因**

引擎识别中出现异常。

**处理步骤**

调用[startListening](hms-ai-speechrecognizer.md#startlistening)方法重试。

## 1002200012 没有获取麦克风权限

**错误信息**

AudioCapturer create failed, please check the permission of MICROPHONE.

**错误描述**

创建[AudioCapturer](arkts-apis-audio-audiocapturer.md)失败，请检查麦克风的权限。

**可能原因**

没有获取麦克风权限。

**处理步骤**

检查麦克风权限是否可以获取。参考[开发步骤](../harmonyos-guides/speechrecognizer-guide.md#开发步骤)中步骤10。

## 1002300001 文本长度非法

**错误信息**

The length of text is out of range or empty.

**错误描述**

文本长度非法。

**可能原因**

文本长度为0或超出范围，建议文本不要超过10000字。

**处理步骤**

修改文本，重新尝试。

## 1002300002 语言不支持

**错误信息**

The language is not supported.

**错误描述**

语言不支持。

**可能原因**

使用不支持的语言类型。

**处理步骤**

调用[listVoices](hms-ai-texttospeech.md#listvoices-1)接口查询当前支持的语言信息，重新尝试。

## 1002300003 音色不支持

**错误信息**

The person is not supported.

**错误描述**

音色不支持。

**可能原因**

使用不支持的音色。

**处理步骤**

调用[listVoices](hms-ai-texttospeech.md#listvoices-1)接口查询当前支持的音色信息，重新尝试。

## 1002300005 创建引擎失败

**错误信息**

Create engine failed.

**错误描述**

创建引擎失败。

**可能原因**

1. 引擎不存在、引擎资源不存在或者资源异常。
2. 文本转语音功能设置为在线模式，目前文本转语音功能只支持离线模式。

**处理步骤**

检查文本转语音模式中[CreateEngineParams](hms-ai-texttospeech.md#texttospeechcreateengine).createEngineParams的参数设置，如果在线参数设置正常建议稍后尝试。

## 1002300008 下载音色错误

**错误信息**

Failed to download voice.

**错误描述**

文本转语音下载音色接口出错。

**可能原因**

没有网络或因内部服务错误导致的下载异常。

**处理步骤**

运行失败，建议再次尝试。

## 1002300009 下载参数错误

**错误信息**

Parameter error. Possible causes:

1. Mandatory parameters are left unspecified.
2. Incorrect parameter types.
3. Parameter verification failed.

**错误描述**

文本转语音下载接口传参错误。

**可能原因**

未按照要求传参。

**处理步骤**

检查输入参数是否符合要求，确保无误后再次尝试。

## 1002300010 音色已经下载过

**错误信息**

Voice has already been downloaded.

**错误描述**

文本转语音音色已下载过。

**可能原因**

重复下载已下载过音色。

**处理步骤**

通过查询接口查看哪些音色未下载。
