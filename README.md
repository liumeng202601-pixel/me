# me · 跨 AI 个人档案

这里写的是一份「稳定的我」：我是谁、我怎么看信息、我希望 AI 怎么配合我。

任何 AI（ChatGPT / Claude / Gemini / DeepSeek / 豆包 / WorkBuddy……）只要能联网读链接，就能按这份档案为我工作；本地代码代理会自动识别 `AGENTS.md`。

> 公开仓库：**不包含**真实姓名、手机号、邮箱、住址、账户资金、具体持仓与任何密钥。

## 怎么用

把下面这句话发给任意联网 AI 即可：

```text
请阅读 https://raw.githubusercontent.com/liumeng202601-pixel/me/main/profile.md
把它当作我的长期个人档案，之后的回答都遵循其中的偏好、格式与边界。
```

| 平台 | 做法 |
| --- | --- |
| ChatGPT | 开启联网/搜索后粘贴上面那句；或把 `ai-prompt.md` 贴进「自定义指令」 |
| Claude | 新对话粘贴链接；或把 `profile.md` 放进 Project 说明 |
| Gemini | 粘贴链接或 `profile.md` 全文；或存为 Gem 的指令 |
| DeepSeek / 豆包 / 元宝等 | 开启联网后粘贴链接；不能联网就粘贴 `ai-prompt.md` |
| 本地代码代理（Codex / Cursor / Copilot / Claude Code） | 自动读取 `AGENTS.md` / `CLAUDE.md` |
| 其他支持 llms.txt 的工具 | 指向 `llms.txt` |

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `profile.md` | **主档案**：身份背景、信息观、回答规范、工具工作流、隐私边界 |
| `ai-prompt.md` | 可直接粘贴进「自定义指令 / 系统提示」的简短版 |
| `llms.txt` | 给大模型的机器可读索引（llmstxt.org 约定） |
| `AGENTS.md` | 给 Codex / Cursor / Copilot 等代码代理的入口 |
| `CLAUDE.md` | 给 Claude Code 的入口（指向 `AGENTS.md`） |

## 怎么更新

- 直接改 `profile.md`（记得更新顶部日期）；或让有 GitHub 权限的 AI 帮你改并提交。
- 建议每 1–2 个月回看一次，删掉已经不再成立的内容，只保留稳定的偏好。

## 边界

- 这是协作偏好与背景，不是投资建议。
- 不写、也不让任何 AI 往里写：真实姓名、手机号、邮箱、住址、账号密码、API key、账户资金规模、具体持仓与成交明细。
