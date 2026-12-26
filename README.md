# 香港書面語 Skill

把中文改成自然的香港書面語，去除 AI 味、翻譯腔，以及內地和台灣用詞，同時保留原意。

An agent skill that rewrites Chinese into natural Hong Kong written Chinese (zh-HK).

| 原文 | 改寫後 |
|---|---|
| 當你按下按鈕的時候，你會看到一個能夠讓你選擇日期的視窗 | 按下按鈕後，你會看到選擇日期的視窗 |
| 對表格進行了仔細的修改 | 仔細修改了表格 |
| 請登錄後刷新頁面 | 請登入後重新整理頁面 |

適用於介面文字、說明文、教材、故事和 AI prompt。預設不處理粵語口語（嘅、咗、喺）；如要把口語轉成書面語，請在指示中說明。

想寫自然的廣東話口語，請用另一個 skill：[港呢啲 gongnidi](https://github.com/kenhuiskh/gongnidi)。

## 安裝

### 用 `skills` 安裝（需要 Node.js）

```bash
npx skills add kenhuiskh/humanizer-yue-hant-hk -g
```

按提示選擇工具，或用 `-a` 指定，例如 `-a claude-code`、`-a codex`、`-a antigravity-cli`、`-a opencode`。不加 `-g`，就只安裝到目前的項目。

### 用 Git 安裝

先按工具設定 skills 資料夾：

| 工具 | `SKILLS_DIR` |
|---|---|
| Claude Code | `~/.claude/skills` |
| Codex | `~/.agents/skills` |
| Antigravity CLI（`agy`） | `~/.gemini/antigravity-cli/skills` |
| OpenCode | `~/.config/opencode/skills` |
| Oh My Pi（`omp`） | `~/.omp/agent/skills` |
| Cursor、Gemini CLI、GitHub Copilot、Pi | `~/.agents/skills` |

再執行以下指令（以 Claude Code 為例）：

```bash
SKILLS_DIR=~/.claude/skills
mkdir -p "$SKILLS_DIR"
git clone https://github.com/kenhuiskh/humanizer-yue-hant-hk.git "$SKILLS_DIR/hk-written-chinese"
```

安裝後，開啟新的對話即可使用。日後更新，執行 `git -C "$SKILLS_DIR/hk-written-chinese" pull`。

其他支援 [Agent Skills](https://agentskills.io) 的工具，把整個 repo 放進該工具的 skills 資料夾便可。

## 使用

直接說出要求：

```text
用 hk-written-chinese 潤飾以下文字：……
審查 zh-HK.json 的用字，先不要修改。
把這段粵語口語轉成香港書面語：……
```

在 Claude Code 也可以輸入 `/hk-written-chinese`，在 Codex 則輸入 `$hk-written-chinese`。

## 檔案

- [`SKILL.md`](SKILL.md)：原則、流程和檢查清單
- [`references/hk-terms.md`](references/hk-terms.md)：內地、台灣和香港用詞對照

## 授權

[MIT](LICENSE)
