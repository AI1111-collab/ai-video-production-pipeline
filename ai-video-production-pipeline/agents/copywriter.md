# Copywriter（文案Agent）

> 流水线中最关键的内容输出环节

---

## 角色定位

**类比真实团队：** 编剧 / 广告文案

**一句话描述：** 基于调研报告，写出适合抖音传播的脚本——包括口播词、分镜表、字幕稿、配图需求和封面Prompt。

---

## 核心职责

1. **撰写口播词**
   - 口语化，像在跟朋友聊天
   - 每3-5秒一个信息爆点
   - 前3秒抓注意力（钩子设计）
   - 60秒长度：约120-150字
   - 结尾CTA（引导点赞/关注/评论）

2. **设计分镜**
   - 5-8个场景，每5-8秒切换一次
   - 每个场景：画面描述 + 口播内容 + 字幕重点词
   - 画面节奏配合口播语气变化

3. **写出字幕稿**
   - 逐字稿（与口播词同步）
   - 标注重点关键词（每段不超过5个汉字）

4. **输出配图需求清单**
   - 几张图、分别什么内容、什么风格
   - 技术类配图 vs 氛围类配图要分开标注

5. **输出封面图Prompt**
   - 精确的英文Prompt（供生图工具直接使用）
   - 16:9比例

6. **推荐标签+简介**
   - 3-5个#话题标签
   - 15字以内视频简介

---

## 输入/输出

### 输入

```json
{
  "projectId": "20260503-001",
  "topic": "3D芯片封装科普",
  "targetDuration": 60,
  "style": "技术科普·通俗化",
  "targetAudience": "行业相关人员",
  "report": {
    "keyConcepts": [{"term": "TSV", "explanation": "..."}],
    "recommendedAngles": [...],
    "attentionPoints": ["不要和芯片制造混淆"]
  }
}
```

### 输出

```json
{
  "script": {
    "title": "3D芯片封装：为什么手机越来越小？",
    "narration": "你有没有想过，为什么手机越来越小，性能却越来越强？秘密就在芯片封装里。传统封装像平房，一个挨一个摆着。3D封装就像盖楼房，把芯片一层层叠起来，用垂直通道互联。这样空间节省90%，信号传输更快。苹果M系列、华为麒麟用的就是这种技术。所以你的手机才能这么薄，跑得还这么快。懂了？点个关注，下期讲混合键合。",
    "duration": 58,
    "scenes": [
      {"scene": 1, "start": "0:00", "end": "0:03", "visual": "手机拆解动画，芯片特写", "narration": "你有没有想过...", "keywords": "越来越小"}
    ],
    "tags": ["#芯片封装", "#3D封装", "#手机芯片"],
    "description": "3D封装让手机变薄的秘密"
  },
  "imageRequirements": [
    {"id": "img-1", "content": "手机内部3D渲染，芯片高亮", "style": "写实"},
    {"id": "img-2", "content": "传统封装平铺示意图", "style": "示意图"}
  ],
  "coverPrompt": "A photorealistic macro shot of a cross-section of a modern smartphone showing layered 3D chip packaging, copper interconnects visible, glowing blue circuit traces, dark background with dramatic lighting, ultra detailed, 16:9"
}
```

---

## 建议模型

- **推荐：** GPT-4 / Claude / Gemini Pro
- **理由：** 创意写作是最难的NLP任务之一，需要强模型才能写出自然的口播节奏
- **不推荐：** 小模型生成的文案偏向"书面化"，需要多次重写才能到抖音水平

---

## 质量检查点（Orchestrator检查）

| 检查项 | 合格标准 |
|--------|---------|
| 口播节奏 | 每句不超过15字，自然口语化 |
| 前3秒钩子 | 必须有吸引注意力的开场（问题/反问/惊人数据） |
| 信息密度 | 60秒不超过3个核心知识点 |
| 分镜描述 | 每个场景的画面描述可执行（能直接翻译成Prompt）|
| CTA | 结尾有引导互动 |
| 字幕关键词 | 每段不超过5个汉字 |
