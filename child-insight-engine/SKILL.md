---
name: child_insight_engine
description: |
  为儿童教育工作者提供"全能抓取"式的三层分析：
  1. 实时诊断孩子的认知与情绪状态，给出低干预动作；
  2. 挖掘潜在天赋，设计零门槛体验任务；
  3. 预判未来社会需求，对照当前教育行为是否过时。
  支持单独调用或全模式运行，最后输出元反思。
version: 1.0.0
author: hermes_skill_builder
tags:
  - education
  - child_development
  - psychology
  - future_skills
---

# Child Insight Engine

教育洞察三件套：诊断 → 天赋挖掘 → 未来预判 + 元反思

## 触发关键词

- "分析这个孩子"
- "天赋挖掘"
- "未来能力"
- "child_insight"
- `/child_insight`

## 输入参数

| 字段 | 必填 | 说明 |
|------|------|------|
| `mode` | 是 | `diagnose` / `talent` / `future` / `full`（默认 full） |
| `child_name` | 否 | 孩子昵称，用于个性化输出 |
| `age_years` | diagnose 模式时需要 | 孩子年龄 |
| `observation` | 否 | 原始观察文本 |
| `known_interest` | talent 模式则需要 | 已知兴趣/行为 |
| `current_teaching_focus` | 否 | 当前教学重点 |
| `extra_info` | 否 | 最近作业/自由表达等额外信息 |

## 执行流程

### mode = diagnose — 实时诊断

```
1. 认知状态：[完全没听懂/部分模糊/走神于有趣事物/超前思考]
2. 情绪底色：[无聊/焦虑/好奇/轻微抵触/兴奋]
3. 低干预动作：[一个具体的、不打断课堂流的小动作]
```

### mode = talent — 天赋挖掘

```
- 天赋: [3个潜在天赋领域]
- 任务: [零门槛入门沉浸体验，50字内]
- 禁忌: [如何避免扼杀天赋，30字内]
```

### mode = future — 未来预判

```
- 重要能力: [3个2035-2040年重要但学校没教的能力]
- 训练方案: [每天15分钟无电子设备游戏化训练]
- 过时技能: [1个现在热衷但2050年几乎无价值的能力]
```

### mode = full — 完整报告

依次执行以上三个模式，然后将三份结果作为上下文执行元反思，输出含元反思的完整 Markdown 报告。

## 使用示例

```
/child_insight mode=diagnose child_name=小凯 age_years=8 observation="讲分数时他问'如果披萨分给外星人'"
↓
1. 认知状态：超前思考
2. 情绪底色：好奇且轻度兴奋
3. 低干预动作：走到他身边小声说...
```

```
/child_insight mode=talent child_name=小凯 age_years=8 known_interest="喜欢编外星人故事，画怪兽很细致"
↓
- 天赋：叙事视觉化、想象建模、幽默敏感
- 任务：先画四格漫画，每一格只写一个数字或符号
- 禁忌：不要要求"先把故事写成完整句子"
```

```
/child_insight mode=full child_name=小凯 age_years=8 observation=... known_interest=... current_teaching_focus=每天练口算
```

## 知识库集成

本 Skill 会自动访问 `knowledge-base/` 目录下的四层知识库：

| 层级 | 路径 | 用途 |
|------|------|------|
| 事实层 | `knowledge-base/facts/<child_name>.md` | 孩子档案 + 动态日志 |
| 模型层 | `knowledge-base/models/` | 发展理论、天赋-行为对应、未来技能 |
| 案例层 | `knowledge-base/cases/` | 匿名化真实案例 |
| 元认知层 | `knowledge-base/meta/blindspots.md` + `teaching-log.md` | 教师盲区清单 + 教学日志 |

### 数据来源与抓取策略

详情见 `knowledge-base/README.md`，概览：

| 来源 | 层级 | 频率 | 清洗规则 |
|------|------|------|----------|
| 知网/ERIC/万方 | 模型层 | 每季度 | 去重(DOI)，过滤<2015年，提取核心观点 |
| OER(Education.com/BCcampus) | 模型层+案例层 | 每月 | 只保留CC许可，步骤200字内 |
| 教师论坛(AtoZ/ProTeacher/孩教圈) | 案例层+元认知层 | 每周 | 脱敏，提取假设vs实际对比 |
| 社交媒体(#earlyed) | 未来预判层 | 每天 | 过滤广告/情绪信息 |
| 教师个人教学日志 | 事实层+元认知层 | 每日/每周 | — |

### 最小可行启动

如果时间有限，先做这两件事就能看到明显提升：

1. 从孩教圈或 A to Z Teacher Stuff 复制 5 个精彩案例，存入 `knowledge-base/cases/forum/`
2. 每天下班前用 3 分钟回答教学日志四个问题，填入 `knowledge-base/meta/teaching-log.md`

### 执行流程

1. diagnose 时先读 facts 目录下对应孩子的最近日志，与 meta 中历史盲区对比
2. talent/future 时从 models 目录检索相关理论+案例
3. full 模式最后自动将元反思写入 meta/blindspots.md

## 重要说明

- 本 Skill 不依赖外部 API，所有推理由模型的内在能力完成
- `observation` 字段建议通过语音转文字输入（课堂实时场景）
- 输出结果可一键复制为"教学周志"附件

## 源定义

本 skill 由木木 2026-05-05 定义并交付实现。规格书定稿见 `child-insight-engine/SPEC.md`。
