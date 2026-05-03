# AI Video Production Pipeline
多Agent协同短视频制作流水线

[![Status](https://img.shields.io/badge/status-planning-blue)]()
[![License](https://img.shields.io/badge/license-MIT-green)]()

> 一套由**8个专业Agent**组成的短视频制作团队，覆盖从选题调研到成品交付的全流程。让AI各司其职，人类只需"定方向"和"看成品"。

---

## 📖 项目介绍

### 为什么做这个？

一个人做抖音短视频太慢：选题→搜资料→写文案→配图→录音→剪辑→发布，一条60秒视频耗时2小时以上。用LLM写文案再手工剪，也只是省了半个环节。

这套项目的核心假设是：**把视频制作拆成多个专业岗位，每个岗位由专门的Agent负责，通过流水线方式协作，把10步串行变成6-8步并行，总耗时从2小时压缩到10分钟。**

### 团队阵容

| 岗位 | Agent | 原型类比 | 核心能力 |
|------|-------|---------|---------|
| 项目经理 | `Orchestrator` | 导演/制作人 | 需求理解、任务编排、质量判断 |
| 调研 | `Researcher` | 记者 | 信息检索、热点捕捉、资料提取 |
| 文案 | `Copywriter` | 编剧 | 抖音风写作、节奏把控、创意输出 |
| 配图 | `Illustrator` | 平面设计师 | AI图像生成、风格一致性、Prompt工程 |
| 配音 | `Voice` | 配音演员 | 文本转语音、情感表达、发音准确 |
| 字幕 | `Captioner` | 字幕组 | 时间轴对齐、断句优化、重点高亮 |
| 剪辑 | `Editor` | 后期剪辑 | 视频合成、动效添加、BGM适配 |
| 质检 | `QC` | 审片员 | 多模态检查、规则执行、评分输出 |

### 适用场景

- **企业技术科普**（芯片、汽车、医疗等B端行业）
- **产品展示**
- **知识分享/课程切片**
- **需要稳定日更的内容创作者**

---

## 🏗 项目结构

```
ai-video-production-pipeline/
├── README.md                    # 项目介绍
├── ARCHITECTURE.md              # 整体架构设计
├── ROADMAP.md                   # 开发路线图
│
├── agents/                      # 各Agent定义与接口
│   ├── orchestrator.md          # 项目经理Agent
│   ├── researcher.md            # 调研Agent
│   ├── copywriter.md            # 文案Agent
│   ├── illustrator.md           # 图像Agent
│   ├── voice.md                 # 语音Agent
│   ├── captioner.md             # 字幕Agent
│   ├── editor.md                # 剪辑Agent
│   └── qc.md                    # 质检Agent
│
├── flows/                       # 工作流定义
│   ├── standard-flow.md         # 标准流水线(60s科普视频)
│   ├── short-flow.md            # 快速版(30s爆款视频)
│   └── variant-maker.md         # 单品展示流程
│
├── docs/                        # 文档
│   ├── pain-points.md           # 痛点分析(核心文档)
│   ├── agent-protocol.md        # Agent间通信协议
│   ├── cost-analysis.md         # 成本分析
│   └── setup-guide.md           # 部署指南
│
└── assets/                      # 静态资源
    ├── architecture-diagram.txt # 架构图(文本版)
    └── flow-diagram.txt         # 流程图(文本版)
```

---

## 🚀 快速体验（概念验证）

当前项目处于**规划阶段**，以下是最小可用的验证思路：

```
1. 准备: 配置调研工具(Tavily) + 文案模型(GPT-4/DeepSeek)
2. 运行: 输入选题 → 自动生成完整脚本(含口播词+分镜+配图需求)
3. 人工: 海川用剪映/CapCut手动做视频
4. 对比: 记录AI脚本质量 + 人工剪辑时长 → 判断是否值得升级
```

查看 [部署指南](docs/setup-guide.md) 了解更多。

---

## 🔍 核心痛点

> 详见 [痛点分析](docs/pain-points.md)

最关键的8个问题：

| # | 痛点 | 严重度 | 系统级 |
|---|------|--------|--------|
| 1 | Agent间"翻译损耗"——各环节没有统一数据接口 | 🔴 P0 | ✅ |
| 2 | 质检Agent的能力悖论——模型自检等于没检 | 🔴 P0 | ✅ |
| 3 | 图像Agent的技术细节幻觉——专业图形画不对 | 🟡 P1 | |
| 4 | 剪辑效果天花板——PPT式拼接 vs 抖音级动效 | 🟡 P1 | |
| 5 | 项目经理的失败诊断困难——回退路径不明 | 🟡 P1 | ✅ |
| 6 | 成本模型不统一——各工具计费方式各异 | 🟢 P2 | ✅ |
| 7 | "人感"不可替代——纯AI视频完播率低 | 🟢 P2 | |
| 8 | 选题无法自动化——军工行业安全敏感性 | 🟢 P2 | |

---

## 📦 依赖工具清单

| 能力 | 工具/模型 | 成本模型 |
|------|----------|---------|
| 项目经理 | GPT-4 / Claude 3.5 Sonnet / DeepSeek | API按token |
| 文案 | GPT-4 / Claude / Gemini Pro | API按token |
| 调研 | Tavily / Brave Search API | 免费~付费 |
| 图像 | Midjourney / DALL-E 3 / 通义万相 | 按张 |
| 语音 | ElevenLabs / Azure TTS | 按字符 |
| 字幕 | Whisper + LLM | 免费~API |
| 剪辑 | CapCut API / FFmpeg+Python | 免费~付费 |
| 质检 | GPT-4V / Claude Vision | API按token |

---

## 🤝 贡献

- 活文档：本项目的Agent定义和流程图都是可执行的设计文档
- 欢迎提Issue讨论Agent细化方案或流程优化

---

## 📄 License

MIT
