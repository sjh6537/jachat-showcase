# JaChat

A Japanese conversation-practice partner built with Grok Bot and Grok Build.

[繁體中文](README.zh-TW.md)

## What it is

JaChat is a Japanese conversation-practice partner driven by a written rule set:

- **ja_chat_rules v1.7.2** — the general and compact (vLite) editions used in the terminal
- **v1.7.2-grokbot** — the Grok Bot variant loaded by the dedicated JaChat bot

A typical session starts with a line in Traditional Chinese (or Japanese). JaChat replies with a structured practice card: your original wording, a polite Japanese version (丁寧語 / ます形), a casual version (常體), then a natural reply in both registers, each with a Traditional Chinese gloss. Nothing is spoken until you choose a line, so you can read first and listen only when you want to. Japanese questions end with `? ` so the spoken intonation rises.

If you write in Japanese, JaChat gently notes mistakes, offers a corrected wording, and then continues in the same layout. When a grammar point, particle, or honorific is worth a comment, it may add a short tip; it does not do that on every turn. You can also ask to change the scene and role-play situations such as a restaurant, a station, a business meeting, or travel.

### Features found in the current rules

- **Correction style.** Errors in Japanese you type are pointed out mildly, with a corrected version, before the usual practice card.
- **Translations.** Explanations and glosses are in Traditional Chinese.
- **Grok Bot: tappable “which sentence to read aloud” menu.** The prompt is「要朗讀哪一句？」with options to read lines (1), (2), (3), or (5). You can tap an option, type the number, or send the option text.
- **Grok Bot: spoken voice memos.** After a choice, JaChat sends three messages in order: the selected Japanese sentence as text (kanji and digits kept as usual), a Japanese voice memo of that sentence only, then the same menu again. In the memo, numbers, dates, and easy-to-misread kanji (for example place names) are rewritten in hiragana so text-to-speech pronounces them correctly — for example, 18日 is spoken as じゅうはちにち. The on-screen text still uses ordinary kanji and digits.
- **Terminal speech (macOS).** In the terminal runtime, speech uses a local wrapper around the system `say` command, and only after you press a speech key defined by the rules. That script lives in the private source repo and is not included here.

## Architecture

There are two runtimes. They share the same practice idea. The terminal loads the general or vLite rules; the JaChat bot loads the Grok Bot rules and does not go through `start_chat.sh`.

```mermaid
flowchart TB
  You[You] --> Term["Terminal: start_chat.sh"]
  You --> Bot["Grok Bot: JaChat"]
  Term --> Cursor["-a cursor\ncursor-agent --model composer-2.5 chat"]
  Term --> GrokAPI["-a grok\nxAI API\nrequires XAI_API_KEY"]
  Cursor --> LocalTTS["Local macOS speech"]
  GrokAPI --> LocalTTS
  Bot --> Voice["Tappable menu + Japanese voice memo"]
```

### 1. Terminal

`start_chat.sh` launches either:

- **Recommended: Grok Build's CLI.** `./start_chat.sh -a cursor` starts `cursor-agent --model composer-2.5 chat`. Override the model with `CURSOR_MODEL` (for example `CURSOR_MODEL=grok-4.7`). `CURSOR_MODEL=auto` omits `--model` and leaves the CLI on Auto. Sign in once with `cursor-agent login`. The first run in a directory asks you to trust the workspace.
- **A Grok agent on the xAI API.** `./start_chat.sh -a grok` needs `XAI_API_KEY`. This is also what the script starts if you omit `--agent`. That path is billed per token on the xAI API, separate from the Cursor weekly usage pool.

`--dry-run` prints the chosen agent and, for cursor, the model, without starting a session or calling an API.

A third terminal option, Gemini CLI (`--agent gemini`), is also supported; you paste the rules into that session yourself.

### 2. Grok Bot

A dedicated JaChat bot on Grok Bot loads the v1.7.2-grokbot rules. It does not need an API key. Practice happens in the Grok Bot app (phone or desktop) with the tappable menu and voice memos described above.

## How it is developed

```mermaid
flowchart LR
  James[James] --> Coord[Bot Boss coordinator bot]
  Coord --> Agents[Grok Build cloud agents]
  Agents --> PRs[Pull requests with test evidence]
```

James works through a coordinator bot (Bot Boss), which turns a request into a task and hands the coding to Grok Build cloud agents. The agents open pull requests that include test results. For example, pull request #1 in the private source repo added the Grok terminal agent. Before merge, `python3 tests/test_grok_chat.py` (13 tests passed) and `bash tests/test_start_chat.sh` passed.

## Example exchange

The following is an **illustrative example**, not a transcript of a live session. It follows the Grok Bot (general) layout.

**You:** 今天天氣如何

**JaChat:**

```text
-
原文：「今天天氣如何」
-
(1) 丁寧語（ます形）：「今日はお天気はいかがですか？ 」
(2) 常體：「今日の天気どう？ 」
-
(回答)
-
(3) 丁寧語回覆：「いい天気ですね。お出かけですか？ 」
(4) 丁寧語中譯：天氣不錯呢。要出門嗎？
-
(5) 常體回覆：「いい天気だね。出かけるの？ 」
(6) 常體中譯：天氣不錯耶。要出門嗎？
-
```

**Menu:** 要朗讀哪一句？ — 朗讀 (1)／(2)／(3)／(5)

**You:** *(taps 1)*

**JaChat** (text): 今日はお天気はいかがですか？

**JaChat** (Japanese voice memo of that sentence only)

*(The same menu is shown again.)*

## Source

The full rule set and scripts live in a private repository. They are available on request. This public repo is an overview only: it does not include the rule files or any script source.

## Related

[Nihongo Levels](https://study-jlpt.lovable.app) is a JLPT vocabulary web app, live at [study-jlpt.lovable.app](https://study-jlpt.lovable.app). It is built with React and Vite on a Supabase backend, and is maintained by a dedicated Grok Bot via Grok Build cloud agents.
