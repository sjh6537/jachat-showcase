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

## Screenshots

### Grok Bot

These are real screenshots from the JaChat bot in the Grok Bot app.

**Planning a trip to Ishigaki.** A question in Traditional Chinese about places to visit on Ishigaki and how to arrange a five-day, four-night itinerary. JaChat replies with the original line, polite (1) and casual (2) Japanese, then polite and casual replies (3)–(6) with Traditional Chinese glosses, a short tip on how「五天四夜」is said in Japanese, and a tappable menu titled「要朗讀哪一句？」with options A–D.

![JaChat on Grok Bot: an Ishigaki trip question, the full practice card, and a tappable read-aloud menu](screenshots/bot-01.png)

**Reading two lines aloud.** After tapping B (the casual translation) and D (the casual reply), JaChat shows each chosen Japanese sentence and a Japanese voice memo (0:06 and 0:20).

![JaChat on Grok Bot: tapping B and D plays a voice memo of the selected sentence](screenshots/bot-02.png)

### CLI

These images show real Composer 2.5 output from a JaChat CLI session (`./start_chat.sh -a cursor`, vLite rules), presented as a clean terminal rendering.

**A short self-introduction.** A line in Traditional Chinese is turned into polite (K) and casual (P) Japanese. Pressing `R` shows the reply in both registers, which follows up by asking what film was watched.

![JaChat CLI: a Chinese self-introduction, with polite and casual Japanese and a follow-up reply](screenshots/cli-01.png)

**A correction, then a follow-up.** The typo `見るました` is corrected to `見ました` / `見た`. Pressing `R` shows a reply that asks which Studio Ghibli film was watched.

![JaChat CLI: correcting 見るました to 見ました / 見た, then a follow-up question](screenshots/cli-02.png)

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
