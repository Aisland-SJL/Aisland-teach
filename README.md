# Aisland-teach

> 科学、低门槛地教授概念或技能，并通过**练习、复述和反馈验证理解**的个性化教学 skill。
> 以「学习是否真正发生」为目标，而不是把课讲完。

## 这是什么

`Aisland-teach` 是一个面向 AI coding agent 的**教学 skill**：默认直接在对话中教学，只有用户**明确同意**后才制作可复习的 HTML Course；不自动建文件/课程/网页。

## 设计要点

- **先验证，不急着造作品**：默认在对话里教，不为一句问题去建文件 / HTML 课程。
- **把「学会了」变成可核对的事实**：要求无笔记复述，按 准确性 / 结构 / 术语 / 迁移 四维评分；答对一次选择题不算掌握。
- **难度对准最近发展区**：L1–L4 深度分层 + 证据层级，防止「碰巧答对＝学会」和「什么人都从零教」。

## 来源与授权

本技能改编自 **Matt Pocock 的 [`teach` skill](https://github.com/mattpocock/skills)**（`skills/productivity/teach`），保留其 **MIT License**：

| | |
| --- | --- |
| 原仓库 | https://github.com/mattpocock/skills |
| 上游 skill 路径 | `skills/productivity/teach` |
| 授权 | [MIT](./LICENSE)，Copyright (c) 2026 Matt Pocock；改编部分 (c) 2026 Aisland-SJL |
| 本版本改编 | 教学契约、L1–L4 深度分层、复述评分量表、错误分类、状态化学习工作区、HTML Course 边界与评测——由 **Aisland** 重新设计并补充 |

> 完整改编明细见 [CHANGELOG.md](./CHANGELOG.md)。

## 怎么用

让会话「用 `$aisland-teach` 教我 X」即可隐式触发。它会判断教学尺度、从你的当前水平出发（最近发展区）、按 直觉→机制→例子/反例→主动练习 的顺序讲解并暴露误解，然后要你**无笔记复述**并按 准确性/结构/术语/迁移 四维评分、指出最关键的一处缺口，最后给出课后笔记与第 1/3/7 天延迟复习问题。

## 目录结构

```text
├── SKILL.md              ← 主入口（教学流程 + 边界）
├── references/           ← 教学原则 / 单课契约 / 评估量表 / 状态化工作区 / HTML Course 设计
├── agents/openai.yaml    ← agent 元数据（显示名、默认提示词、隐式触发）
└── LICENSE               ← MIT，Copyright (c) 2026 Matt Pocock
```
