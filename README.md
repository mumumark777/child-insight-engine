## For Mandarin Teachers

This repository includes an original classroom sample for teachers of Mandarin as a foreign language:

- [Hello, Mia lesson sample](samples/hello-mia/README.md)
- [Machine-readable lesson data](samples/hello-mia/lesson.json)

The sample is free for non-commercial teaching under its content license. A complete multi-lesson teacher pack and commercial classroom licensing are available separately; this repository does not process payments.

# Child Insight Engine 🧠

> 面向儿童教育工作者的 AI 洞察系统：实时诊断 → 天赋挖掘 → 未来预判 → 元反思

## 什么是 Child Insight Engine？

一个基于 AI 的儿童教育洞察工具，提供三层分析：

1. **实时诊断** — 从行为片段判断孩子的认知状态和情绪底色，给出低干预动作
2. **天赋挖掘** — 识别可能被忽视的潜在天赋，设计零门槛体验任务
3. **未来预判** — 站在 2050 年回看今天，帮助教育者避免培养过时技能

可选 `full` 模式：依次执行以上三个模式，最后自动做 **元反思**，帮你发现自己的教育盲区。

## 快速开始

### 作为 OpenClaw Skill 使用

1. 将 `child-insight-engine/` 复制到你的 OpenClaw agent skills 目录
2. 使用以下关键词触发：
   - `分析这个孩子`
   - `天赋挖掘`
   - `未来能力`
   - `/child_insight`

### 独立使用

直接拷贝 `child-insight-engine/SKILL.md` 中的提示词模板到任何大语言模型中使用——不依赖任何外部 API。

### 输入示例

```
/child_insight mode=diagnose child_name=小凯 age_years=8 observation="讲分数时他突然问'如果把披萨分给外星人'"
```

### 输出示例

```
1. 认知状态：超前思考（正在连接抽象概念与想象世界）
2. 情绪底色：好奇且轻度兴奋
3. 低干预动作：走到他身边小声说："好问题，课后我教你画外星人分数的方法"
```

完整示例见 [child-insight-engine/SKILL.md](child-insight-engine/SKILL.md)。

## 参数说明

| 参数 | 类型 | 必填 | 说明 |
|------|------|------|------|
| `mode` | enum | 是 | `diagnose` / `talent` / `future` / `full`（默认 full） |
| `child_name` | string | 否 | 孩子昵称 |
| `age_years` | int | diagnose 需要 | 孩子年龄 |
| `observation` | string | 否 | 原始观察文本 |
| `known_interest` | string | talent 需要 | 已知兴趣/行为 |
| `current_teaching_focus` | string | 否 | 当前教学重点 |
| `extra_info` | string | 否 | 最近作业/自由表达 |

## 知识库集成

提供可选的**四层知识库**架构来支撑每一次分析：

```
knowledge-base/
├── facts/              # 孩子数字影子（每个孩子一个 .md 文件）
│   └── README.md       # 模板和说明
├── models/             # 发展理论、天赋映射、未来技能报告
│   └── README.md
├── cases/              # 匿名化成功/失败干预案例
│   └── README.md
└── meta/               # 教师盲区清单 + 个人教学日志
    ├── README.md
    ├── blindspots.md
    └── teaching-log.md
```

知识库是纯 Markdown 文件，零依赖，可直接用 Obsidian 或任意文本编辑器编辑。

## 设计理念

- **零外部依赖** — 所有推理由 AI 模型的内在能力完成，不需要额外 API
- **低干预** — 输出建议不打断课堂流，教育者读完就能用
- **反盲区** — 每次诊断都包含元反思，帮助教育者持续进化
- **可积累** — 每次使用的结果都可以沉淀到知识库中，越用越精准

## 贡献

Pull requests 和 Issues 欢迎！目前阶段最需要的贡献：

- 更多真实案例 → `knowledge-base/cases/`
- 不同文化背景的示例
- 翻译成英文/其他语言
- 对接 Notion API / 飞书多维表格的集成示例

## License

MIT
