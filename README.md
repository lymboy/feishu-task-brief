# 飞书单人任务描述 Skill

把“做一个接口”写成评估人能看懂的工作：谁来确定业务规则，哪些已有行为必须兼容，本人负责联调到哪里，用什么结果验收。支持一句话起草、低负担追问和技术方案拆分，输出可直接粘贴到飞书的五个字段。

## 直接试用

在本仓库打开 Codex，输入：

> $feishu-task-brief 给客服做一个退款进度查询接口。先给可填的草稿，再问我最值得补充的两件事。

在 Claude Code 中可输入：

> /feishu-task-brief 以下是已评审方案。请按可独立验收的业务成果拆成单人任务，标清已有设计的归属。〔粘贴方案〕

在 Vim 中调用模型时，如果接入的是已加载本技能的 Codex 或 Claude Code，可直接使用对应入口。其他 Vim 插件或聊天模型可把 [SKILL.md](feishu-task-brief/SKILL.md) 作为指令上下文，再提交需求；需要示例或方法时附上文末对应文件。

## 在其他项目中使用

本仓库提供 Codex 和 Claude Code 的项目级发现入口，两者指向同一份技能。要在另一项目使用，从仓库根目录将完整的 `feishu-task-brief/` 目录复制到目标项目的 `.agents/skills/`（Codex）或 `.claude/skills/`（Claude Code）下。保留 `references/` 相对位置。入口说明见 [Codex 技能文档](https://developers.openai.com/codex/skills/) 和 [Claude Code 技能文档](https://code.claude.com/docs/en/skills)。

## 写出来有什么区别

同样是一个退款接口，若用户只确认了接口目标，初稿会留下“状态口径由谁确定、是否负责调用端联调”两个问题。若确认了渠道回执延迟、新旧端兼容以及本人负责双端验收，最终卡片会说明：回执延迟时怎样判定进度，新端如何展示，旧端如何保持原值，以及本人要在哪些入口逐项核对。若提供历史工时，卡片会同时列出分项与合计。

- [查看完整对照示例与拆分结果](feishu-task-brief/references/examples.md)
- [查看估算、契约、拆分和验收的六项来源及适用边界](feishu-task-brief/references/methods.md)
