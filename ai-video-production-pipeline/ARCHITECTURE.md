# 架构设计

> AI Video Production Pipeline | 系统架构总览

---

## 一、整体架构

```
                      ┌──────────────────┐
                      │     人类老板      │
                      │    (海川)        │
                      │ 定方向 / 终验收   │
                      └────────┬─────────┘
                               │
                         ╔═════╧══════╗
                         ║  用户界面    ║
                         ║ (指令输入)   ║
                         ╚═════╤══════╝
                               │
                   ┌───────────┴───────────┐
                   │       Orchestrator     │
                   │    (项目经理Agent)     │
                   │   · 任务拆解与编排      │
                   │   · 调度与错误处理      │
                   │   · 质量门控           │
                   │   · 人机交互           │
                   └───────┬───────────────┘
                           │
         ┌─────────────────┼─────────────────┐
         │                 │                 │
         ▼                 ▼                 ▼
   ┌──────────┐    ┌──────────┐    ┌──────────┐
   │ Researcher│    │Copywriter│    │     .    │
   │ (调研)    │    │ (文案)   │    │     .    │
   └─────┬────┘    └─────┬────┘    │     .    │
         │               │         └──────────┘
         ▼               │
   ┌──────────┐          │
   │  Tavily  │  ┌───────┴───────────────┐
   └──────────┘  │     并行执行层        │
                 │  ┌─────┐  ┌────────┐  │
                 │  │Voice│  │Illustr.│  │
                 │  └──┬──┘  └───┬────┘  │
                 │     │         │       │
                 │  ┌──▼─────────▼────┐  │
                 │  │    Captioner    │  │
                 │  │   (字幕)       │  │
                 │  └───────┬────────┘  │
                 └──────────┼───────────┘
                            │
                            ▼
                     ┌──────────┐
                     │  Editor  │
                     │ (剪辑)   │
                     └────┬─────┘
                          │
                          ▼
                     ┌──────────┐
                     │    QC    │
                     │ (质检)   │
                     └────┬─────┘
                          │
                     ┌────▼─────┐
                     │成品交付   │
                     │(视频文件) │
                     └──────────┘
```

## 二、分层说明

### 2.1 人类层

唯一必须人工参与的环节：
- **选题决策**：给定3-5个选题方向，人类选择其中一个
- **最终验收**：看成品视频，说"发"或"改"

目标状态（未来）：人类只需说"好，发吧"，其他全部自动化。

### 2.2 编排层（Orchestrator）

核心控制单元。与非技术层的区别：
- 不直接参与内容创作
- 负责**编排、调度、翻译、门控**
- 是唯一直接与人类交互的Agent

职责分解：

```
接收输入 → 任务拆解 → 编排流水线
  │          ├─ 确定步骤
  │          ├─ 确定依赖关系
  │          └─ 确定各步骤接收者
  │
  ▼
分发任务 → 等待结果 → 检查质量
  │                     ├─ 通过 → 下一个
  │                     └─ 不通过 → 退回重做
  │
  ▼
汇总 → 最终检查 → 交付人类
```

### 2.3 执行层

按串行/并行混合方式执行的具体Agent。分两大类：

**串行链：** Researcher → Copywriter（有数据依赖，前一步输出是后一步的输入）

**并行组：** Illustrator + Voice + Captioner（无数据依赖，可同时执行）

**汇合点：** Editor（需要上游所有产物才能开始）

### 2.4 工具层

对接外部API和工具：

| 工具 | Agent | 协议 | 成本 |
|------|-------|------|------|
| Tavily Search | Researcher | REST API | 免费1000次/日 |
| Midjourney/DALL-E | Illustrator | REST API / Discord | 按张付费 |
| ElevenLabs | Voice | REST API | 按字符付费 |
| Whisper | Captioner | 本地运行 | 免费 |
| FFmpeg/CapCut | Editor | CLI / API | 免费~付费 |

## 三、数据流转

### 3.1 核心数据结构：Project Bundle

所有Agent通过统一的Project Bundle传递数据：

```json
{
  "projectId": "20260503-001",
  "meta": {
    "topic": "3D芯片封装科普",
    "platform": "抖音",
    "targetDuration": 60,
    "style": "技术科普·通俗化",
    "status": "in_progress"
  },
  "script": {
    "title": "3D芯片封装：为什么手机越来越小？",
    "narration": "...",
    "scenes": [
      {"start": 0, "end": 3, "description": "...", "narration": "...", "keywords": "..."}
    ],
    "tags": ["#芯片封装", "#3D封装"],
    "description": "3D封装让手机变薄的秘密"
  },
  "images": {
    "coverPrompt": "...",
    "scenes": [{"sceneId": 1, "url": "...", "prompt": "..."}]
  },
  "audio": {
    "voiceUrl": "...",
    "duration": 58.5,
    "model": "elevenlabs-multilingual-v2"
  },
  "captions": [
    {"start": 0.0, "end": 3.0, "text": "...", "highlight": ["越来越小"]}
  ],
  "video": {
    "url": "...",
    "duration": 60,
    "resolution": "1080p",
    "qcScore": 8.2
  }
}
```

### 3.2 信息流向

```
Researcher ──→ ProjectBundle.report
Copywriter ──→ ProjectBundle.script
               ├──→ Illustrator → ProjectBundle.images
               └──→ Voice → ProjectBundle.audio
Captioner ──→ 输入: script.scenes + audio → ProjectBundle.captions
Editor ──→ 输入: images + audio + captions → ProjectBundle.video
QC ──→ 输入: ProjectBundle → 输出: ProjectBundle.video.qcScore
```

## 四、通信协议

每个Agent遵循统一的输入输出接口：

```
输入: AgentTask
  ├── taskId: string
  ├── projectId: string
  ├── instruction: string (自然语言指令)
  ├── context: ProjectBundle 或子集
  ├── constraints: {maxTokens, timeout, format}
  └── outputFormat: "markdown" | "json" | "file"

输出: AgentResult
  ├── taskId: string
  ├── status: "success" | "failure" | "partial"
  ├── output: any
  ├── projectBundle: ProjectBundle (更新后的完整bundle)
  ├── meta: {duration, cost, model}
  └── error?: {code, message}
```

## 五、部署模式

### 5.1 集中式（当前可行）

所有Agent运行在同一个宿主环境（如OpenClaw），Orchestrator通过API调用各Agent。

```
[OpenClaw]
  ├── Orchestrator (DeepSeek API)
  ├── Researcher (API: Tavily)
  ├── Copywriter (API: GPT-4)
  ├── Illustrator (API: DashScope/Midjourney)
  ├── Voice (API: ElevenLabs)
  ├── Captioner (Local: Whisper)
  ├── Editor (Local: FFmpeg Python)
  └── QC (API: GPT-4V)
```

### 5.2 分布式（长期目标）

各Agent部署在独立环境，通过消息队列通信。

```
[编排层]       [执行层集群]
Orchestrator ←→ Agent Pod 1 (Researcher)
               ←→ Agent Pod 2 (Copywriter)
               ←→ Agent Pod 3 (Illustrator)
               ...
```

## 六、错误处理策略

| 错误类型 | 处理方式 |
|---------|---------|
| API超时 | 重试2次，仍失败则跳过该步骤并报错 |
| Agent输出不合格 | 退回原Agent重做，加上改进建议 |
| 格式解析失败 | Orchestrator重新解析，若仍失败则标记为"需人工确认" |
| 依赖Agent失败 | Orphan检测→跳过下游任务→通知人类 |
