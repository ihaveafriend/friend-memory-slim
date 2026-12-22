# friend-memory-slim

**中文**：全平台 AI Agent 通用「记忆瘦身」技能。先盘点摊开长期记忆，再请用户确认，只删除或合并用户选定的条目，**绝不擅自删除**。适用于 Grok Bot、Cursor、Claude Code、OpenCode 等支持 `SKILL.md` 的 Agent，也适用于 ChatGPT、Gemini、Muse 等任何能读到链接或文字说明的手机端 / 网页端 AI。

**English**: A universal memory-slimming skill for AI agents. The agent first audits and lists its long-term memories in four categories, then asks the user to confirm, and only deletes or merges what the user selected. **It never deletes anything on its own.** Works with agents that support `SKILL.md` (Grok Bot, Cursor, Claude Code, OpenCode, etc.) and with chat AIs on mobile or web (ChatGPT, Gemini, Muse, etc.).

## 为什么要记忆瘦身 / Why slim memory?

- **省 token / 额度**：长期记忆每轮都会被带进上下文，越积越多就越费额度。 Saves tokens/quota: long-term memory is loaded every turn.
- **减少旧规则打架**：过期规则和新规则并存，AI 容易按旧规则办事。 Fewer conflicts between outdated and current rules.
- **提速、更准**：记忆越精简，AI 越容易抓住真正重要的偏好。 Faster, more accurate responses.

## 手机端最简用法：一键甩链接 / Easiest on mobile: send the link

把下面任一链接直接发给任何能联网的 Agent（ChatGPT / Gemini / Muse / OpenCode / Grok Bot 等），再加一句话：

Send either link to any online agent (ChatGPT / Gemini / Muse / OpenCode / Grok Bot, etc.) with one sentence:

```text
https://github.com/ihaveafriend/friend-memory-slim
```

```text
https://raw.githubusercontent.com/ihaveafriend/friend-memory-slim/main/SKILL.md
```

```text
按这个链接给我做记忆瘦身
```

然后等它列出编号清单，回复例如「删 1、3，合并 2」即可。
Then wait for the numbered list and reply, e.g. "delete 1 and 3, merge 2".

## 不能联网的 Agent：通用复制口令 / Offline prompt (copy & paste)

```text
请帮我做一次「记忆瘦身」：
1. 先全面盘点你当前记住的关于我的所有长期记忆、偏好规则和项目档案，估算总条数和体积大头。
2. 按 4 类摊开并编号（只写主题、条数和一句话说明，不贴长原文）：
   - 已过期 / 已停跑的旧规则
   - 已结项 / 已归档的项目档案
   - 重复 / 互相打架 / 可合并的同类规则（给出合并后的精简说法）
   - 仍在生效的核心记忆（默认保留）
3. 先只列清单；在我回复编号确认之前，绝对不要删除或修改任何一条记忆。
4. 我回复要删 / 要合并的编号后（例如「删 1、3，合并 2」），再严格按我的确认执行，并用两三句话告诉我清理前后的条数对比。
```

## 安装 / Install

### Cursor

```bash
git clone https://github.com/ihaveafriend/friend-memory-slim.git ~/.cursor/skills/friend-memory-slim
```

### Claude Code

```bash
git clone https://github.com/ihaveafriend/friend-memory-slim.git ~/.claude/skills/friend-memory-slim
```

### OpenCode

```bash
git clone https://github.com/ihaveafriend/friend-memory-slim.git ~/.config/opencode/skills/friend-memory-slim
```

### Grok Bot

在技能库中添加本仓库，或直接把仓库链接发给它并说「按这个链接给我做记忆瘦身」。
Add this repository to the skill library, or just send it the link with "按这个链接给我做记忆瘦身".

安装后，对 Agent 说「记忆瘦身」即可触发。 After installing, say "记忆瘦身" to trigger it.

## 目录结构 / Structure

```
friend-memory-slim/
├── SKILL.md    # 技能说明：核心铁律 + 通用 4 步流程
├── README.md   # 中英双语说明与用法
└── LICENSE     # MIT
```

## License

MIT © 2026 ihaveafriend
