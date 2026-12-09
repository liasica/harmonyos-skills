---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/fast-solver-polynomial
title: 使用PolyRoot求解多项式根
breadcrumb: 指南 > 系统 > 基础功能 > FAST Kit（算法加速服务） > 规划求解 > 使用PolyRoot求解多项式根
category: harmonyos-guides
scraped_at: 2026-12-09T12:38:05+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:13c058359eb2fd413c5aeaf04ad69ee9643d0dac7fe25784f5e04263349fca0a
---

多项式零点求解器（Polynomial Root Solver）用于计算一元多项式的实数根。其接收稀疏格式的多项式描述作为输入进行零点求解，适用于计算机辅助设计、信号处理、控制理论等需要高精度多项式根计算的场景。

其相关定义如下：多项式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/e2/v3/oN9WJKDwT7a4-Z_HjRu43Q/zh-cn_image_0000002829747373.png?HW-CC-KV=V1&HW-CC-Date=20261209T043805Z&HW-CC-Expire=31536000000&HW-CC-Sign=01BEAF2821A57D07BFC9E5F479DC29CB6076E5909DC4037A3A10BE132228090F)由稀疏格式的FAST\_Poly结构体描述，其中coeff数组存储各项系数，pow数组存储对应指数，且需按指数升序排列。例如多项式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/69/v3/BXTE4ijeTe-JWZoU7l9vxA/zh-cn_image_0000002801307522.png?HW-CC-KV=V1&HW-CC-Date=20261209T043805Z&HW-CC-Expire=31536000000&HW-CC-Sign=F4817B7420493E1E9255165C1FFCCF401C8C0364498C12C59351080CB8E6074E)可表示为coeff={1, -2, 3}，pow={0, 1, 2}。

## 接口说明

具体API说明详见[接口文档](../harmonyos-references/fast-kit-fast.md)。

| 名称 | 描述 |
| --- | --- |
| [FAST\_ErrorCode](../harmonyos-references/fast-kit-fast.md#fast_errorcode-1) [HMS\_FAST\_PolyRoot\_ComputeRoots](../harmonyos-references/fast-kit-fast.md#hms_fast_polyroot_computeroots) (const [FAST\_Poly](../harmonyos-references/fast-kit--fast-poly.md) \*poly, const size\_t maxRootCount, double \*root, size\_t \*rootCount) | 计算多项式的给定数量的实根。 |
| [FAST\_ErrorCode](../harmonyos-references/fast-kit-fast.md#fast_errorcode-1) [HMS\_FAST\_PolyRoot\_ComputeSingle](../harmonyos-references/fast-kit-fast.md#hms_fast_polyroot_computesingle) (const [FAST\_Poly](../harmonyos-references/fast-kit--fast-poly.md) \*poly, double \*root) | 计算多项式的绝对值最大的实根。 |
| [FAST\_ErrorCode](../harmonyos-references/fast-kit-fast.md#fast_errorcode-1) [HMS\_FAST\_PolyRoot\_ComputeRootIntervals](../harmonyos-references/fast-kit-fast.md#hms_fast_polyroot_computerootintervals) (const [FAST\_Poly](../harmonyos-references/fast-kit--fast-poly.md) \*poly, const size\_t maxRootCount, double \*leftBoundary, double \*rightBoundary, size\_t \*rootCount) | 计算多项式给定数量的实根的隔离区间，输出每个实根的左右边界。 |

## 开发步骤

1. 在CMake脚本中链接相关动态库。

   ```cmake
   find_library(
       lib_fast_solver
       NAMES fast_solver
   )
   target_link_libraries(entry PRIVATE ${lib_fast_solver})
   ```
2. 构造FAST\_Poly结构体，填充系数数组coeff和指数数组pow（需按指数升序排列）。
3. 调用API(HMS\_FAST\_PolyRoot\_ComputeRoots)计算多项式的根。

   ```cpp
   #include <cstdio>
   #include <cstdlib>
   #include "FASTKit/fast_solver_polynomial.h"

   int main() {
       // 构造多项式 f(x) = x^2 - 3x + 2 = (x-1)(x-2)，根为 1.0 和 2.0
       // 系数数组：[常数项, 一次项系数, 二次项系数]
       double coeff[] = {2.0, -3.0, 1.0};
       // 指数数组：[对应项的指数]
       uint32_t pow[] = {0, 1, 2};
       size_t length = 3;

       // 初始化FAST_Poly结构体
       FAST_Poly poly;
       poly.coeff = coeff;
       poly.pow = pow;
       poly.length = length;

       // 定义存储根的数组和根的数量
       double roots[2];
       size_t rootCount = 0;
       FAST_ErrorCode ret;

       // 调用API计算多项式的根
       ret = HMS_FAST_PolyRoot_ComputeRoots(&poly, 2, roots, &rootCount);
       if (ret != FAST_ERROR_CODE_SUCCESS) {
           printf("Failed to compute roots: %d\n", ret);
           return ret;
       }

       printf("Found %zu roots:\n", rootCount);
       for (size_t i = 0; i < rootCount; ++i) {
           printf("  root[%zu] = %f\n", i, roots[i]);
       }

       /*
        * Found 2 roots:
        *   root[0] = 1.000000
        *   root[1] = 2.000000
        */

       printf("ret = %d\n", ret);
       return 0;
   }
   ```

## 注意事项

1. 构造FAST\_Poly结构体，填充系数数组coeff和指数数组pow（需按指数升序排列）。
2. 若pow数组未按指数升序排列，则函数将返回错误码FAST\_ERROR\_CODE\_ILLEGAL\_INPUT，表示输入参数非法。
