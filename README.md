# 🎓 Aisland-teach

<p align="center"><b>English</b> · <a href="README.zh.md">简体中文</a></p>

**A teaching skill for AI coding agents** — it teaches a concept or skill from the learner's actual level, then *verifies* the learning by making them restate it in their own words. The goal is that learning actually happens, not that a lesson gets finished.

> Based on [Matt Pocock's `teach` skill](https://github.com/mattpocock/skills) (MIT). Matt built the learning-science skeleton; Aisland-teach rebuilds the process, assessment and default behavior on top of it.

## ✨ Core idea

Three principles drive everything:

1. **"I get it" is not evidence.** Fluency feels like mastery. So Aisland-teach makes you **restate the idea with no notes**, then scores it on four axes — accuracy, structure, terminology, transfer — and only moves on once you can actually apply it in a new context. Getting one multiple-choice question right does **not** count as learned.
2. **A reusable seven-step loop.** Teaching isn't improv — it's one repeatable loop: *size → establish → dependencies → sources → teach → restate & score → close*. Every lesson follows it, from a one-line question to a long-term goal.
3. **Verify before producing.** Most "teach me X" requests are one-off questions — answering one shouldn't require building a file workspace or an HTML course. So Aisland-teach teaches **in-conversation by default**, and only creates files / an HTML course after you explicitly agree.

## 🧭 How it works

A fixed teaching loop:

1. **Size the request** — one-off question vs. a long-term learning goal.
2. **Establish start & outcome** — what you already know, what you'll be able to do, what's still shaky.
3. **Build the dependency chain** — from what you know to what you need, one cognitive step at a time (zone of proximal development).
4. **Verify sources** — prefer primary / authoritative sources; never pass parametric memory off as a citation.
5. **Teach** — intuition → exact mechanism → example & counter-example → active practice; surface and fix the likely misconception.
6. **Restate & score** — retell it in your own words; scored on accuracy / structure / terminology / transfer; fix the one biggest gap, then restate again.
7. **Close & schedule review** — a minimal summary plus spaced-review questions for day 1 / 3 / 7.

Depth is calibrated with **L1–L4** (shallow → applied → deep → research) and an **evidence ladder** (saw → can recognise → can explain → can transfer → can self-correct), so a lucky guess is never mistaken for mastery and nobody is taught from zero at full depth.

## 🆚 What's different from Matt Pocock's `teach`

| Dimension | Matt's original | Aisland-teach |
| --- | --- | --- |
| **Default mode** | Builds a file-based workspace (MISSION / RESOURCES / learning-records / `lessons/*.html` / assets) by default | Teaches **in-conversation by default**; files / HTML course only on explicit consent |
| **Teaching flow** | Principle sections, no numbered execution order | A repeatable **7-step loop** (size → establish → dependencies → sources → teach → restate & score → close) |
| **Assessment & depth** | No formal rubric | **Restatement rubric** (accuracy / structure / terminology / transfer, 0–4 each) + error taxonomy + L1–L4 depth + evidence ladder |
| **Structure & language** | Flat `*-FORMAT.md` reference files, English | Reorganized `references/` (principles / lesson contract / rubric / stateful workspace / HTML course design) + `agents/openai.yaml`, Chinese-first |
| **HTML output** | Produces HTML lessons by default (Tufte-style, cross-linked) | **Consent-gated**, non-decorative, accessibility-checked; borrows AIPath *principles* only |
| **License** | MIT (c) 2026 Matt Pocock | MIT retained + Aisland-SJL line for the adaptation |

Full detail: [CHANGELOG.md](./CHANGELOG.md).

## 🚀 Usage

Two ways to trigger it:

- **Implicit** — just ask *"teach me X"* (no name needed); the skill auto-triggers on teaching requests.
- **Explicit** — name it: *"teach me X with `$aisland-teach`"*.

Either way it teaches in the conversation, then asks for a no-notes restatement and scores it.

## 📁 Structure

```text
├── SKILL.md              ← entry point (teaching loop + boundaries)
├── references/           ← principles / lesson contract / rubric / stateful workspace / HTML course design
├── agents/openai.yaml    ← agent metadata (display name, default prompt, implicit invocation)
├── CHANGELOG.md          ← what changed vs. Matt's original
└── LICENSE               ← MIT, (c) 2026 Matt Pocock + Aisland-SJL
```

## 📄 Attribution & license

Adapted from [Matt Pocock's `teach` skill](https://github.com/mattpocock/skills) (`skills/productivity/teach`), MIT License. Copyright (c) 2026 Matt Pocock; adaptation portions (c) 2026 Aisland-SJL.
