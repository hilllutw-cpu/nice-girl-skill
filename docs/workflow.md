# 產圖流程

## 流程總覽

需求確認 → 建立基準 → 組裝 prompt → 產圖 → 初檢 → 修正重產 → 自檢三問題 → 三專家評審 → 90 分門檻 → 交付歸檔

## 步驟

### 1. 需求確認

確認用途、主題、景別（特寫／半身／全身）、尺寸比例、交付格式與數量。

### 2. 建立基準

- 臉部：選定臉 A（`references/templates/fixed-a-face.webp`）或臉 B（`references/templates/fixed-b-face.webp`），二選一，不得混用。
- 身形：以身形 A（`references/templates/fixed-outfit-body-a.webp`）為基準。
- Base：Baseline A（`references/templates/baseline-a.webp`，Fleurette 項鍊）為造型與身形總覽，臉部身份仍以選定的臉 A／B 為準，不得以 Baseline A 的臉取代臉 A／B。
- 總覽：對照基準整理圖 `references/templates/baseline-board.jpg` 確認整體一致性。
- 其餘基準依 [references/baseline.md](../references/baseline.md) 逐項定出造型、姿勢、場景、光影與構圖。

### 3. 組裝 prompt

依 [references/prompt-template.md](../references/prompt-template.md) 依序寫入主體、外觀、服裝、姿勢、場景、光線、鏡頭與畫質，並加入負面描述排除多指、臉部變形、文字亂碼等缺陷。

### 4. 產圖

依記錄的參數產出候選圖，原始檔保留不覆蓋，檔名依 [standards.md](standards.md) 命名。

### 5. 初檢

快速篩除臉部崩壞、肢體錯誤、構圖嚴重偏移的圖片。

### 6. 修正重產

針對未通過項目一次調整一至兩項後重產，並記錄變更內容。

### 7. 評分檢查

依 [quality-check.md](quality-check.md) 依序通過自檢三問題、三專家評審與 90 分門檻，任一關不過不得交付；淘汰項一票否決。

### 8. 交付歸檔

交付通過檢查的圖片，並歸檔 prompt、參數、使用的基準圖與檢查分數。
