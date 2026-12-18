---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/toolchain-gn-build-project
title: GN构建工程配置HarmonyOS编译工具链
breadcrumb: 指南 > NDK开发 > 编译工具链 > GN构建工程配置HarmonyOS编译工具链
category: harmonyos-guides
scraped_at: 2026-12-19T07:29:06+08:00
doc_updated_at: 2026-05-07
content_hash: sha256:b10bb0839e22f021384e867e312793b7aadd72091d600a4950a40f4ad48c9a07
---

## 概述

本文将介绍如何在GN工程中配置HarmonyOS工具链，然后通过HarmonyOS工具链编译出可以在HarmonyOS环境下使用的三方库。

HarmonyOS编译子系统是以GN和Ninja构建为基座，对构建和配置粒度进行部件化抽象、对内建模块进行功能增强、对业务模块进行功能扩展的系统，该系统提供以下基本功能：

* 以部件为最小粒度拼装产品和独立编译。
* 支持轻量、小型、标准三种系统的解决方案级版本构建，以及用于支撑应用开发者使用DevEco Studio开发的SDK开发套件的构建。
* 支持芯片解决方案厂商的灵活定制和独立编译。

**Ninja：** 是一个专注于快速编译的小型构建系统。

**GN：** Generate Ninja的缩写，用于产生Ninja文件。

## 编译环境配置

1. Linux编译环境搭建（如果已有对应版本的Linux开发环境，可跳过Linux环境搭建过程）：详细指导见以下链接。

   [使用 WSL 在 Windows 上安装 Linux](https://learn.microsoft.com/zh-cn/windows/wsl/install)。

   [Ubuntu分发版本获取及安装说明](https://learn.microsoft.com/zh-cn/windows/wsl/install-manual)。

   编译环境目前主要支持Ubuntu18.04和Ubuntu20.04。
2. HarmonyOS SDK镜像下载：

   从HarmonyOS官网门户选择Linux版本的Command Line Tools下载即可。

   [下载链接](https://developer.huawei.com/consumer/cn/download/)。
3. 安装构建工具depot\_tools并添加到环境变量。

   任意位置创建工作目录depot\_tools，cd到自己创建的目录，拉取工具（需要网络环境）：

   ```bash
   mkdir depot_tools
   cd depot_tools
   git clone https://chromium.googlesource.com/chromium/tools/depot_tools.git
   ```

   将depot\_tools的路径加到环境变量中：

   编辑.bashrc文件将depot\_tools路径信息加到最后一行。

   ```bash
   vi ~/.bashrc
   ```

   在.bashrc文件的最后添加下面一行代码。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/48/v3/vi0aswmCT0SNSHkbtxrrTw/zh-cn_image_0000002838525301.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8C278883A7C09BF52EF0FBA4B33C8D36F2B8B52464B4E46D43B04D2E499256D0)

   ```bash
   export PATH="$PATH:/xxx/depot_tools"
   ```

   此处需配置绝对路径信息，例如这里创建的本地路径是/mnt/d/my\_code/depot\_tools，故此处配置如上图。

   刷新环境变量使其生效：

   ```bash
   source ~/.bashrc
   ```
4. 使用GN需要Python环境，安装Python环境。

   ```bash
   sudo apt update
   sudo apt install python
   ```

   直接输入指令sudo apt install python可能会安装失败，需要先输入sudo apt update更新一下可用包的最新列表。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/u40KTIg0QUaA4f7zr6VSGw/zh-cn_image_0000002810525398.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=52C018037E6F0AA3E8CADA1E0DA15BB588833326E3D5449D343A07147E61ED00)

   判断python是否安装成功：

   输入python显示python版本即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1f/v3/Vq1VsxlcS3aVRwjy3xaqbg/zh-cn_image_0000002838485331.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9ECEC7B702C6AAFAD6A9CCD4DEE9A9D4352AC3F8DC2C8EE82E7B4CFB9EA2D326)

## GN构建工程适配流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/32/v3/JDzVSE10S1qCSv4gw-qMtg/zh-cn_image_0000002810365404.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=E1A4A0DF1867E886FFEAB9030BCB6E2236C57332A6E85BEF7503C74772306360)

1. 新增HarmonyOS平台的宏定义。
2. 配置HarmonyOS平台的工具链核心信息，涵盖clang工具链路径，sysroot系统根目录以及clang版本等关键参数。
3. 在toolchain目录下，为各架构分别配置对应的ohos\_clang\_toolchain。
4. 扩充gcc\_toolchain模版功能，补充HarmonyOS启动引导程序所需的.o文件相关配置。
5. 设置HarmonyOS编译参数，重点配置基础编译选项、宏定义等核心内容。
6. 在BUILD.gn文件的各架构平台分支逻辑中，新增HarmonyOS平台对应的分支配置；对于暂未适配HarmonyOS的三方库，可暂时沿用Linux分支的编译配置。

## webRTC适配案例

本文将通过webRTC的GN构建工程案例来对上一章节的流程进行实操讲解。WebRTC (Web Real-Time Communications) 是一项实时通讯技术，它允许网络应用或者站点，在不借助中间媒介的情况下，建立浏览器之间点对点（Peer-to-Peer）的连接，实现视频流和（或）音频流或者其他任意数据的传输。下面了解下如何通过GN构建工程将webRTC适配到HarmonyOS系统上。

三方库获取地址：[下载链接](https://gitee.com/openharmony/build)。

### 适配流程

1. **添加HarmonyOS平台宏定义**

   这里主要在build/config/BUILDCONFIG.gn文件中适配HarmonyOS的default\_compiler\_configs和\_default\_toolchain。在GN工程里面，BUILDCONFIG.gn是第一位被解析的，里面定义的变量相当于全局变量，可以被后续所有的.gn文件使用。编译过程中可能会配置一些编译选项以及一些头文件搜索路径。default\_compiler\_configs指向的文件里面会包括一些默认的编译选项以及头文件搜索路径等等。\_default\_toolchain指向了一个工具链相关的函数。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/SDLDako9RoGiwA5Ms9C5rg/zh-cn_image_0000002838525303.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=02DB10CB8CA56EF62538A6A9931A2DDBB30AB2BB3E766DB9B364E76117913661)
2. **设置HarmonyOS平台clang工具链相关路径**

   不同平台的工具链会有一些差别，所以需要使用HarmonyOS的工具链。这里主要修改config/clang/clang.gni文件。.gni文件类似于GN的头文件，会被import到各个.gn文件中使用其定义的一些变量。该文件中的核心修改点在于配置指向HarmonyOS SDK的工具链路径。另外还需修改clang\_use\_chrome\_plugins的值为false，HarmonyOS中默认clang\_use\_chrome\_plugins值为false，不设置可能会报错find-bad-constructs文件找不到。

   此处ohos\_sdk\_native\_root的值需要对应修改为自己本地HarmonyOS SDK中的native的路径。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/5b/v3/z12RN2SbSeOblJU8jakksg/zh-cn_image_0000002810525400.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=89EFA732B21C0DB68EBE2617E12787300492F2737BAD5BB87CB57E1C0790906D)
3. **设置HarmonyOS平台sysroot路径**

   这里主要修改build/config/sysroot.gni文件，sysroot里面包含了许多头文件搜索路径，配置了sysroot之后，编译过程中会去该目录下搜索需要的头文件。SDK里面会提供大量的头文件，这些头文件都会放在sysroot目录下，所以需要引入HarmonyOS对应的sysroot。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/T8BAGbVUREK6NcqLbv-hQA/zh-cn_image_0000002838485333.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=AA8D4763CF35B3A4149256EF3B1034181E22151C44474099C4559AD5A0369C4E)
4. **修改HarmonyOS平台clang版本**

   这里主要修改build/toolchain/toolchain.gni文件，在该文件中配置HarmonyOS对应的clang版本号。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b4/v3/wL7DDM8EQz6ScrTHZLVWGg/zh-cn_image_0000002810365406.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=F33CAD5A8B60C69C294D646542BFCDC6D0354666F571A0AB93D5EA12FFB3B11B)
5. **设置各个架构的ohos\_clang\_toolchain**

   这里主要是在build/toolchain路径下新建一个ohos/BUILD.gn文件，用于配置ohos\_clang\_toolchain，里面主要配置了HarmonyOS用于启动引导程序的.o文件。同时设置HarmonyOS不同架构(主要包括ohos\_clang\_arm、ohos\_clang\_arm64、ohos\_clang\_x86\_64)的ohos\_clang\_toolchain配置信息。具体添加内容如下：

   ```cpp
   import("//build/config/sysroot.gni")
   import("//build/toolchain/gcc_toolchain.gni")

   declare_args() {
     # Whether unstripped binaries, i.e. compiled with debug symbols, should be
     # considered runtime_deps rather than stripped ones.
     ohos_unstripped_runtime_outputs = true
     ohos_extra_cflags = ""
     ohos_extra_cppflags = ""
     ohos_extra_cxxflags = ""
     ohos_extra_asmflags = ""
     ohos_extra_ldflags = ""
   }

   # The ohos clang toolchains share most of the same parameters, so we have this
   # wrapper around gcc_toolchain to avoid duplication of logic.
   #
   # Parameters:
   #  - toolchain_root
   #      Path to cpu-specific toolchain within the ndk.
   #  - sysroot
   #      Sysroot for this architecture.
   #  - lib_dir
   #      Subdirectory inside of sysroot where libs go.
   #  - binary_prefix
   #      Prefix of compiler executables.
   template("ohos_clang_toolchain") {
     gcc_toolchain(target_name) {
       assert(defined(invoker.toolchain_args),
              "toolchain_args must be defined for ohos_clang_toolchain()")
       toolchain_args = invoker.toolchain_args
       toolchain_args.current_os = "ohos"

       # Output linker map files for binary size analysis.
       enable_linker_map = true

       ohos_libc_dir =
           rebase_path(invoker.sysroot + "/" + invoker.lib_dir, root_build_dir)
       libs_section_prefix = "${ohos_libc_dir}/Scrt1.o"
       libs_section_prefix += " ${ohos_libc_dir}/crti.o"
       libs_section_postfix = "${ohos_libc_dir}/crtn.o"

       if (invoker.target_name == "ohos_clang_arm") {
         abi_target = "arm-linux-ohos"
       } else if (invoker.target_name == "ohos_clang_arm64") {
         abi_target = "aarch64-linux-ohos"
       } else if (invoker.target_name == "ohos_clang_x86_64") {
         abi_target = "x86_64-linux-ohos"
       }

       clang_rt_dir =
           rebase_path("${clang_lib_path}/${abi_target}/nanlegacy",
                       root_build_dir)
       print("ohos_libc_dir :", ohos_libc_dir)
       print("clang_rt_dir :", clang_rt_dir)
       solink_libs_section_prefix = "${ohos_libc_dir}/crti.o"
       solink_libs_section_prefix += " ${clang_rt_dir}/clang_rt.crtbegin.o"
       solink_libs_section_postfix = "${ohos_libc_dir}/crtn.o"
       solink_libs_section_postfix += " ${clang_rt_dir}/clang_rt.crtend.o"

       _prefix = rebase_path("${clang_base_path}/bin", root_build_dir)
       cc = "${_prefix}/clang"
       cxx = "${_prefix}/clang++"
       ar = "${_prefix}/llvm-ar"
       ld = cxx
       readelf = "${_prefix}/llvm-readobj"
       nm = "${_prefix}/llvm-nm"
       if (!is_debug) {
         strip = rebase_path("${clang_base_path}/bin/llvm-strip", root_build_dir)
         use_unstripped_as_runtime_outputs = ohos_unstripped_runtime_outputs
       }
       extra_cflags = ohos_extra_cflags
       extra_cppflags = ohos_extra_cppflags
       extra_cxxflags = ohos_extra_cxxflags
       extra_asmflags = ohos_extra_asmflags
       extra_ldflags = ohos_extra_ldflags
     }
   }

   ohos_clang_toolchain("ohos_clang_arm") {
     sysroot = "${sysroot}"
     lib_dir = "usr/lib/arm-linux-ohos"
     toolchain_args = {
       current_cpu = "arm"
     }
   }

   ohos_clang_toolchain("ohos_clang_arm64") {
     sysroot = "${sysroot}"
     lib_dir = "usr/lib/aarch64-linux-ohos"
     toolchain_args = {
       current_cpu = "arm64"
     }
   }

   ohos_clang_toolchain("ohos_clang_x86_64") {
     sysroot = "${sysroot}"
     lib_dir = "usr/lib/x86_64-linux-ohos"
     toolchain_args = {
       current_cpu = "x86_64"
     }
   }
   ```
6. **扩充原本的gcc\_toolchain模版功能**

   主要修改/build/toolchain/gcc\_toolchain.gni文件。GN工程里面默认会配置gcc\_toolchain，里面会包括一些tool，例如tool("cc")、tool("cxx")、tool("tolink")等等，编译不同的内容时调用其对应的配置项。这里主要是需要修改tool("solink")、tool("solink\_module")中的rspfile\_content配置以及tool("link")中的link\_comand配置。需要在gcc\_toolchain.gni中template("gcc\_toolchain")下添加几个参数（libs\_section\_prefix、libs\_section\_postfix 、solink\_libs\_section\_prefix、solink\_libs\_section\_postfix ）的识别。这几个参数是指向了上一步骤中配置的用于启动引导程序的.o文件。这些参数会在需要修改的rspfile\_content、link\_comand参数中用到。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/99/v3/8uotGGAUTvWjQdaE_664uw/zh-cn_image_0000002838525305.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CA2F7FF3CE3C87DBFB1E03F4EBC72461C0CB74BCAFC633128AB9011BCF0881B2)

   修改tool("solink")和tool("solink\_module")中的rspfile\_content为rspfile\_content = "-Wl,--whole-archive {{inputs}} {{solibs}} -Wl,--no-whole-archive $solink\_libs\_section\_prefix {{libs}} $solink\_libs\_section\_postfix"，这里需要用到刚刚定义的参数信息。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/vm-MJ0t1ThiCgggUIclCSw/zh-cn_image_0000002810525402.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C55751EB2EF632B0113066EEF87A420325E511381D855CECF731CAF77A5CB636)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0/v3/3Jrpc2WiSHOTYpXxD1TmTg/zh-cn_image_0000002838485335.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=5C898E09DAB6F0536C1145E631DD02531529C8AB8750D276E538A43C70ACB230)

   修改tool("link")中link\_command为link\_command = "$ld {{ldflags}}${extra\_ldflags} -o \"$unstripped\_outfile\" $libs\_section\_prefix $start\_group\_flag @\"$rspfile\" {{solibs}} {{libs}} $end\_group\_flag $libs\_section\_postfix"，这里需要用到刚刚定义的参数信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/1d/v3/1fKxePYLQnWNizn8aym7uA/zh-cn_image_0000002810365408.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=8E599CC08F9510036DC95DEC5991BA5997A963F084DA341859A9398992A36596)
7. **设置HarmonyOS的一些编译参数，将其加入到BUILDCONFIG.gn中**

   这里需要在build/config路径下新建一个ohos/BUILD.gn文件，该文件主要是定义了一个config("compiler")，该config会被注册到所有的编译目标，该config里面主要设置了基础的编译选项、宏定义等。

   此处ohos\_clang\_base\_path 的值需要对应修改为自己本地HarmonyOS SDK中的llvm的路径。具体添加内容如下：

   ```cpp
   import("//build/config/sysroot.gni")
   assert(is_ohos)

   ohos_clang_base_path = "/mnt/d/ohos/ohos-sdk/linux/native/llvm"
   ohos_clang_version = "15.0.4"

   if (is_ohos) {
     if (current_cpu == "arm") {
       abi_target = "arm-linux-ohos"
     } else if (current_cpu == "x86") {
       abi_target = ""
     } else if (current_cpu == "arm64") {
       abi_target = "aarch64-linux-ohos"
     } else if (current_cpu == "x86_64") {
       abi_target = "x86_64-linux-ohos"
     } else {
       assert(false, "Architecture not supported")
     }
   }

   config("compiler") {
     cflags = [
       "-ffunction-sections",
       "-fno-short-enums",
       "-fno-addrsig",
     ]

     cflags += [
       "-Wno-unknown-warning-option",
       "-Wno-int-conversion",
       "-Wno-unused-variable",
       "-Wno-misleading-indentation",
       "-Wno-missing-field-initializers",
       "-Wno-unused-parameter",
       "-Wno-c++11-narrowing",
       "-Wno-unneeded-internal-declaration",
       "-Wno-undefined-var-template",
       "-Wno-implicit-int-float-conversion",
     ]
     defines = [
       # The NDK has these things, but doesn't define the constants to say that it
       # does. Define them here instead.
       "HAVE_SYS_UIO_H",
     ]

     defines += [
       "OHOS",
       "__MUSL__",
       "_LIBCPP_HAS_MUSL_LIBC",
       "__BUILD_LINUX_WITH_CLANG",
       "__GNU_SOURCE",
       "_GNU_SOURCE",
     ]

     ldflags = [
       "-Wl,--no-undefined",
       "-Wl,--exclude-libs=libunwind_llvm.a",
       "-Wl,--exclude-libs=libc++_static.a",

       # Don't allow visible symbols from libraries that contain
       # assembly code with symbols that aren't hidden properly.
       # http://crbug.com/448386
       "-Wl,--exclude-libs=libvpx_assembly_arm.a",
     ]

     cflags += [ "--target=$abi_target" ]
     include_dirs = [
       "${sysroot}/usr/include/${abi_target}",
       "${ohos_clang_base_path}/lib/clang/${ohos_clang_version}/include",
     ]

     ldflags += [ "--target=$abi_target" ]

     # Assign any flags set for the C compiler to asmflags so that they are sent
     # to the assembler.
     asmflags = cflags
   }
   ```
8. **build/config/compiler/BUILD.gn中增加对is\_ohos的判断**

   保证可以正确走HarmonyOS支持的编译分支。这里主要是为了防止clang版本号校验失败导致异常。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b1/v3/QG-qLvCLRzqykzNGWeOEIQ/zh-cn_image_0000002838525307.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=3C2A23D5A83D7D9F95D661AEB7492204E7A96859A1395C6CB87C253CB14A07DE)
9. **未适配HarmonyOS的三方库走linux编译配置**

   当前部分三方库还未适配HarmonyOS，涉及到时可以先走linux的编译配置，例如：需要获取config.h文件时。

   修改modules/video\_capture的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/be/v3/gOXTSZD7RzqjW3_VJbFDaw/zh-cn_image_0000002810525404.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=131AF3AA39F3D7176DBC63C9872B9128983B28AA3068B2709A4146DC91B9C683)

   修改third\_party/zlib的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/14/v3/pwk2fE_HRGCEDKaBrFxE3Q/zh-cn_image_0000002838485337.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=CAA9430A2A3D36F1C39DD99B8797312E80F558AAFC2A287BB1F17C208DDE52AA)

   修改third\_party/libevent中的BUILD.gn。HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a0/v3/0ie8Nm86QpKhgaMM7-JVBA/zh-cn_image_0000002810365410.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=D596E3D52FA9C0DFC75E840191949E8A069882C5853A871ACDB13E61205928D1)
10. **编译**

    先通过GN命令生成对应的ninja文件，然后使用ninja编译命令进行编译。

    ```bash
    gn gen ../out/xxx --args='is_clang=true target_os="ohos" target_cpu="arm64" xxx'
    ninja -v -C ../out/xxx ${target_name} -j16
    ```

    可以根据需要在编译指令中添加对应参数信息。

    查看具体编译命令：

    可以在gn gen命令中添加--ninja-args="-v -dkeeprsp"用于查看具体编译命令，这个命令将会在编译过程中打印详细的编译命令，并且保留编译过程中生成的rsp文件。

    查看一个目标被谁依赖：

    例如gn refs out/intermediate/arm64\_72 //pc:rtc\_pc\_base。这个命令将显示与目标//pc:rtc\_pc\_base相关的所有依赖项并列出所有引用了该目标的其他目标或文件。

### 常见问题总结

在对webRTC的GN工程进行HarmonyOS工具链适配过程中，遇到了一些常见问题场景。下面针对这些问题做一个具体分析。

1. **Assertion failed. Unsupported ARM OS**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6c/v3/5Aa5RetMQDaTlznGSHPEHQ/zh-cn_image_0000002838525309.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=FCB14FB717FE88F1963D15E47036922540CC7B922D2B1E771EA1BFED11CF9D03)

   **问题原因/解决措施：**

   三方库内部没有做对is\_ohos的判断，导致走到错误分支。当前很多业务模块还未适配HarmonyOS，暂时可以走linux分支以保证正常编译。

   **具体修改：**

   修改third\_party/zlib的BUILD.gn文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/xO8yBdeNTFGOShAmEPN0oA/zh-cn_image_0000002810525406.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=DB8A0CF41A1CF69B5B71E5D1A8701B155128F738C87C54805C43F954FEE549F2)
2. **python找不到pkg-config文件：No such file or directory: 'pkg-config'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/k3Nf0mlSSmmE7JWlPr9Dpw/zh-cn_image_0000002838485339.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=BD8986AC9265B1A848BB28B785E73A0384ADA2F5EA286358EF9B5AFFA38BE11D)

   **问题原因/解决措施：**

   缺少pkg-config插件，安装该插件。

   **具体指令：**

   ```bash
   sudo apt-get install pkg-config
   ```
3. **Unknown command line argument '-split-threshold-for-reg-with-hint=0'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c2/v3/sO3dPG-rTgShRR9h4V4Qtw/zh-cn_image_0000002810365412.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=84909253B0A78AA3BED87E04425E559EB9048488C7AF18C127D0BCBCCE4469CA)

   **问题原因/解决措施：**

   编译过程中会提示部分配置不识别，需要将这些配置项删除。

   **具体修改：**

   在build/config/compiler/BUILD.gn中删除以下配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/98/v3/Bf6I5Z7qTTuMMvRryBNdOQ/zh-cn_image_0000002838525311.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=5A0018E00E1B3C3AE67E4080D5A86B4F348DEBC4AB7DEAA553A6B05EF3C15511)
4. **WARN类型导致的ERROR**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8f/v3/Xq3HAIbJR4mUh170GiODSA/zh-cn_image_0000002810525408.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=EE310272C7F3B35E56C6C02AD925DF2B154CEE676897A9A648A9910F7D042DE6)

   **问题原因/解决措施：**

   编译器驱动程序有时（很少）会在调用之前发出警告。实际的链接器需要确保这些警告是否也被视为致命错误。为了避免编译中出现因警告而造成出错，可以添加编译参数treat\_warnings\_as\_errors = false，或者去除config(treat\_warnings\_as\_errors)中配置的“-Werror”，详情如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/q_-dhq3gRRazbd1l_SC54A/zh-cn_image_0000002838485341.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=679D4AA69A9D1AD3A12FEF6C56154F8CE5082AC30EC2959B31CB1A66ABDBD952)

   **具体修改：**

   * 添加编译指令配置项treat\_warnings\_as\_errors （建议使用）

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/28/v3/TeduDGVmSEeu1ofFXa8vlQ/zh-cn_image_0000002810365414.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=484EA08008887AA2FCD73FFA3551785E82BC6502737DFD801E9D2392B59097C7)
   * 修改源代码，在build/config/compiler/BUILD.gn中删除以下配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cd/v3/QOt3rXE0QXGR2Ie1szMDkw/zh-cn_image_0000002838525313.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=563B324BC064AECC887A83D52EA410A37562CDF6B11E8A1082060B9D3845F929)
5. **error: reinterpret\_cast from 'pthread\_t' (aka 'unsigned long') to 'rtc::PlatformThreadId' (aka 'int') is not allowed**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ed/v3/1JmuvszKT7qwSHWpqsy9Bg/zh-cn_image_0000002810525410.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=B6CB8C51602675B7B9D5A5C5CAE09A4A7A9F30613C4598A355C7C21DF9C3A390)

   **问题原因/解决措施：**

   rtc\_base/platform\_thread\_types.cc未识别到is\_ohos导致内部走错分支导致异常。目前HarmonyOS支持的接口是gettid()，rtc\_base/platform\_thread\_types.cc需要识别到is\_ohos然后调用gettid()。由于当前很多业务模块还未进行识别，暂时需要走linux分支，故需要保留linux的定义。

   **具体修改：**

   * 首先需要在根目录的BUILD.gn中配置识别HarmonyOS系统的变量is\_ohos：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a/v3/qNSPFCNwQHa1mOdP0IHZ7A/zh-cn_image_0000002838485343.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=C84489ACB55ABAA09F813E172E2DB6CB0A9298CABBF7BCADEB81C521F24E1305)
   * 修改rtc\_base/platform\_thread\_types.cc业务代码：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2d/v3/LoPEuaq9S42Xe9e6S67KSQ/zh-cn_image_0000002810365416.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=903757E33982026D3FAE0B24611669E6B15573E6F8AF1BFF6C34DCE4BAD39DF9)
6. **fatal error: 'config.h' file not found**

   **fatal error: 'sys/queue.h' file not found**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/bd/v3/taqzkYldTrGhTAFvOaqcFg/zh-cn_image_0000002838525315.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=EDF37B8DE5C57261A79C3683652C6DBA187528BE705EC037481FD55E6F06355E)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e6/v3/N9i72ckeQN6W2dq9OOASog/zh-cn_image_0000002810525412.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=9692987B17F75063D3346C70E4CCD51595994DD4F04119D0C1455DD16EEA395B)

   **问题原因/解决措施：**

   找不到config.h头文件，libevent尚未适配HarmonyOS，需要添加is\_ohos的判断并走linux的文件路径寻找config.h。

   找不到'sys/queue.h'文件，HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。

   **具体修改：**

   修改third\_party/libevent中的BUILD.gn。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/61/v3/wjXvl5Z1Qna4U1b6m7jdEQ/zh-cn_image_0000002838485345.png?HW-CC-KV=V1&HW-CC-Date=20261218T232906Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C88A999A70CFD868F3D25B4CE855B379D0C6C821C1F3F4BB617EDC2FB69916A)
