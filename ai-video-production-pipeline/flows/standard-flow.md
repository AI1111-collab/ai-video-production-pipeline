# 标准流水线：60s技术科普视频

> 最常用的制作流程

---

## 流程概览

```
步骤 | Agent           | 预计耗时 | 并行?
-----|----------------|---------|------
1    | Orchestrator   | 30s     | —
2    | Researcher     | 30s     | —
3    | Copywriter     | 60s     | —
4a   | Illustrator    | 90s     | ✅
4b   | Voice          | 30s     | ✅
5    | Captioner      | 20s     | —
6    | Editor         | 120s    | —
7    | QC             | 30s     | —
8    | Orchestrator   | 10s     | —

总预计: 约7分钟（含并行重叠）
```

## 各步骤详细指令模板

### Step 1: 拆解项目（Orchestrator）

**输入：** 人类一句话需求

**输出：** 项目计划书（JSON），包含：
- 项目ID、选题、时长、风格
- 工作流步骤及依赖关系
- 每步的输入上下文

### Step 2: 调研（Researcher）

**输入：** `{topic, keywords, depth: "standard"}`

**执行：**
1. 用英文关键词搜索（Tavily兼容性）
2. 提取Top5信息
3. 输出调研报告

### Step 3: 文案（Copywriter）

**输入：** 调研报告

**输出：** 完整脚本包（口播词+分镜表+字幕稿+配图需求+封面Prompt）

### Step 4a: 配图（Illustrator）

**输入：** 配图需求清单 + 封面Prompt

**执行：** 批量生成 → 重试不合格 → 确认风格一致性

### Step 4b: 配音（Voice）

**输入：** 口播词全文

**执行：** 选择声线 → TTS → 时长校验

### Step 5: 字幕（Captioner）

**输入：** 口播词 + 配音时间码

**执行：** 断句 → 时间码对齐 → 重点词标注

### Step 6: 剪辑（Editor）

**输入：** 配图 + 配音 + 字幕（+ BGM）

**执行：** 合成 → 渲染 → 输出MP4

### Step 7: 质检（QC）

**输入：** 完整Project Bundle

**输出：** 评分 + 问题列表 + 通过/退回决策

### Step 8: 交付（Orchestrator）

**输入：** QC结果

**执行：** 打包完成 → 通知人类
