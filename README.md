# AI Vocab Conversation · 用智能体对话记忆单词

[English](README.en.md) | 简体中文

> 一个面向中文母语学习者的 AI 英语口语教练 Skill：把 **10–20 个同主题英语单词**，变成轻松、有引导的场景化对话，让你在聊天中听懂、模仿并开口说英语。

## 这是什么

`ai-vocab-conversation` 是一个标准的 Agent Skill（核心文件为 `SKILL.md`）。它告诉智能体如何扮演一位资深英语外教：不背单词本、不做生硬测验，而是围绕你提供的单词构建真实对话环境，在交流中自然复现词汇、解释难点、纠正表达，并在你卡住时给出句子支架。

教学理念遵循语言习得的自然顺序：**听 → 说 → 读 → 写**。当前版本聚焦**听与说**，先把口语对话体验做扎实；阅读与写作训练留待后续版本。

### 为什么用对话来记单词

> 我一直认为，英语首先是一门语言，是交流工具；既然是工具，就需要在使用中学习。光靠死记单词本，下次遇到这个词时顶多勉强想起它的中文意思，并没有真正掌握，更谈不上灵活运用，效率也很低。过去学习者很难拥有真实的英语环境，而现在有了强大的 AI 智能体（我自己尝试过 ChatGPT 等），我们完全可以把它用起来，随时随地构建对话环境。

**推荐搭配《雅思词汇真经》使用**：该书的词汇正好按不同场景划分，与本 Skill 的话题聊天模式高度契合。每次从书中截图截取约 **10–20 个单词**发送给 AI（需智能体支持图片识别），让它按照本 Skill 的流程生成对话内容、带练口语，在真实交流中把单词真正用起来。

## 功能特性

- **双模式学习**
  - **模式 A · 话题沉浸聊天（默认）**：分析词表主题，选择贴近生活的话题（徒步、旅行、职场、校园、电影等），在语境中自然带出目标词，并用个人化问题引导你表达。
  - **模式 B · 单词精讲**：当一组词无法被同一话题统合时，逐个学习：音标词性、简单英文释义、日常场景与搭配、词源词根、相关词、生活例句。
- **不生硬考定义**：话题模式下先在对话中自然使用单词、顺带解释，再用 "Have you ever…?" / "What do you prefer…?" 等问题引导你使用，而不是一上来问 "Do you know what X means?"。
- **轻场景 + 小任务**：每个话题配一个具体生活场景和一个小沟通目标（如"在徒步路线中询问地形并选择路线"），贴合日常、旅行、面试、雅思口语等目标。
- **轻量纠错**：每轮最多纠正 **2 个**最重要的错误，按「原句 → 更好的说法 → 一句话原因」给出，随后立即继续对话；也支持自然重述，不打断聊天节奏。
- **`review` 错误表**：输入 `review`，智能体停止当前话题，用表格汇总本次会话的全部错误（grammar / word choice / naturalness）。
- **对话支架**：卡住时给句子开头而非完整答案；你说中文时，先给出英文说法并请你跟读重复。
- **语音通话适配**：短句、慢速、清晰发音、关键词重复与跟读邀请，适合 AI 智能体通话场景。
- **记忆友好**：针对智能体上下文有限的特点，采用轻量进度记录、每轮只推进一步、长对话自动压缩小结、词表分批学习。

## 快速开始

### 1. 安装 Skill

- **豆包 / Doubao 智能体**：将本仓库放入用户技能目录，确保 `SKILL.md` 位于该目录根部：

  ```text
  workspace/.user_skills/ai-vocab-conversation/
  └── SKILL.md
  ```

  新会话中即可被自动触发。

- **其他支持 `SKILL.md` 的智能体平台**：将 `SKILL.md` 放入其技能目录即可，无需额外依赖或脚本。

### 2. 开始一次练习

首次对话会先确认你的水平与目标，可直接发送模板：

```text
My level is [intermediate / B1]. My goal: [daily conversation / job interviews / IELTS speaking].
```

然后发送 **10–20 个同主题单词**，例如：

```text
slope, mountain, swamp, ridge, valley, muddy, plateau, plain
```

也可以直接用中文发起："帮我用这组单词练口语：……"。没有词表时，教练会根据你的水平和兴趣提供一组示例词。

**支持截图发词**：如果智能体支持图片识别，可直接发送单词书截图（约 10–20 个词），无需手动输入；搭配《雅思词汇真经》等按场景编排的词书使用效果更佳。

### 3. 快捷指令

| 指令 | 作用 |
| --- | --- |
| `review` | 停止当前话题，输出本次会话的错误汇总表 |
| `words` | 列出本批目标词及覆盖状态 |
| `skip` / `next` | 跳过当前词或进入下一个词 |
| `repeat` | 重复上一句（语音模式） |

## 对话示例

**词表**：slope, mountain, swamp, ridge, valley, muddy, plateau, plain　**水平/目标**：B1 / daily conversation

> **教练**：Let's chat about hiking. Imagine you're planning a weekend hike with a friend — your goal is to ask about the terrain and choose a route. A **valley** is the low land between mountains, and a **slope** is the side of a hill. Do you prefer a gentle walk on a **plain**, or climbing a steep slope?
>
> **你**：I like plain, because climb mountain tired.
>
> **教练**：Nice try! Two small fixes:
> - **I like plains, because climbing a mountain is tiring.**
> - Reason: grammar — plural "plains" and gerund "climbing"; "tired" describes people, "tiring" describes the activity.
>
> Now, would you rather walk through a muddy valley or across a high plateau?

## 适用人群

- 想通过**真实对话**积累词汇、摆脱"死背单词本"的英语学习者；
- 准备**雅思口语、日常口语、旅行英语、职场面试**的学习者；
- 希望利用 AI 智能体**语音通话**功能进行随时练习的用户。

## 目录结构

```text
ai-vocab-conversation/
├── SKILL.md        # 技能本体：智能体加载的完整工作流指令
├── README.md       # 中文说明
├── README.en.md    # English README
└── LICENSE         # MIT 许可证
```

## 路线图

- 听、说能力打磨与更多场景模板；
- 后续版本扩展**阅读**（语境短文）与**写作**（口头造句延伸）环节；
- 视平台能力补充发音反馈与学习进度记录。

## 贡献

欢迎通过 Issue 反馈使用体验、提出场景与教学建议，或提交 Pull Request 改进 `SKILL.md`。

## 许可证

本项目采用 [MIT License](LICENSE) 开源。
