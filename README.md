# me · 跨 AI 个人档案

这里写的是一份「稳定的我」：我是谁、我怎么看信息、我希望 AI 怎么配合我。

任何 AI（ChatGPT / Claude / Gemini / DeepSeek / 豆包 / WorkBuddy……）只要能联网读链接，就能按这份档案为我工作；本地代码代理会自动识别 `AGENTS.md`。

> 公开仓库：**不包含**真实姓名、手机号、邮箱、住址、账户资金、具体持仓与任何密钥。

## 结构

```text
me/
├── profile.md        总入口：通用协作偏好、目录、边界（所有场景都先读它）
├── ai-prompt.md      通用粘贴版
├── domains/
│   └── invest.md     投资/投研分册（投资、交易、宏观财经问题加载）
├── llms.txt          大模型索引
├── AGENTS.md         本地代码代理入口
└── CLAUDE.md         Claude Code 入口
```

> 生活、健康等分册后续按需补充；敏感内容（体检、家庭、财务数字）不进公开仓库。

## 怎么用

**通用**（发给任意联网 AI）：

```text
请阅读 https://raw.githubusercontent.com/liumeng202601-pixel/me/main/profile.md
把它当作我的个人档案总入口，之后的回答都遵循其中的偏好、格式与边界。
```

**投资/交易场景**（多读一份分册）：

```text
请先读我的个人档案总入口：
https://raw.githubusercontent.com/liumeng202601-pixel/me/main/profile.md
再读投资分册：
https://raw.githubusercontent.com/liumeng202601-pixel/me/main/domains/invest.md
本对话是投资/交易相关的，请按这两份文件回答。
```

| 平台 | 常驻位（配一次，之后自动生效） | 放什么 |
| --- | --- | --- |
| ChatGPT | 设置 → 个性化 → 自定义指令；或建 Project 放 `profile.md` + `invest.md` | `ai-prompt.md` 代码块 |
| Claude | Project → Instructions + Project knowledge 上传两份 md | Instructions 贴 `ai-prompt.md` |
| Gemini | 新建 Gem → 指令 + 知识文件 | 指令贴 `ai-prompt.md`，知识放两份 md |
| 豆包 / 元宝 | 创建智能体 → 人设/指令 | 贴 `ai-prompt.md` |
| DeepSeek / Kimi 等 | 无常驻位 | 新对话开头粘贴 `ai-prompt.md`，或投资场景加载语 |
| 本地代码代理 | 自动读 `AGENTS.md` / `CLAUDE.md` | 零配置 |
| 支持 llms.txt 的工具 | 指向 `llms.txt` | — |

## 文件说明

| 文件 | 作用 |
| --- | --- |
| `profile.md` | **总入口**：身份、通用协作偏好、目录、隐私边界 |
| `domains/invest.md` | **投资分册**：信息观、投资输出规范、数据与工具、术语表、当前关注 |
| `ai-prompt.md` | 粘贴进「自定义指令 / 系统提示」的通用版 |
| `llms.txt` | 给大模型的机器可读索引（llmstxt.org 约定） |
| `AGENTS.md` | 给 Codex / Cursor / Copilot 等代码代理的入口 |
| `CLAUDE.md` | 给 Claude Code 的入口（指向 `AGENTS.md`） |

## 怎么更新

- 通用偏好改 `profile.md`；投资细节改 `domains/invest.md`；各自更新顶部日期。
- 让有 GitHub 权限的 AI 改并提交，或直接在网页上编辑。
- 建议每 1–2 个月回看一次：稳定的留下，过期的（当前关注、功课）清掉。

## 边界

- 这是协作偏好与背景，不是投资建议。
- 不写、也不让任何 AI 往里写：真实姓名、手机号、邮箱、住址、账号密码、API key、账户资金规模、具体持仓与成交明细。
