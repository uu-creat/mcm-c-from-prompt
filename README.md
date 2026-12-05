# 从原题到论文 · MCM C

一个中文 Codex 技能，用于从美国大学生数学建模竞赛 MCM C 题的官方题面和数据出发，完成拆题、建模、验证、英文论文及制作人或其他决策者的备忘录。可以从零开始，也可以用来复核已有稿件。

## 安装到 Codex

在 GitHub 页面点击 **Code → Download ZIP**，解压后将含有 `SKILL.md` 和 `references/` 的目录重命名为 `mcm-c-from-prompt`，放入用户技能目录：

- Windows：`%USERPROFILE%\.codex\skills\mcm-c-from-prompt\`
- macOS 或 Linux：`~/.codex/skills/mcm-c-from-prompt/`

若设置了 `CODEX_HOME`，请使用该目录下的 `skills/`。打开新的 Codex 对话并调用：

> 使用 $mcm-c-from-prompt 阅读这份 C 题和数据。逐问写出目标量、单位、可用信息和约束，推荐一个可解释的基线，并说明什么验证结果会让我们换模型。

## 工作方式

- 先确定题目要求交付的量，区分历史解释、提前预测和政策比较。
- 对隐藏量给出数据能支持的边界，对预测按真实信息时点验证，对新规则说明谁受益、谁承担代价。
- 将摘要、图表、正文和备忘录中的关键数字追溯到同一份结果表。没有同题范文也可以使用。

[技能全文](SKILL.md) · [如何根据证据缺口选择检验](references/evidence-tests.md)
