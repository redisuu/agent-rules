# agent-rules

給所有 AI agent（Claude Code、Antigravity/agy、Gemini、Codex…）用的共用規則。

| 檔案 | 用途 |
|---|---|
| `AGENTS規範.md` | 角色分工（誰發想、誰寫程式、誰驗收）、Spec 格式、省額度鐵律 |
| `sk-goal/SKILL.md` | 目標循環 skill：派工 → 驗收 → 修正，直到達標 |
| `ERROR-LEARN.md` | 踩雷規則檔：agent 自動寫入候選規則，出現 2 次升級成正式規則 |
| `Gemini-Gem設定.md` | 在 Gemini App 建立「sk-goal 架構師」Gem 的設定 |

本機位置：`/Users/hongshuoheng/多工合作agent/給agent學習/`

## 接到專案（每個專案做一次）

在專案的 `CLAUDE.md`、`AGENTS.md`、`GEMINI.md` 開頭各加這段（有哪個加哪個）：

```
開工前先在 /Users/hongshuoheng/多工合作agent/給agent學習/ 跑 git pull，
再讀該資料夾的 AGENTS規範.md、ERROR-LEARN.md；
使用者給目標或 Spec.md 要自動完成時，照 sk-goal/SKILL.md 執行。
本專案自己的規則跟它們衝突時，以本專案規則為準。
```

## 讓 Claude Code 能用 /sk-goal 叫出來（Mac 做一次）

在 Mac 的「終端機」貼上：

```
mkdir -p ~/.claude/skills && ln -s ~/多工合作agent/給agent學習/sk-goal ~/.claude/skills/sk-goal
```

這是「捷徑」：skill 正本還是在這個資料夾，改這裡就同步生效。

## 第一次設定（Mac 終端機，各做一次）

1. Antigravity CLI 登入：打 `agy`，照畫面登入後用 `/quit` 離開。之後 Claude Code 才能用 `agy -p` 派工。
2. 安裝 Colab CLI：
   ```
   brew install uv
   uv tool install google-colab-cli
   uv tool update-shell
   ```
   關掉終端機重開，打 `colab usage`，第一次會跳出登入網址，照著登入一次。
