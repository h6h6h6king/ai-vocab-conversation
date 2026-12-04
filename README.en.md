# AI Vocab Conversation

[简体中文](README.md) | English

> An AI English-speaking coach skill for Chinese-speaking learners: turn **10–20 related English words** into relaxed, guided scenario-based conversations — listen, imitate, and speak naturally through chat.

## What is this?

`ai-vocab-conversation` is a standard Agent Skill (the core file is `SKILL.md`). It instructs an AI agent to act as an experienced English tutor: no rote word lists, no stiff quizzes. Instead, it builds a real conversation environment around the words you provide, recycling vocabulary in context, explaining difficult items, correcting your expression, and giving sentence scaffolds when you get stuck.

The pedagogy follows the natural order of language acquisition: **Listening → Speaking → Reading → Writing**. The current version focuses on **listening and speaking** first; reading and writing practice are planned for later releases.

### Why learn words through conversation?

> I have always believed that English is first and foremost a language — a communication tool — and tools are learned through use. Rote memorization from a word list only lets you barely recall the Chinese meaning when you meet the word again; you do not truly master it or use it flexibly, and the efficiency is low. In the past, learners rarely had access to a real English environment. Today, powerful AI agents (I have tried ChatGPT and others myself) make it possible to build that environment anytime, anywhere.

**Recommended companion: *IELTS Vocabulary Bible* (《雅思词汇真经》).** Its vocabulary is organized by scenario, which fits this skill's topic-chat mode well. Each time, screenshot about **10–20 words** from the book and send them to the AI (a multimodal agent that can read images), so it can run the skill workflow and practice speaking with you in context.

## Features

- **Two learning modes**
  - **Mode A · Topic chat (default)**: analyzes the word set, picks a relatable topic (hiking, travel, work, campus, movies, etc.), naturally embeds target words in context, and guides you to express yourself through personal questions.
  - **Mode B · Word deep-dive**: when a topic cannot unify the words, teaches them one by one: phonetics & part of speech, simple English definition, daily scenarios and collocations, etymology/roots, related words, and example sentences.
- **No stiff definition quizzes**: in topic mode, words are first used and briefly explained in the conversation; questions like "Have you ever…?" or "What do you prefer…?" guide you to use them, instead of opening with "Do you know what X means?".
- **Light scenarios + small tasks**: each topic comes with a concrete life situation and a small communication goal (e.g. "ask about the terrain and choose a route on a hike"), tailored to daily conversation, travel, interviews, or IELTS speaking.
- **Gentle correction**: at most **two** important mistakes per turn, shown as "what I said → better version → one-line reason", then the conversation continues immediately. Natural recasts are also used so the chat flow is not interrupted.
- **`review` mistake table**: type `review` to stop the current topic and get a table of all mistakes in the session (grammar / word choice / naturalness).
- **Conversation scaffolds**: sentence starters instead of full answers when you are stuck; if you speak Chinese, the coach gives the English equivalent and asks you to repeat it.
- **Voice-call friendly**: short sentences, slow clear pronunciation, repeated key words, and read-after-me invitations — suitable for AI voice call scenarios.
- **Memory-friendly**: designed for limited agent context — lightweight progress tracking, one step per turn, automatic compression summaries for long chats, and batched word lists.

## Quick Start

### 1. Install the Skill

- **Doubao / Doubao Agent**: place this repository in the user skills directory, ensuring `SKILL.md` sits at the root of the skill folder:

  ```text
  workspace/.user_skills/ai-vocab-conversation/
  └── SKILL.md
  ```

  It will be triggered automatically in new sessions.

- **Other agent platforms supporting `SKILL.md`**: copy `SKILL.md` into their skills directory. No extra dependencies or scripts are required.

### 2. Start a practice session

On the first turn, the coach asks for your level and goal. You can send the template directly:

```text
My level is [intermediate / B1]. My goal: [daily conversation / job interviews / IELTS speaking].
```

Then send **10–20 related words**, for example:

```text
slope, mountain, swamp, ridge, valley, muddy, plateau, plain
```

You can also start in Chinese, e.g. "帮我用这组单词练口语：……". If you do not have a word list, the coach will suggest one based on your level and interests.

**Screenshots welcome**: if your agent supports image recognition, you can send a screenshot of a word list (about 10–20 words) directly instead of typing it; scenario-based books such as *IELTS Vocabulary Bible* work especially well.

### 3. Commands

| Command | Action |
| --- | --- |
| `review` | Stop the current topic and print a table of this session's mistakes |
| `words` | List the target words and their coverage status |
| `skip` / `next` | Skip the current word or move to the next one |
| `repeat` | Repeat the previous sentence (voice mode) |

## Example Dialogue

**Words**: slope, mountain, swamp, ridge, valley, muddy, plateau, plain　**Level/Goal**: B1 / daily conversation

> **Coach**: Let's chat about hiking. Imagine you're planning a weekend hike with a friend — your goal is to ask about the terrain and choose a route. A **valley** is the low land between mountains, and a **slope** is the side of a hill. Do you prefer a gentle walk on a **plain**, or climbing a steep slope?
>
> **You**: I like plain, because climb mountain tired.
>
> **Coach**: Nice try! Two small fixes:
> - **I like plains, because climbing a mountain is tiring.**
> - Reason: grammar — plural "plains" and gerund "climbing"; "tired" describes people, "tiring" describes the activity.
>
> Now, would you rather walk through a muddy valley or across a high plateau?

## Who Is It For?

- Learners who want to build vocabulary through **real conversation** instead of rote word lists;
- Learners preparing for **IELTS speaking, daily conversation, travel English, or job interviews**;
- Users who want to practice anytime with an AI agent **voice call**.

## Repository Structure

```text
ai-vocab-conversation/
├── SKILL.md        # The skill itself: the full workflow instructions loaded by the agent
├── README.md       # Chinese README
├── README.en.md    # English README
└── LICENSE         # MIT License
```

## Roadmap

- Refine listening/speaking workflows and add more scenario templates;
- Extend to **reading** (contextual short passages) and **writing** (sentence-building from speaking) in later releases;
- Add pronunciation feedback and progress tracking where the platform supports it.

## Contributing

Issues and pull requests are welcome — share your usage experience, scenario ideas, or teaching suggestions, or improve `SKILL.md` directly.

## License

This project is released under the [MIT License](LICENSE).
