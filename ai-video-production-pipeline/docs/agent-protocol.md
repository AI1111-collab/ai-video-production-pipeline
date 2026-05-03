# Agent间通信协议

> 定义各Agent之间数据交换的标准格式和规范

---

## 核心原则

1. **统一数据结构** — 所有Agent读写同一个 Project Bundle
2. **有损转自然语言** — 给人类的报告用自然语言，Agent间用结构化JSON
3. **增量更新** — 每个Agent只更新自己负责的字段，不覆写其他字段
4. **错误可追溯** — 每条数据都带来源Agent ID和时间戳

---

## Project Bundle Schema

```json
{
  "projectId": "string",                    // 唯一项目ID
  "createdAt": "ISO8601 timestamp",
  "updatedAt": "ISO8601 timestamp",
  "status": "planning | researching | writing | generating | editing | qc | done",

  "meta": {
    "topic": "string",
    "platform": "string",                   // 抖音 / 小红书 / B站
    "targetDuration": 30 | 60,
    "style": "string",                      // 技术科普 / 幽默段子 / 产品展示
    "targetAudience": "string",
    "estimatedCost": 0.0
  },

  "report": {                               // 由 Researcher 填充
    "hotTopics": [],
    "keyConcepts": [],
    "recommendedAngles": [],
    "attentionPoints": []
  },

  "script": {                               // 由 Copywriter 填充
    "title": "",
    "narration": "",
    "duration": 0,
    "scenes": [
      {"scene": 1, "start": "0:00", "end": "0:05", "visual": "", "narration": "", "keywords": ""}
    ],
    "tags": [],
    "description": ""
  },

  "imageRequirements": [                    // 由 Copywriter 生成，Illustrator 执行
    {"id": "", "content": "", "style": "", "aspectRatio": "16:9"}
  ],
  "images": [                               // 由 Illustrator 填充
    {"id": "", "url": "", "prompt": "", "status": "success | failed"}
  ],

  "audio": {                                // 由 Voice 填充
    "url": "",
    "duration": 0,
    "wordTimings": []
  },

  "captions": [                             // 由 Captioner 填充
    {"start": 0.0, "end": 0.0, "text": "", "highlight": []}
  ],

  "video": {                                // 由 Editor 填充
    "url": "",
    "duration": 0,
    "resolution": "",
    "fileSize": "",
    "encoding": ""
  },

  "qc": {                                   // 由 QC 填充
    "status": "pending | pass | fail",
    "score": {},
    "issues": [],
    "decision": ""
  },

  "costLog": [                              // 所有Agent共同追加
    {"agent": "", "service": "", "tokens": 0, "cost": 0.0}
  ]
}
```

## Agent可以读取/写入的字段

| Agent | 读取（读依赖） | 写入（写责任） |
|-------|--------------|--------------|
| Orchestrator | 全部 | meta, status |
| Researcher | meta | report |
| Copywriter | meta, report | script, imageRequirements |
| Illustrator | script, imageRequirements | images |
| Voice | script.narration | audio |
| Captioner | script, audio | captions |
| Editor | script, images, audio, captions | video |
| QC | 全部 | qc |

## 通信方式

### 集中式（当前方案）

```
Orchestrator 通过函数调用/API调用来"调用"各Agent
Agent 返回 AgentResult
Orchestrator 更新 Project Bundle
```

### 分布式（未来方案）

```
Agent 通过消息队列收发任务
每个Agent订阅自己的任务主题
写 Project Bundle 到共享存储
```

## 错误格式

```json
{
  "code": "AGENT_TIMEOUT | INVALID_OUTPUT | API_ERROR | FORMAT_ERROR",
  "message": "Human-readable description",
  "details": {},
  "fromAgent": "",
  "timestamp": ""
}
```
