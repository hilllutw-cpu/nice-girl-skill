# 規範

## 人物與內容

- 人物設定為成年女性，呈現健康、自然、得體。
- 不使用未授權的真人肖像、品牌商標或受著作權保護的角色造型。
- 造型、姿勢與場景須符合當次主題，不加入與需求無關的元素。

## 一致性

- 臉部基準以 `references/templates/` 內的臉部範本圖為準（臉 A：`fixed-A-face.webp`、臉 B：`fixed-B-face.webp`），不得混用兩張臉的特徵。
- 身形基準以 `references/templates/fixed-outfit-body-A.webp`（身形 A）為準。
- 同一系列圖片的髮型、髮色、膚色與氣質保持一致；變更時須在記錄中註明。

## 命名

- 檔名使用英文小寫與連字號，例如 `nice-girl-001.png`。
- 版本以流水號或日期區分，不覆蓋原始檔。
- 範本圖固定放在 `references/templates/`，不得改名或覆蓋；新增範本須同步更新 [references/baseline.md](../references/baseline.md) 與 README。

## 記錄

每次產圖記錄：日期、用途、使用的臉部／身形基準、prompt、負面描述、參數、參照圖、產出檔名與檢查分數。

## 修正

- 一次只調整一至兩項（例如只改手部或只改光影），避免整體漂移。
- 修正前保留原圖，修正後以新檔名保存。
- 未通過 90 分門檻者不得交付，見 [quality-check.md](quality-check.md)。

## 移轉

- 本 repo 為完整移轉單位：`SKILL.md` 為入口，`docs/` 為規範與流程，`references/` 為基準與範本。
- 移轉到新環境時整包複製，不得只取單一檔案，否則基準與檢查標準會遺失。
