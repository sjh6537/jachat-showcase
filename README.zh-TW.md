# JaChat

用 Grok Bot 與 Grok Build 打造的日語會話練習夥伴。

[English](README.md)

## 這是什麼

JaChat 是一套由規則檔驅動的日語會話練習夥伴：

- **ja_chat_rules v1.7.2**：終端機使用的一般版與精簡版（vLite）
- **v1.7.2-grokbot**：專用 JaChat bot 載入的 Grok Bot 版規則

一次練習通常從一句繁體中文（或日文）開始。JaChat 會回一份結構清楚的練習卡：你的原句、丁寧語（ます形）譯文、常體譯文，再給出兩種語體的自然回覆，並附繁體中文翻譯。在你選要朗讀的句子之前不會出聲，可以先看再聽。所有日文疑問句句尾會加上 `? `，讓朗讀時語調上揚。

如果你用日文輸入，JaChat 會溫和指出錯誤並給出修正版，再依同樣格式繼續。遇到值得一提的文法、助詞或敬語時，可能補一句簡短提示，但不會每輪都加。你也可以要求換情境，用餐廳、車站、商務會議、旅遊這類場合做角色扮演。

### 現行規則裡的功能

- **訂正方式。** 你用日文寫錯時，會先溫和指出並給出修正，再進入一般的練習卡。
- **翻譯。** 說明與中譯一律使用繁體中文。
- **Grok Bot：可點選的「要朗讀哪一句？」選單。** 選項為朗讀 (1)／(2)／(3)／(5)。可以點選、輸入數字，或傳送選項文字。
- **Grok Bot：日語語音備忘錄。** 選定之後依序送出三則：先以文字顯示所選那句日文（漢字與數字維持原本寫法），再送一則只含該句的日語語音備忘錄，然後再次顯示同一個選單。語音內容會把數字、日期與容易唸錯的漢字（例如地名）改寫成平假名，讓語音合成唸對，例如「18日」會唸成「じゅうはちにち」。畫面上的文字仍使用漢字與數字。
- **終端機朗讀（macOS）。** 在終端機執行時，朗讀走本機系統的 `say` 包裝指令，而且只在你按下規則定義的語音鍵之後才會出聲。該腳本放在私人原始 repo，本公開 repo 不含程式碼。

## 架構

有兩種執行方式，練習的核心相同。終端機載入一般版或 vLite 規則；JaChat bot 載入 Grok Bot 版規則，不經過 `start_chat.sh`。

```mermaid
flowchart TB
  You[你] --> Term["終端機：start_chat.sh"]
  You --> Bot["Grok Bot：JaChat"]
  Term --> Cursor["-a cursor\ncursor-agent --model composer-2.5 chat"]
  Term --> GrokAPI["-a grok\nxAI API\n需要 XAI_API_KEY"]
  Cursor --> LocalTTS["本機 macOS 朗讀"]
  GrokAPI --> LocalTTS
  Bot --> Voice["點選選單 + 日語語音備忘錄"]
```

### 1. 終端機

`start_chat.sh` 可以啟動下面兩種主要代理：

- **建議：Grok Build 的 CLI。** `./start_chat.sh -a cursor` 會執行 `cursor-agent --model composer-2.5 chat`。要用別的模型就設定 `CURSOR_MODEL`（例如 `CURSOR_MODEL=grok-4.7`）。`CURSOR_MODEL=auto` 則不帶 `--model`，交給 CLI 的 Auto。請先執行一次 `cursor-agent login`。第一次在某個目錄執行時，會詢問是否信任該工作區。
- **xAI API 上的 Grok 代理。** `./start_chat.sh -a grok` 需要 `XAI_API_KEY`。省略 `--agent` 時，腳本也是走這條路。這條路依 token 向 xAI API 計費，不從 Cursor 的每週用量池扣。

`--dry-run` 會印出選定的代理，若是 cursor 還會印出模型，但不會啟動會話，也不會呼叫 API。

終端機另外支援 Gemini CLI（`--agent gemini`）；使用時需要自行把規則貼進該會話。

### 2. Grok Bot

在 Grok Bot 上建立的專用 JaChat bot 會載入 v1.7.2-grokbot 規則，不需要 API 金鑰。練習在 Grok Bot 應用程式（手機或桌機）進行，使用上面所說的點選選單與語音備忘錄。

## 開發方式

```mermaid
flowchart LR
  James[James] --> Coord[協調 bot Bot Boss]
  Coord --> Agents[Grok Build 雲端 agent]
  Agents --> PRs[附測試結果的 pull request]
```

James 透過協調 bot（Bot Boss）提出需求，再把實作交給 Grok Build 雲端 agent。這些 agent 會開出附測試結果的 pull request。例如，私人原始 repo 的 pull request #1 新增了終端機的 Grok 代理；合併前 `python3 tests/test_grok_chat.py`（13 項通過）與 `bash tests/test_start_chat.sh` 均已通過。

## 範例對話

以下是**示意範例**，不是一次真實會話的逐字稿。格式依 Grok Bot（一般版）版面整理。

**你：** 今天天氣如何

**JaChat：**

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

**選單：** 要朗讀哪一句？ — 朗讀 (1)／(2)／(3)／(5)

**你：** *（點選 1）*

**JaChat**（文字）：今日はお天気はいかがですか？

**JaChat**（只含該句的日語語音備忘錄）

*（再次顯示同一個選單。）*

## 原始碼

完整規則檔與腳本放在私人 repo，需要時可以再提供。這個公開 repo 只做介紹，不含規則檔本文，也不含任何腳本原始碼。

## 相關專案

[Nihongo Levels](https://study-jlpt.lovable.app) 是一個 JLPT 單字網頁應用，線上版在 [study-jlpt.lovable.app](https://study-jlpt.lovable.app)。以 React、Vite 與 Supabase 後端打造，由專用的 Grok Bot 搭配 Grok Build 雲端 agent 維護。
