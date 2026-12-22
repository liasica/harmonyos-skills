---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-faqs/faqs-computing-platform-faq-0001
title: Lite模型转换与多硬件推理常见问题
breadcrumb: FAQ > AI功能开发 > 计算平台 > CANN异构计算框架（CANN Kit） > 常见问题 > Lite模型转换与多硬件推理常见问题
category: harmonyos-faqs
scraped_at: 2026-12-22T10:10:29+08:00
doc_updated_at: 2026-12-21
content_hash: sha256:b47e253d7f918d4972533eba3251fc08d0cabef184481d5d26b239f21baab618
---

**Q：Mindspore lite推理框架除了使用CPU推理，能不能用GPU或者NPU或者NNRT进行推理？**

**A：**当前HarmonyOSNext支持CPU和NNRT进行推理。

**Q：使用OMG转换工具提示没有OMG权限。**

**A：**OMG工具位于Tools下载的tools/tools\_omg下，使用管理员权限运行，sudo ./omg。

**Q：执行命令：./omg --model=./add\_custom.onnx --framework=5 --output=./AddCustom --target=omc报错：dlopen so failed: libai\_npucore\_itf.so: cannot open shared object file: No such file or directory，如何修改？**

**A：**此问题有多种原因：

1. 由于DDK\_tools安装包更新了后Demo没更新，所以可以使用如下命令执行：./omg --model=./add\_custom.onnx --framework=5 --output=./AddCustom --target=omc --platform=kirin9020。
2. libai\_npucore\_itf.so虽然已经编译成功，但是未部署到正确的路径，需要确保.so文件位于系统动态库搜索路径（如/usr/lib）或自定义路径。

**Q：离线模型转换是否对环境有要求，比如系统版本和python版本是否有限制？**

**A：**有要求，请按照[系统要求](../harmonyos-guides/cannkit-lightweight-tool-overview.md#系统要求)搭建环境。

**Q：模型转换工具tools\_omg报错：E/AI\_FMK (2834577): onnx\_graph\_parser.cpp ParserGraph(785)::"Pre-check has errors."。**

**A：**报错显示找不到部分so文件，包括librl\_search.so和libcustom\_op.so，初步分析是由于部分算子不在预设支持列表中导致，请排查目录下的check\_result.json文件，这个文件里有报错算子。注：STFT算子当前需要通过[自定义算子开发](../harmonyos-guides/cannkit-custom-operator-development.md)进行调优和部署。

**Q：纯CNN模型（去掉STFT层）转换显示最终成功，但是实际上推理时无法加载，而且netron也打不开，显示错误：Duplicate value 'stft\_features:0'。**

**A：**原始ONNX模型有冗余小算子，通过onnxsim简化后消除来解决。

**Q：调用OH\_AI\_ContextSetThreadNum设置线程数为2，同时调用OH\_AI\_ContextSetThreadAffinityMode设置绑大核（值为1）后，在某些设备（如畅享70x、畅享90标准版）上模型推理耗时从几十毫秒增加到好几秒，如何解决？**

**A：**出现该问题时，可以先验证仅调用OH\_AI\_ContextSetThreadNum设置线程数2，不调用OH\_AI\_ContextSetThreadAffinityMode时的耗时波动情况。如果耗时仍然异常，可以尝试将线程数修改为1，或者将亲核性设置为0（默认不绑核），耗时即可恢复正常的几十毫秒。

**Q：MindSpore Lite使用.ms格式模型进行推理。当前大部分开发者使用了不同的第三方框架，比如TensorFlow、TensorFlow Lite、Caffe、ONNX等。为了保持开发者的模型一致性，MindSpore Lite如何使用这些三方框架的模型？**

**A：**MindSpore Lite如何使用三方框架的模型。

1. 构建模型：根据实际业务场景需要，由开发者自行构建推理模型。例如，若需识别摄像头中人物的手势（如✌或者✋），可以使用YOLOv5实现针对手部关键点的检测，构建相应的数据集和训练代码，训练并生成推理模型。MindSpore Lite的模型转换工具目前支持使用的第三方框架有MINDIR、Caffe、TFLITE、TF、ONNX、PYTORCH、MSLITE。
2. 模型转换，通过MindSpore Lite的converter工具进行模型转换：
   1. 工具的下载和环境准备，请根据不同的操作系统进行设置：[Linux环境准备](../harmonyos-guides/mindspore-lite-converter-guidelines.md#通过下载获取)，[Windows环境准备](../harmonyos-guides/mindspore-lite-converter-guidelines.md#通过下载获取)；
   2. 通过命令进行模型转换，MindSpore Lite模型转换工具提供了多种参数设置，用户可根据需要来选择使用，详细参见[参数说明](../harmonyos-guides/start-finance-apps.md#金融类应用扩展面板参数说明)。
   3. 使用示例说明，以Caffe模型LeNet为例，执行转换命令./converter\_lite --fmk=CAFFE --modelFile=lenet.prototxt --weightFile=lenet.caffemodel --outputFile=lenet。更多[示例参考](../harmonyos-guides/mindspore-lite-converter-guidelines.md)。
3. 模型选择：将需要使用的模型.ms文件放置在entry/src/main/resources/rawfile工程目录下。
4. 在[Index](../harmonyos-guides/arkts-more-cases.md#arkts-no-indexed-signatures)页面的Process方法中进行模型调用，过程如下：
   1. 输入数据的处理：此处以获取相册图片为例，调用@ohos.file.picker实现相册图片文件的选择。
   2. 根据模型的输入尺寸，调用@ohos.multimedia.image（实现图片处理）、@ohos.file.fs（实现基础文件操作）API对选择图片进行裁剪、获取图片buffer数据，并进行标准化处理。
   3. 引入MindSporeLite能力：工程默认设备定义的能力集可能不包含MindSporeLite，需在DevEco Studio工程的entry/src/main目录下，手动创建[syscap.json](../harmonyos-references/syscap.md)文件，并在其中添加MindSporeLite的系统能力声明，示例内容如下：

      3使用示例说明，以Caffe模型LeNet为例，执行转换命令./converter\_lite --fmk=CAFFE --modelFile=lenet.prototxt --weightFile=lenet.caffemodel --outputFile=lenet更多[示例参考](../harmonyos-guides/mindspore-lite-converter-guidelines.md)。
5. 通过[modelPredict](../harmonyos-references/capi-model-h.md#oh_ai_modelpredict)函数调用@ohos.ai.mindSporeLite实现端侧推理的过程如下：
   1. 创建上下文，设置线程数、设备类型等参数。
   2. 从内存加载模型。
   3. 设置输入数据。
   4. 执行推理。

完整示例代码参考：[基于MindSporeLite接口实现图像分类](../harmonyos-guides/mindspore-guidelines-based-js.md)。

**Q：在使用MindSpore Lite的converter工具转换大模型（如ACE Step大模型）时，若采用FP32精度模式，转换产物体积过大（如6.2GB），无法打包进HAP；若转换为FP16精度，加载时可能出现闪退。converter工具支持哪些精度模式，如何将转换产物压缩到最小？**

**A：**converter工具转换大模型时的精度模式与产物压缩。

当前converter工具支持的精度模式包括：FP32、FP16、INT8、INT4。各精度模式的特点如下：

* FP32：全精度浮点，产物体积最大，大模型转换后可能超过6GB，无法打包进HAP。
* FP16：半精度浮点，产物体积约为FP32的一半，但部分大模型在加载时可能出现闪退。
* INT8：8位整数量化，产物体积可压缩到1.5-2GB左右，满足HAP打包要求且加载稳定。
* INT4：4位整数量化，理论上压缩率更高，但部分大模型在INT4量化后精度损失较大，可能导致推理结果明显偏差；同时部分算子对INT4的兼容性尚不完善，转换或推理阶段可能出现异常。因此对于大模型转换，INT4的适用场景有限，建议在模型对精度要求较低且算子兼容性已验证的情况下使用。

综合来看，推荐使用INT8量化模式进行大模型转换，该模式在压缩率和精度保持之间取得较好平衡。使用INT8量化模式进行转换的命令示例如下：

其中--quantType=WeightQuant表示权重量化，--bitNum=8表示量化位数为8位。开发者可根据实际模型格式调整--fmk参数（如ONNX、TF、Caffe等），并根据需要配合--configFile指定量化配置文件以获得更优的压缩效果。

问题三：在端侧部署大参数文本模型（如7B参数模型）时，开发者需要评估端侧内存可行性、NPU与CPU的推理加速收益差异，以及端侧与云端混合部署时的离线降级策略如何设计。官方文档提供了API说明，但缺乏工程层面的实践指导。

**Q：在HarmonyOS端侧进行离线AI开发时，需明确CANN Kit、NNRt Kit、MindSpore Lite Kit在离线AI技术栈中的分层职责与适用场景，以及7B大模型运行的设备能力要求与Demo获取途径。**

**A：**离线AI技术栈中各Kit的分层职责与适用场景。

[CANN Kit](../harmonyos-guides/cannkit-introduction.md)：底层硬件计算架构与加速底座，负责模型离线转换（通过ATC工具输出.om模型）、量化及硬件适配。适用于7B及以上大模型的端侧加速，离线与运行时均需使用。

[Neural Network Runtime Kit](../harmonyos-guides/neural-network-runtime-kit-introduction.md)：中间异构调度层，统一桥接上层AI框架与底层异构算力（NPU/GPU/CPU），负责传统AI算子图的通用分发与硬件负载均衡。适用于传统轻量AI模型（如图像分类、语音识别）的多芯片混合调度。7B大模型场景下由MindSpore Lite自动调用，开发者无需直接操作。

[MindSpore Lite Kit](../harmonyos-guides/mindspore-lite-kit-introduction.md)：上层应用推理框架与统一入口，封装标准C++高层推理API，负责模型加载、会话管理及推理调用。适用于端侧AI应用开发的主流程代码编写与打包。

7B大模型对内存（通常需14GB以上，包含权重与KV Cache）及NPU算力要求较高，需选择搭载高性能NPU且内存充足（建议16GB以上RAM）的设备。常规终端设备可能不支持7B模型完整运行，建议先使用轻量级向量模型（如Text Embedding）验证基础流程。

Demo获取可参考开发者联盟提供的MindSpore Lite示例代码，或查阅开发者社区中关于端侧大模型部署的相关Demo。

**Q：使用MindSpore Lite将ONNX模型转换为ms格式后进行推理时，推理始终走CPU，无法使用NNRT，导致推理速度慢。**

**A：**推理无法使用NNRT的配置方法。

转换产物.ms是否使用NPU由运行时Context的设备配置决定，与转换命令无关。加载模型时若未将Context的target设置为nnrt，则只会走CPU推理。需在推理侧配置NNRT后端，具体操作如下：

1. ArkTS（@kit.MindSporeLiteKit）方式：加载模型前创建Context并设置context.target = ["nnrt"]（注意取值为"nnrt"而非"npu"），再调用[mindSporeLite.loadModelFromFile](../harmonyos-references/js-apis-mindsporelite.md#mindsporeliteloadmodelfromfile)加载模型完成推理。
2. C/C++方式：通过[OH\_AI\_GetAllNNRTDeviceDescs](../harmonyos-references/capi-context-h.md#oh_ai_getallnnrtdevicedescs)查询设备，选取第一个ACCELERATORS类别的NNRT硬件创建nnrt设备信息（可同时设置高性能模式），通过[OH\_AI\_ContextAddDeviceInfo](../harmonyos-references/capi-context-h.md#oh_ai_contextadddeviceinfo)加入Context，再通过[OH\_AI\_ModelBuildFromFile](../harmonyos-references/capi-model-h.md#oh_ai_modelbuildfromfile)加载模型。
3. 修改后重新运行推理，对比推理耗时是否明显下降，确认算子是否调度到NNRT。

**Q：将同一份.ms模型下发到不同型号手机，由应用在端侧调用Build完成模型编译后通过NNRT使用NPU推理，是否需要为每种机型单独制作离线编译模型？模型输入为变长音频（如[1,T]，T为采样点数），能否在Build一次后连续处理不同长度音频而无需重新Build？**

**A：**.ms模型跨机型部署与变长音频输入的实现方法。

下发同一份.ms模型并在端侧调用[OH\_AI\_ModelBuildFromFile](../harmonyos-references/capi-model-h.md#oh_ai_modelbuildfromfile)完成编译，是官方推荐的标准部署路径。MindSpore Lite通过MINDIR在线构图对接NNRT，跨机型兼容由NNRT层抹平，无需按机型制作离线模型。离线.om路线绑定固定硬件，与多机型统一分发目标冲突，不推荐在此场景使用。

变长输入在框架层支持。模型转换时converter的--inputShape为可选参数，不携带该参数（或对T维保留动态）即可保留动态shape特性。端侧Build一次后，通过[OH\_AI\_ModelResize](../harmonyos-references/capi-model-h.md#oh_ai_modelresize)接口运行时修改输入形状，无需重新Build。NPU编译优化面向固定shape，动态T维度的算子由NNRT与CPU异构调度执行。

兼容处理依靠官方异构机制，按以下步骤实施：

1. 模型转换时不携带--inputShape（或对T维保留动态），确保.ms保留动态shape特性。
2. 应用侧创建Context时先添加NNRT设备信息、再添加CPU设备信息，启用异构调度。NNRT不支持的算子自动回退CPU，无NPU设备时整体降级CPU。
3. 端侧调用[OH\_AI\_ModelBuildFromFile](../harmonyos-references/capi-model-h.md#oh_ai_modelbuildfromfile)完成一次编译，之后按每段音频实际采样点数调用[OH\_AI\_ModelResize](../harmonyos-references/capi-model-h.md#oh_ai_modelresize)切换输入形状再推理。
4. 运行时检测设备NPU能力，初始化失败或设备不支持时降级为纯CPU Context推理。

若真机验证发现NPU侧不支持一次Build后连续resize，可退回预配置固定档位分档方案（如4s/5s/7s各Build一次，仍下发同一份动态.ms）。公开文档未给出NPU侧一次Build后连续resize的逐机型行为说明，该点以真机实测为准。

**Q：在HarmonyOS手机上通过@kit.MindSporeLiteKit的mindSporeLite.loadModelFromFile()加载经converter\_lite从ONNX转换的Qwen3-1.7B int8量化模型（.ms格式，去重后1.74GB）时失败，hilog报错"LoadModelByBuff# Invalid mslite model / Please enable runtime convert"，随后Build阶段初始化失败。**

**A：**加载大模型报错"Invalid mslite model"的原因及处理方法。

1. 定位过程：采用"日志链路分析+二进制逆向+API核对+合成模型梯度实测+官方资料交叉印证"的组合方法。从hilog逐层分析失败传播路径（lite\_session → model\_impl → NAPI层）；对设备端/system/lib64/platformsdk/libmindspore-lite.so（约4.6MB精简版）做逆向，确认"Please enable runtime convert"文案位于#ifdef RUNTIME\_CONVERT的#else分支，即运行时未编入该能力，实际失败点为VerifyBufferFromStart校验失败。
2. 分析结论：设备端platformsdk精简运行时（约4.6MB）在编译期裁剪了RUNTIME\_CONVERT能力，且对.ms模型内的权重数据量存在硬性上限。实测表现为单张量≥8MiB拒绝、权重总量约≥42MB拒绝（精确阈值介于6~42MB之间，与文件字节数无关）。权重超限时VersionVerify校验链中断，被误报为"Invalid mslite model"。该限制属系统级编译期裁剪，应用侧无任何配置可绕过，1B+参数量大模型必然超限。

**Q：当模型输入来自相机实时流时，如何优化数据流转以提升推理性能？**

**A：**相机实时流数据流转优化方案。

相机实时流场景的性能瓶颈主要在数据流转链路的多次编解码与内存拷贝。传统链路为Camera→JPEG编码→JPEG解码→PixelMap→转YUV/RGB→Tensor，每一步都涉及内存拷贝。优化核心是让相机输出数据尽量零拷贝、少转换、异步流水线地直接进入模型输入Tensor。

1. YUV数据流直出（推荐，API Version 23+）：[ImageReceiver](../harmonyos-guides/image-receiver.md)可直接输出YUV\_420\_888格式，直接获取ArrayBuffer/ByteBuffer送入模型推理，避免JPEG编解码带来的性能损耗。API Version 22及以下版本无法直接获取相机YUV原始数据，只能走JPEG格式转换，性能开销较大。
2. 减少中间转换（零拷贝）：让相机输出数据直接灌入模型输入Tensor，跳过Bitmap/PixelMap中间环节。Camera→Bitmap→Tensor有2次拷贝，Camera→Tensor仅1次，性能更优。
3. 异步推理：使用异步推理模式，避免推理阻塞相机帧回调。帧到达即提交异步推理，通过推理完成回调处理结果。
4. ImageReceiver缓冲区调优：高分辨率下ImageReceiver可能出现"all buffer are using"报错导致帧率下降。可适当增大缓冲区数量（如capacity调至6~8），并根据实际推理耗时调整相机帧率，避免生产-消费速度不匹配。
5. NPU侧进阶优化：混合精度加速（FP16代替FP32，精度可接受范围内提升推理速度）、多模型流水线（前模型输出直接灌入后模型输入，减少中间落盘）、NPU多核并行（多个独立推理任务并行调度）。

优化后的整体链路：[Camera Kit](../harmonyos-guides/camera-overview.md)（PreviewOutput / YUV\_420\_888直出，API 23+）→ ImageReceiver（缓冲区capacity=6~8，ArrayBuffer零拷贝）→ MindSpore Lite（OH\_AI\_Tensor直接绑定ArrayBuffer，跳过Bitmap；NNRt Delegate→NPU异步推理；离线模型.om加载+混合精度FP16）。
