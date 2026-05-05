# 知识库 — 总览

> 架构定义：木木 @ 2026-05-05
> 四层结构：事实层 · 模型层 · 案例层 · 元认知层

## 目录

```
knowledge-base/
├── README.md          ← 本文件（总索引）
├── facts/             ← 孩子数字影子（每个孩子一个.md）
│   ├── README.md
│   └── kyle.md        ← 第一个种子
├── models/            ← 发展理论、天赋映射、未来技能
│   ├── README.md
│   ├── theories/      ← 儿童发展里程碑、认知科学模型
│   ├── talent-map/    ← 天赋-行为对应关系
│   ├── future-skills/ ← 未来技能预测摘要
│   └── oer/           ← 开放教育资源（活动方案）
├── cases/             ← 匿名化真实案例
│   ├── README.md
│   └── forum/         ← 教师论坛抓取的反思帖
└── meta/              ← 教师盲区清单
    ├── README.md
    ├── blindspots.md
    └── teaching-log.md ← 教师个人教学日志
```

## 数据来源与更新频率

| 来源 | 层级 | 频率 | 清洗规则 |
|------|------|------|----------|
| 知网/ERIC/万方 | 模型层 | 每季度 | 去重(DOI)，过滤<2015年，提取核心观点 |
| OER(Education.com/BCcampus) | 模型层+案例层 | 每月 | 只保留CC许可，步骤200字内 |
| 教师论坛(AtoZ/ProTeacher/孩教圈) | 案例层+元认知层 | 每周 | 脱敏，提取假设vs实际对比 |
| 社交媒体(#earlyed/#futureofeducation) | 未来预判层 | 每天(top10推文) | 过滤广告/情绪信息 |
| 教师个人教学日志 | 事实层+元认知层 | 每日/每周 | — |

## 与 child_insight_engine 的衔接

| Skill 模式 | 读取的知识库 |
|------------|-------------|
| diagnose | facts/ + meta/blindspots.md（对比历史盲区）|
| talent | models/theories/ + models/talent-map/ + cases/（相似案例）|
| future | models/future-skills/ + 社交媒体缓存 |
| meta_reflection | 上述三个的输出 + meta/blindspots.md + cases/（相似盲区案例）|

## 最小可行启动（立刻做）

1. 从教师论坛复制5个精彩案例 → `cases/forum/`
2. 每天用3分钟回答教学日志 → `meta/teaching-log.md`
3. 告诉 skill 读取知识库即可生效
