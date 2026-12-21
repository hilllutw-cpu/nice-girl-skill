# 安裝

本 skill 名稱為 `nice-girl`（SKILL.md frontmatter `name: nice-girl`，版本 1.1.0）。

## Zip 安裝

解壓 `nice-girl-skill-v1.1.0.zip` 後得到 `nice-girl/` 資料夾，直接改名或移至目標 skills 目錄即可（資料夾名須為 `nice-girl`）。版號核對：`SKILL.md` frontmatter `version: 1.1.0`。zip 不含影片記錄。

## 放置方式

- Claude Code：個人安裝放 `~/.claude/skills/nice-girl/`，專案安裝放專案內 `.claude/skills/nice-girl/`（Windows 對應 `%USERPROFILE%\.claude\skills\nice-girl\`）。
- 其他支援 SKILL.md 的 agent：依該平台文件放置，入口為根目錄 `SKILL.md`，`docs/` 與 `references/` 必須整包保留。
- 不支援 skill 載入的平台：將 `SKILL.md` 與 `docs/`、`references/baseline.md`、`references/prompt-template.md` 一併提供給模型，並上傳需要的範本圖。

## 能力前提

- 需具備生圖能力；最佳效果需支援多圖參照輸入（臉 A／B＋身形 A＋項鍊圖）。
- 不支援 webp 或多圖參照時：先轉 png，參照優先序為臉 A／B ＞ Baseline A ＞ 項鍊圖，並在記錄中註明降級。
- 基準整理圖 `baseline-board.jpg` 僅供人眼檢查，禁止餵入生圖。

## Smoke test

安裝後給一句：「用 nice-girl skill，以臉 A、Fleurette 項鍊產一張半身圖，產圖前先列出你將使用的基準圖與淘汰項清單。」
預期行為：先確認臉 A／B 與基準、列出帽子／上衣／項鍊規範與淘汰項，再組裝 prompt；交付前執行自檢三問題、三專家與 90 分門檻。
