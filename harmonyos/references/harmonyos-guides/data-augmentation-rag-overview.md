---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-augmentation-rag-overview
title: RAG概述
breadcrumb: 指南 > 应用框架 > Data Augmentation Kit（数据增强服务） > RAG > RAG概述
category: harmonyos-guides
scraped_at: 2026-12-27T07:27:59+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:c1b7ad321d08ab26882ebf021ca64eddacd4bcf827479c14d7791881d1a713b0
---

RAG（Retrieval-Augmented Generation，检索增强生成）融合了智能检索与知识库技术，通过知识库驱动内容生成，具备强大的可解释性和深度定制能力。应用可通过接入Data Augmentation Kit提供的[RAG](../harmonyos-references/dataaugmentation-rag-api.md)能力，快速实现知识问答、智慧助手等业务场景。本模块还支持通过模板灵活配置RAG运行的核心参数，实现全流程的深度定制。

其工作原理为：请求大语言模型解析用户问题，智能检索知识库内容，最终由大模型融合检索结果并生成自然流畅的回复。下文将以流式的知识问答场景为例，详细说明RAG的使用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/4f/v3/OEFJ-DX0RlG_YEG_r8KNPw/zh-cn_image_0000002843777971.png?HW-CC-KV=V1&HW-CC-Date=20261226T232759Z&HW-CC-Expire=31536000000&HW-CC-Sign=8D8BCB5B3CFA60CB4CE6517D8CF85564E35A1C5263998BDC7461CBDADACE4049)
