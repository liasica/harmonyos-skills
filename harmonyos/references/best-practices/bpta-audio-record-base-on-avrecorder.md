---
url: https://developer.huawei.com/consumer/cn/doc/best-practices/bpta-audio-record-base-on-avrecorder
title: 基于AVRecorder录制格式化音频（C++）
breadcrumb: 最佳实践 > 媒体 > 音频和视频 > 音频录制系列开发实践 > 基于AVRecorder录制格式化音频（C++）
category: best-practices
scraped_at: 2026-12-08T14:48:41+08:00
doc_updated_at: 2026-09-20
content_hash: sha256:0cee556ec76e2b4dfe4d3acf6d12af97a6ba07bba8f3434f47f3e498853c0b85
---

## 概述

[AVRecorder](../harmonyos-references/capi-avrecorder.md)提供了Native API，可以快速实现音频录制，支持m4a、mp3等格式。本文适用于音频录制类应用的开发，针对市场上主流音频录制类应用的常见场景，介绍了在C/C++侧基于[AVRecorder](../harmonyos-references/capi-avrecorder.md)如何录制格式化音频，指导开发者实现基础录制。

基于[AVRecorder](../harmonyos-references/capi-avrecorder.md)录制格式化音频（C++）实现的功能效果如下：

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/22/v3/eyMqaZ6STymHwpOt87pzTA/zh-cn_image_0000002829205999.gif?HW-CC-KV=V1&HW-CC-Date=20261208T064841Z&HW-CC-Expire=31536000000&HW-CC-Sign=79C807D5B152EA7A553DE4E47F15DA9E4D921FF663FAAB01D813B2530D31C0D3 "单击放大")

本文的主要内容如下：

[基础录制](bpta-audio-record-base-on-avrecorder.md#section20569101215108)：介绍了在C/C++侧基于[AVRecorder](../harmonyos-references/capi-avrecorder.md)录制格式化音频，包括开始录制、暂停录制和结束录制。

## 基础录制

### 实现原理

除了ArkTS语言版本外，HarmonyOS还提供了C/C++语言版本的[AVRecorder](../harmonyos-references/capi-avrecorder.md)录制器，用于在C/C++侧进行音频数据采集、音频编码以及音频文件封装等端到端一体化音频录制。C/C++侧[AVRecorder](../harmonyos-references/capi-avrecorder.md)的功能和开发流程与ArkTS侧基本一致。

**图1** 录制状态变化示意图

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4b/v3/xXxP3MgNSDm7wc6vW4mvRw/zh-cn_image_0000002800686138.jpg?HW-CC-KV=V1&HW-CC-Date=20261208T064841Z&HW-CC-Expire=31536000000&HW-CC-Sign=ECBA0E14B69B05C2A9DDD5E7D803B06AEC6B9D88C15C5347CC4566764B1FB9C6 "单击放大")

### 开发步骤

1.在CMake脚本中链接动态库libavrecorder.so、libnative\_media\_core.so等。

```screen
target_link_libraries(entry PUBLIC libace_napi.z.so libavrecorder.so libnative_media_core.so libhilog_ndk.z.so)
```

2.在Native侧，配置[AVRecorder](../harmonyos-references/capi-avrecorder.md)。

* 创建OH\_AVRecorder\_Config对象，并设置音频录制的相关配置，包括音频采样率、音频格式、采样通道等。
* 根据实际需要，设置音频录制的回调函数，如错误回调函数[OH\_AVRecorder\_SetErrorCallback()](../harmonyos-references/capi-avrecorder-h.md#oh_avrecorder_seterrorcallback)等。
* 调用[OH\_AVRecorder\_Prepare()](../harmonyos-references/capi-avrecorder-h.md#oh_avrecorder_prepare)接口，让[AVRecorder](../harmonyos-references/capi-avrecorder.md)进入prepared状态。

```screen
// Set AVRecorder Config
void SetConfig(OH_AVRecorder_Config &config) {
    config.audioSourceType = AVRECORDER_MIC;
    // Set media config
    config.profile.audioBitrate = 96000; // Set audio bitrate
    config.profile.audioChannels = 2; // Set audio channels
    config.profile.audioCodec = AVRECORDER_AUDIO_MP3; // Set audio codec
    config.profile.audioSampleRate = 48000; // Set audio sampleRate
    config.profile.fileFormat = AVRECORDER_CFT_MP3; // Set fileFormat
    config.fileGenerationMode = AVRECORDER_APP_CREATE; // Set FileGenerationMode
}

// Prepare AVRecorder
napi_value AVRecorder::PrepareAVRecorder(napi_env env, napi_callback_info info) {
    size_t argc = 1;
    napi_value args[1] = {nullptr};
    napi_get_cb_info(env, info, &argc, args, nullptr, nullptr);
    
    napi_get_value_int32(env, args[0], &g_outputFd);
    if (g_outputFd <= 0) {
        napi_value res;
        napi_create_int32(env, -1, &res);
        return res;
    }
    OH_LOG_INFO(LOG_APP, "PrepareAVRecorder in!");
    g_avRecorder = OH_AVRecorder_Create();
    OH_LOG_INFO(LOG_APP, "AVRecorder Create ok! g_avRecorder: %{public}p", g_avRecorder);
    if (g_avRecorder == nullptr) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Create failed!");
    }
    OH_AVRecorder_Config *config = new OH_AVRecorder_Config();
    SetConfig(*config);

    // Set url
    std::string fileUrl = "fd://" + std::to_string(g_outputFd);
    config->url = const_cast<char *>(fileUrl.c_str());
    OH_LOG_INFO(LOG_APP, "config.url is: %s", const_cast<char *>(fileUrl.c_str()));

    // Set State Callback
    OH_AVRecorder_SetStateCallback(g_avRecorder, OnStateChange, nullptr);
    // Set Error Callback
    OH_AVRecorder_SetErrorCallback(g_avRecorder, OnError, nullptr);
    // Set recorder configuration
    OH_AVRecorder_SetWillMuteWhenInterrupted(g_avRecorder, true);
    
    // Prepare
    int result = OH_AVRecorder_Prepare(g_avRecorder, config);
    if (result != AV_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Prepare failed %{public}d", result);
    }
    napi_value res;
    napi_create_int32(env, result, &res);
    return res;
}
```

3.启动音频录制。

```screen
// Start AVRecorder
napi_value AVRecorder::StartAVRecorder(napi_env env, napi_callback_info info) {
    (void)info;
    OH_LOG_INFO(LOG_APP, "g_avRecorder start: %{public}p", g_avRecorder);
    int result = OH_AVRecorder_Start(g_avRecorder);
    if (result != AV_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Start failed %{public}d", result);
    }
    napi_value res;
    napi_create_int32(env, result, &res);
    return res;
}
```

4.暂停音频录制。

```screen
// Pause AVRecorder
napi_value AVRecorder::PauseAVRecorder(napi_env env, napi_callback_info info) {
    (void)info;
    int result = OH_AVRecorder_Pause(g_avRecorder);
    if (result != AV_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Pause failed %{public}d", result);
    }
    napi_value res;
    napi_create_int32(env, result, &res);
    return res;
}
```

5.继续音频录制。

```screen
// Resume AVRecorder
napi_value AVRecorder::ResumeAVRecorder(napi_env env, napi_callback_info info) {
    (void)info;
    int result = OH_AVRecorder_Resume(g_avRecorder);
    if (result != AV_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Resume failed %{public}d", result);
    }
    napi_value res;
    napi_create_int32(env, result, &res);
    return res;
}
```

6.停止音频录制。

```screen
// Stop AVRecorder
napi_value AVRecorder::StopAVRecorder(napi_env env, napi_callback_info info) {
    (void)info;
    int result = OH_AVRecorder_Stop(g_avRecorder);
    if (result != AV_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Stop failed %{public}d", result);
    }
    close(g_outputFd);
    napi_value res;
    napi_create_int32(env, result, &res);
    return res;
}
```

7.释放音频录制资源。

```screen
// Release AVRecorder
napi_value AVRecorder::ReleaseAVRecorder(napi_env env, napi_callback_info info) {
    (void)info;
    if (g_avRecorder == nullptr) {
        OH_LOG_ERROR(LOG_APP, "g_avRecorder is nullptr!");
        napi_value res;
        napi_create_int32(env, AV_ERR_INVALID_VAL, &res);
        return res;
    }

    int result = OH_AVRecorder_Release(g_avRecorder);
    g_avRecorder = nullptr;

    if (result != AV_ERR_OK) {
        OH_LOG_ERROR(LOG_APP, "AVRecorder Release failed %{public}d", result);
    }
    napi_value res;
    napi_create_int32(env, result, &res);
    return res;
}
```

## 常见问题

### 设置静音打断模式

通过调用[OH\_AVRecorder\_SetWillMuteWhenInterrupted()](../harmonyos-references/capi-avrecorder-h.md#oh_avrecorder_setwillmutewheninterrupted)接口设置是否开启静音打断模式。

### 设置回声消除

通过将[OH\_AVRecorder\_AudioSourceType](../harmonyos-references/capi-avrecorder-base-h.md#oh_avrecorder_audiosourcetype)值指定为AVRECORDER\_VOICE\_COMMUNICATION即可。

## 示例代码

* [基于AVRecorder录制音频（C++）](https://gitcode.com/HarmonyOS_Samples/avrecorder-record-formatted-audio-cpp)
