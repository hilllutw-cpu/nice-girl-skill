---
name: nice-girl
version: 1.1.0
description: Nice Girl 女性角色圖像產出 Skill。當需要產出、修正或檢查女性角色圖像或影片，並要求臉 A／B 與身形 A 基準、眼神眉鼻、膚色唇腮與頭髮淘汰規則、上衣與項鍊手鍊規範、產圖流程、自檢三問題三專家 90 分門檻、影片首幀抽幀或 LOMO 耶誕分鏡音樂時使用。
---

# Nice Girl Skill

## 用途

依固定基準與規範產出女性角色圖像與影片，以自檢三問題、三專家評審與 90 分門檻判定交付，確保人物一致、品質穩定、結果可重現與可移轉。

## 必讀文件

1. [references/baseline.md](references/baseline.md)：臉 A／B、身形 A、眼神眉鼻、膚色唇腮、頭髮、造型配飾基準與範本圖。
2. [docs/standards.md](docs/standards.md)：完整規範與淘汰規則。
3. [docs/workflow.md](docs/workflow.md)：產圖流程。
4. [docs/quality-check.md](docs/quality-check.md)：自檢三問題、三專家、90 分門檻。
5. [docs/video.md](docs/video.md)：影片首幀抽幀、LOMO 耶誕分鏡與音樂。
6. [references/prompt-template.md](references/prompt-template.md)：prompt 與負面描述模板。

## 四套穿搭

依 [docs/outfits.md](docs/outfits.md) 指定版本完整套用，不得混搭；示意圖 `references/outfits/outfit-1.webp` 至 `outfit-4.webp`。

## 核心基準（不得漏項）

- 臉 A／臉 B 二選一、身形 A；範本圖在 `references/templates/`（含基準整理圖）。
- 眼神自然有神、眉形柔順、鼻樑鼻頭自然。
- 膚色偏黃淘汰；唇腮偏橘淘汰；頭髮僵硬或過度銳化淘汰。
- 身形修長、豐滿、緊實。
- 黑色反戴棒球帽（簽名造型、無 logo、瀏海露出）；上衣細肩帶、棉質、無紋、短版；無手套。
- Base 預設項鍊為 Fleurette。
- 項鍊三款 Fleurette／Sweet Butterflies／Frivole 官方產品小比例；手鍊 Lucky Spring 中等鬆度、僅在手腕、手腕外不加。
- 淘汰 10／20 長鍊；配飾比例太搶眼淘汰。

## 執行原則

1. 先確認需求與基準，再組裝 prompt，不得跳過基準直接產圖。
2. 人物為成年女性，呈現健康、自然、得體；不用未授權真人肖像或商標。
3. 每次記錄 prompt、參數、基準圖與檔名；修正一次只調整一至兩項。
4. 交付前依序通過自檢三問題、三專家評審與 90 分門檻；淘汰項一票否決。
5. 影片必須首幀抽幀檢查；LOMO 耶誕分鏡與音樂依 docs/video.md。

## 交付內容

通過檢查的圖片／影片、prompt 與參數記錄、自檢三問題與三專家評審結果、90 分評分。

## 2026-12-22 規範更新

- 門檻：88 為實務可交付、90 為理想（取代舊 90 硬門檻）；服裝可 85；專案主同人判斷優先於分數。
- Menu 主要人物只有 Face A；EXP／POSE／OUTFIT 只是表情／動作／服裝；臉B、Baseline A、身形A 為參考不可選。
- 外部目錄只取 POSE；服飾太舊不取；沒有其他角色，外部人物只作髮型參考。
- Mid tone 色調、去AI感自然質感、Baseline A tiny waist＋腹部柔軟有肉感無腹肌線、乾淨重生不修舊圖。
- 新增文件：[docs/face-spec.md](docs/face-spec.md)、[docs/workflow-qc.md](docs/workflow-qc.md)、[docs/expression-anchors.md](docs/expression-anchors.md)、[docs/hair-and-looks.md](docs/hair-and-looks.md)（自建髮型 NG-HAIR-01～10、自建服裝 NG-OUTFIT-N01～N10，示意圖原圖不公開）。
