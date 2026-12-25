---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/fast-solver-polynomial
title: 使用PolyRoot求解多项式根
breadcrumb: 指南 > 系统 > 基础功能 > FAST Kit（算法加速服务） > 规划求解 > 使用PolyRoot求解多项式根
category: harmonyos-guides
scraped_at: 2026-12-25T07:59:55+08:00
doc_updated_at: 2026-11-30
content_hash: sha256:de0f76a95e3d38cb40aea3bc5a2a67c0ee06d570b1b2b32df2cafe195bdfb7b6
---

多项式零点求解器（Polynomial Root Solver）用于计算一元多项式的实数根。其接收稀疏格式的多项式描述作为输入进行零点求解，适用于计算机辅助设计、信号处理、控制理论等需要高精度多项式根计算的场景。

其相关定义如下：多项式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ae/v3/3BNI-OeHSRaJMIujWtSSxA/zh-cn_image_0000002812585474.png?HW-CC-KV=V1&HW-CC-Date=20261224T235955Z&HW-CC-Expire=31536000000&HW-CC-Sign=DD6D31635177695CF088D6F878F261078F3182D14AB0F8740A326855A3905CFE)由稀疏格式的FAST\_Poly结构体描述，其中coeff数组存储各项系数，pow数组存储对应指数，且需按指数升序排列。例如多项式![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/ad/v3/gOOkBBqKTkKP8yXAEacKLQ/zh-cn_image_0000002812745478.png?HW-CC-KV=V1&HW-CC-Date=20261224T235955Z&HW-CC-Expire=31536000000&HW-CC-Sign=3818A8235AFED8D524A987E8BC8E23F845BBC91AFF219BC5E67CAFF782D8C556)可表示为coeff={1, -2, 3}，pow={0, 1, 2}。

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
