---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/toolchain-gn-build-project
title: GN构建工程配置HarmonyOS编译工具链
breadcrumb: 指南 > NDK开发 > 编译工具链 > GN构建工程配置HarmonyOS编译工具链
category: harmonyos-guides
scraped_at: 2026-12-27T07:29:22+08:00
doc_updated_at: 2026-12-24
content_hash: sha256:d05acbdb700fc946cce7dfa1091fbf7e4bd9ed8955ae732365a6ef7e170ac522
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/0e/v3/AUk99YwaTA6yPjlWrBdscQ/zh-cn_image_0000002815579530.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=25484D8DF27820C851C7767C49F4993F2B7EBB617CCA59B5F2257590E30E1EAE)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/c0/v3/Uoc3Ga1ERqyiunXllMCJmQ/zh-cn_image_0000002843859273.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=629FD90F8F95B90C899F4672ECBB3B1869318E0B377067A9C39C35FB8452B2EB)

   判断python是否安装成功：

   输入python显示python版本即可。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/40/v3/CuZQ3XaSQvC2H64Dw2pQug/zh-cn_image_0000002843779293.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=9C1EF5E729AEF6BAD3B48691E325213E338DDFAACD04F74A1D68EFCB24F2701C)

## GN构建工程适配流程

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/2b/v3/5X24pouiS1mmxn04iZDnqQ/zh-cn_image_0000002815739502.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=822E4F1492E5B656711F4898BC03E59D65BCBF4BDC66024DEE7C3623873E2CFB)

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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/74/v3/V7rtIZdjREmL4rVwGuw32Q/zh-cn_image_0000002815579532.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=5CED4A6C709B213886B66E18B9A767D159762223AAA2CEB2548425AE2E698A6A)
2. **设置HarmonyOS平台clang工具链相关路径**

   不同平台的工具链会有一些差别，所以需要使用HarmonyOS的工具链。这里主要修改config/clang/clang.gni文件。.gni文件类似于GN的头文件，会被import到各个.gn文件中使用其定义的一些变量。该文件中的核心修改点在于配置指向HarmonyOS SDK的工具链路径。另外还需修改clang\_use\_chrome\_plugins的值为false，HarmonyOS中默认clang\_use\_chrome\_plugins值为false，不设置可能会报错find-bad-constructs文件找不到。

   此处ohos\_sdk\_native\_root的值需要对应修改为自己本地HarmonyOS SDK中的native的路径。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/6e/v3/MuHuFk0ET5uHdhI1RtUDiw/zh-cn_image_0000002843859275.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=FA45A67470D0FB02C848C0522D12ACF7F5075507C094D5E8255A48F35C4D68C0)
3. **设置HarmonyOS平台sysroot路径**

   这里主要修改build/config/sysroot.gni文件，sysroot里面包含了许多头文件搜索路径，配置了sysroot之后，编译过程中会去该目录下搜索需要的头文件。SDK里面会提供大量的头文件，这些头文件都会放在sysroot目录下，所以需要引入HarmonyOS对应的sysroot。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8/v3/ZZ1S3rwxQuuzXtmEfNtLHQ/zh-cn_image_0000002843779295.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=B1318C069621ACDCA159DD7031BAA20CFE2122353B8D5779CEF415B9A4B5F866)
4. **修改HarmonyOS平台clang版本**

   这里主要修改build/toolchain/toolchain.gni文件，在该文件中配置HarmonyOS对应的clang版本号。具体修改点如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/11/v3/GOzG13xFSWCrpXLUtcjR6g/zh-cn_image_0000002815739504.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=D3FE2FBB27574CE4827E48EB44DB18D3307C11EB8FF523D922C2D6882753CF7C)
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

   主要修改/build/toolchain/gcc\_toolchain.gni文件。GN工程里面默认会配置gcc\_toolchain，里面会包括一些tool，例如tool("cc")、tool("cxx")、tool("tolink")等等，编译不同的内容时调用其对应的配置项。这里主要是需要修改tool("solink")、tool("solink\_module")中的rspfile\_content配置以及tool("link")中的link\_command配置。需要在gcc\_toolchain.gni中template("gcc\_toolchain")下添加几个参数（libs\_section\_prefix、libs\_section\_postfix 、solink\_libs\_section\_prefix、solink\_libs\_section\_postfix ）的识别。这几个参数是指向了上一步骤中配置的用于启动引导程序的.o文件。这些参数会在需要修改的rspfile\_content、link\_command参数中用到。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/34/v3/F3grrY0pSA6a2YequlT6Wg/zh-cn_image_0000002815579534.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=13A6145E0551DA808DB8EAB1FAF5D12F04BE1F6D86171059D254A616C6378F79)

   修改tool("solink")和tool("solink\_module")中的rspfile\_content为rspfile\_content = "-Wl,--whole-archive {{inputs}} {{solibs}} -Wl,--no-whole-archive $solink\_libs\_section\_prefix {{libs}} $solink\_libs\_section\_postfix"，这里需要用到刚刚定义的参数信息。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8e/v3/AV8l_KaeSfOU_VgZ9RcJew/zh-cn_image_0000002843859277.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=245CF73EA907B1E4EB4D61F86A6F3B4E12D4FCF1DA0AC770A92E943EB5D6E41A)

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/cb/v3/c2WPaVxGTF6z2jYDK9s_Kw/zh-cn_image_0000002843779297.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=B43F001A41D8457192265034FA9AE7C35B77041BB417FE853D21D73F189DF8A6)

   修改tool("link")中link\_command为link\_command = "$ld {{ldflags}}${extra\_ldflags} -o \"$unstripped\_outfile\" $libs\_section\_prefix $start\_group\_flag @\"$rspfile\" {{solibs}} {{libs}} $end\_group\_flag $libs\_section\_postfix"，这里需要用到刚刚定义的参数信息。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/8b/v3/558YdK24TcaCNNXj8bqNjA/zh-cn_image_0000002815739506.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=4C26A57361826E31E51F6090E729E6980149E68FFA947040670DAC1E5DE11F16)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/15/v3/FfnXST-dQT6k8yHVWSzS0g/zh-cn_image_0000002815579536.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=CF8807FD7658A2EBE8B85D5739D9BF69F0BAFDC5C629FAE550EF400BBD5D24B1)
9. **未适配HarmonyOS的三方库走linux编译配置**

   当前部分三方库还未适配HarmonyOS，涉及到时可以先走linux的编译配置，例如：需要获取config.h文件时。

   修改modules/video\_capture的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b8/v3/OYYMk47ZSLanbZ1vQQYgtQ/zh-cn_image_0000002843859279.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=80B18B875EFC5A98F72EB218BC08FB6CCFE393D34D758DD4A97F38DE3355FB5E)

   修改third\_party/zlib的BUILD.gn。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/80zFXw06Q5qwobJSCLetqQ/zh-cn_image_0000002843779299.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=A94482183ADFF77C93C4EFB9C94A816CA58A38D3AB7CB1AE713B1EFA68C1A849)

   修改third\_party/libevent中的BUILD.gn。HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。具体修改如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/54/v3/mbih2mLZT4C_KWnQ1BBYsw/zh-cn_image_0000002815739508.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=FE1EC095EAE141F07304132F64104F19DDEFE0FC328A3B70C11654DAEA3F0E7D)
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

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/80/v3/IXz2d3-USumnwVetcJ-lFQ/zh-cn_image_0000002815579538.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=208C86D15DC1884443CDA00BD55AAA1B21E9C1F465087EC6297CCCBB575896FE)

   **问题原因/解决措施：**

   三方库内部没有做对is\_ohos的判断，导致走到错误分支。当前很多业务模块还未适配HarmonyOS，暂时可以走linux分支以保证正常编译。

   **具体修改：**

   修改third\_party/zlib的BUILD.gn文件。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7e/v3/MGVZf3NjRlSNwn1rdR2t-g/zh-cn_image_0000002843859281.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=F625F6DA3DA10D1C1D1150AD032BBA8C7B49FF0A6FDC2600992043A92207959F)
2. **python找不到pkg-config文件：No such file or directory: 'pkg-config'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b3/v3/ZB61whXTQ0WqXdHWnVn0bg/zh-cn_image_0000002843779301.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=F0FEE55E71A9F6BEC79C689F6F911E7CCCECDD8EB9C5D5ADF47091CBF81DFD66)

   **问题原因/解决措施：**

   缺少pkg-config插件，安装该插件。

   **具体指令：**

   ```bash
   sudo apt-get install pkg-config
   ```
3. **Unknown command line argument '-split-threshold-for-reg-with-hint=0'**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/a6/v3/RRn1l04mT9yZZ6wc6__Zsg/zh-cn_image_0000002815739510.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=FD2F645E62F40A8DC916C1AAAC290B522A4DCEB2848820D0FBD1261CC8F76E93)

   **问题原因/解决措施：**

   编译过程中会提示部分配置不识别，需要将这些配置项删除。

   **具体修改：**

   在build/config/compiler/BUILD.gn中删除以下配置。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/WGX5VYxKSNqVWK8Zx1vGYQ/zh-cn_image_0000002815579540.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=B525CF4AEC6E2B13310DA115B6385B537181F2EE18FC95605FC80B16F5CA7CC6)
4. **WARN类型导致的ERROR**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/7b/v3/nqx9ey0JSHm1z-oDjHaFBg/zh-cn_image_0000002843859283.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=19F03917E969062FD56D72089E82B5090A125D6FA495AEA09E6C8066CB1D311C)

   **问题原因/解决措施：**

   编译器驱动程序有时（很少）会在调用之前发出警告。实际的链接器需要确保这些警告是否也被视为致命错误。为了避免编译中出现因警告而造成出错，可以添加编译参数treat\_warnings\_as\_errors = false，或者去除config(treat\_warnings\_as\_errors)中配置的“-Werror”，详情如下：

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/b5/v3/wb8YvEOURtuMbGEyRYlfGg/zh-cn_image_0000002843779303.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=25563C13939A8EE23CDE9568BBD4DBB9A480A1518F425E463CA9C39023A99329)

   **具体修改：**

   * 添加编译指令配置项treat\_warnings\_as\_errors （建议使用）

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/87/v3/qPetk3wxQzm7o-Aj5hJ4HA/zh-cn_image_0000002815739512.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=3883872E944075CE4800827142D2D6419CA56370D4714C4262D8860AC8CEB6E9)
   * 修改源代码，在build/config/compiler/BUILD.gn中删除以下配置。

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/aa/v3/H5tqaLUlQw2S1dU7REG78w/zh-cn_image_0000002815579542.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=AC23045253C38FEA044455F3359F1DCB72BA035D651B50789364E7A5649A9341)
5. **error: reinterpret\_cast from 'pthread\_t' (aka 'unsigned long') to 'rtc::PlatformThreadId' (aka 'int') is not allowed**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/9d/v3/VsLucz35RkWQcf9878cY5g/zh-cn_image_0000002843859285.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=1BF9B9DB410DF6DE4819CD2880E04C1D1B876BF2C8D043ECE7C07A062770FC41)

   **问题原因/解决措施：**

   rtc\_base/platform\_thread\_types.cc未识别到is\_ohos导致内部走错分支导致异常。目前HarmonyOS支持的接口是gettid()，rtc\_base/platform\_thread\_types.cc需要识别到is\_ohos然后调用gettid()。由于当前很多业务模块还未进行识别，暂时需要走linux分支，故需要保留linux的定义。

   **具体修改：**

   * 首先需要在根目录的BUILD.gn中配置识别HarmonyOS系统的变量is\_ohos：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/30/v3/9naFEee7R6K6GCPrehKO1A/zh-cn_image_0000002843779305.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=C04487B49237CA6C42CEE5B49F08C8C90FEA0000123B5559E77EE684B90B6A06)
   * 修改rtc\_base/platform\_thread\_types.cc业务代码：

     ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/68/v3/2XaHymGlTxSEWFK8C18urw/zh-cn_image_0000002815739514.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=0C6E0451A00AAAB13386EB7024AE7774E24941A92F55D78A420D790490548E76)
6. **fatal error: 'config.h' file not found**

   **fatal error: 'sys/queue.h' file not found**

   **问题详情：**

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/86/v3/WmqGb6TVRsSxWDjfQQltzg/zh-cn_image_0000002815579544.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=D38200518C2384D7B6F4F64A5E9CDC3F1F2D57602B3B48B2E0FA0F034B1A5912)![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/12/v3/Huf6esAoQEa5JS6HUv49AQ/zh-cn_image_0000002843859287.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=F133EE59488A1AD302C3215B0F2152EC8ABBDE5293DD82C7F65208F532234B7D)

   **问题原因/解决措施：**

   找不到config.h头文件，libevent尚未适配HarmonyOS，需要添加is\_ohos的判断并走linux的文件路径寻找config.h。

   找不到'sys/queue.h'文件，HarmonyOS SDK中没有queue.h头文件，需要使用compat dir目录下的queue.h头文件。

   **具体修改：**

   修改third\_party/libevent中的BUILD.gn。

   ![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/73/v3/zS1Ur-eSRsy5_mSIpniccw/zh-cn_image_0000002843779307.png?HW-CC-KV=V1&HW-CC-Date=20261226T232922Z&HW-CC-Expire=31536000000&HW-CC-Sign=43B6B7E8821FAE0FF5E65F368C61F333E3369DCD5CF949C5C84099AB7007C552)
