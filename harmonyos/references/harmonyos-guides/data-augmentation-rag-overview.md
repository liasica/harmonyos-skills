---
url: https://developer.huawei.com/consumer/cn/doc/harmonyos-guides/data-augmentation-rag-overview
title: RAG概述
breadcrumb: 指南 > 应用框架 > Data Augmentation Kit（数据增强服务） > RAG > RAG概述
category: harmonyos-guides
scraped_at: 2026-12-15T22:57:15+08:00
doc_updated_at: 2026-04-20
content_hash: sha256:a31c77dda1fd1d8b71e458550b71b1f27e33fe6ddd186f49a151bad865b1391c
---

RAG（Retrieval-Augmented Generation，检索增强生成）融合了智能检索与知识库技术，通过知识库驱动内容生成，具备强大的可解释性和深度定制能力。应用可通过接入Data Augmentation Kit提供的[RAG](../harmonyos-references/dataaugmentation-rag-api.md)能力，快速实现知识问答、智慧助手等业务场景。本模块还支持通过模板灵活配置RAG运行的核心参数，实现全流程的深度定制。

其工作原理为：请求大语言模型解析用户问题，智能检索知识库内容，最终由大模型融合检索结果并生成自然流畅的回复。下文将以流式的知识问答场景为例，详细说明RAG的使用。

![](https://contentcenter-vali-drcn.dbankcdn.cn/pvt_2/DeveloperAlliance_scene_100_1/63/v3/HGRp1XtTQAuRtCCcM8ez4w/zh-cn_image_0000002805985608.png?HW-CC-KV=V1&HW-CC-Date=20261215T145715Z&HW-CC-Expire=31536000000&HW-CC-Sign=3FCF115ED4F3225F113ABCA87A7A23CADCADCBD765BBD40B13B2803676BA3900)
