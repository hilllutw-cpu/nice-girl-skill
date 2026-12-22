# Nice Girl Skill

Nice Girl 是一套女性角色圖像與影片產出 Skill：以臉 A／B 與身形 A 為固定基準，依規範與產圖流程執行，交付前通過自檢三問題、三專家評審與 90 分門檻，確保人物一致、品質穩定、結果可重現與可移轉。

## 範本圖展示（範本圖（AI 生成／修圖））

### Baseline A 與基準整理圖

| Baseline A | 基準整理圖 |
| --- | --- |
| ![Baseline A](references/templates/baseline-a.webp) | ![基準整理圖](references/templates/baseline-board.jpg) |

### 臉 A、臉 B、身形 A

| 臉 A | 臉 B | 身形 A |
| --- | --- | --- |
| ![臉 A](references/templates/fixed-a-face.webp) | ![臉 B](references/templates/fixed-b-face.webp) | ![身形 A](references/templates/fixed-outfit-body-a.webp) |

### 項鍊三款示意

項鍊三款皆採官方產品小比例，不得放大搶眼；淘汰 10／20 長鍊。

| Fleurette | Sweet Butterflies | Frivole |
| --- | --- | --- |
| ![Fleurette 項鍊示意](references/templates/locked-halfbody-fleurette.webp) | ![Sweet Butterflies 項鍊示意](references/templates/sweet-butterflies-lucky-spring.webp) | ![Frivole 項鍊示意](references/templates/locked-halfbody-frivole.webp) |

範本圖檔案位於 `references/templates/`：

| 檔案 | 說明 |
| --- | --- |
| `baseline-a.webp` | Baseline A（範本圖（AI 生成／修圖）） |
| `baseline-board.jpg` | 基準整理圖 |
| `fixed-a-face.webp` | 臉 A |
| `fixed-b-face.webp` | 臉 B |
| `fixed-outfit-body-a.webp` | 身形 A |
| `locked-halfbody-fleurette.webp` | Fleurette 項鍊示意（半身鎖定） |
| `sweet-butterflies-lucky-spring.webp` | Sweet Butterflies 項鍊示意（含 Lucky Spring） |
| `locked-halfbody-frivole.webp` | Frivole 項鍊示意 |

## 四套穿搭

四套固定穿搭見 [docs/outfits.md](docs/outfits.md)，示意圖在 `references/outfits/`，不得混搭。

## 影片記錄（videos/）

| 檔案 | 說明 |
| --- | --- |
| [videos/christmas-dance-reels-10s.mp4](videos/christmas-dance-reels-10s.mp4) | 耶誕舞蹈 Reels 影片（10 秒） |
| [videos/christmas-reels-clean-draft.mp4](videos/christmas-reels-clean-draft.mp4) | 耶誕 Reels 乾淨版草稿 |

影片不隨 skill zip 移轉，僅為 repo 記錄。影片規範見 [docs/video.md](docs/video.md)：首幀抽幀檢查、LOMO 耶誕分鏡與音樂授權記錄。

## 基準

- **臉 A／B、身形 A**：臉部二選一不得混用；身形以身形 A 為準，修長、豐滿、緊實。Baseline A 與基準整理圖為總覽對照。
- **眼神眉鼻**：眼神自然有神、眉形柔順對稱、鼻樑鼻頭自然立體。
- **膚色、唇腮、頭髮**：膚色白皙自然，偏黃淘汰；唇腮自然粉潤，偏橘淘汰；頭髮柔順有光澤，僵硬或過度銳化淘汰。
- **姿勢、場景、光影、構圖、畫質**：姿勢自然、場景相符、光影一致、構圖符合用途、畫質清晰無破損。

詳見 [references/baseline.md](references/baseline.md)。

## 規範

- 人物為成年女性，健康、自然、得體；不用未授權真人肖像、商標或受保護角色造型。
- **上衣**：細肩帶、棉質、無紋素面、短版。
- **無手套**：雙手裸手，手指與關節正確。
- **項鍊三款**：Fleurette／Sweet Butterflies／Frivole，皆官方產品小比例，不得放大搶眼。
- **手鍊**：Lucky Spring，中等鬆度，僅戴於手腕，手腕外不加。
- **淘汰 10／20**：10 圖案／20 圖案長鍊淘汰；配飾比例太搶眼淘汰。
- 檔名英文小寫加連字號，不覆蓋原圖；每次記錄 prompt、參數、基準圖與檢查分數。

詳見 [docs/standards.md](docs/standards.md)。

## 產圖流程

需求確認 → 建立基準（Baseline A、臉 A／B、身形 A、基準整理圖）→ 組裝 prompt → 產圖 → 初檢 → 修正重產 → 自檢三問題 → 三專家評審 → 90 分評分 → 交付歸檔。

詳見 [docs/workflow.md](docs/workflow.md) 與 [references/prompt-template.md](references/prompt-template.md)。

## 檢查：自檢三問題、三專家、90 分門檻

1. **自檢三問題**：基準對嗎？淘汰項有嗎？能交付嗎？任一不過即修正重產。
2. **三專家評審**：人物專家、造型專家、畫面專家分別把關，任一否決即不通過。
3. **90 分門檻**：總分 100，90 分以上才可交付；80–89 分修正重產；79 分以下（<80）重建基準；淘汰項（膚色偏黃、唇腮橘、頭髮僵硬銳化、混臉、10／20、比例太搶眼、手腕外飾品、手套、上衣規格不符）一票否決。

詳見 [docs/quality-check.md](docs/quality-check.md)。

## 影片：首幀抽幀、LOMO 耶誕分鏡音樂

- 影片交付前抽首幀（並抽中段、尾段）檢查，首幀未達 90 分整支不交付。
- LOMO 耶誕分鏡：底片感暗角與漏光、耶誕場景分鏡（開場／中景／特寫／動態／結尾），濾鏡不得造成膚色偏黃或唇腮偏橘。
- 音樂：耶誕氛圍、與分鏡節拍對齊、使用有授權音樂並記錄曲名與授權。
- 實際影片檔見上方「影片記錄（videos/）」。

詳見 [docs/video.md](docs/video.md)。

## Repo 結構（skill 本體可移轉；zip 不含影片記錄）

```text
nice-girl-skill/
├── README.md                  # 本說明
├── SKILL.md                   # Skill 入口
├── nice-girl-skill-v1.1.0.zip # Skill 封裝檔（對應 v1.1.0）
├── CHANGELOG.md               # 變更記錄
├── LICENSE                    # MIT 授權（文件與模板文字）
├── INSTALL.md                 # 安裝與 smoke test
├── NOTICE.md                  # 資產與授權分層
├── docs/
│   ├── standards.md           # 規範
│   ├── workflow.md            # 產圖流程
│   ├── quality-check.md       # 自檢三問題、三專家、90 分門檻
│   └── video.md               # 首幀抽幀、LOMO 耶誕分鏡音樂
├── references/
│   ├── baseline.md            # 基準說明
│   ├── prompt-template.md     # prompt 模板
│   └── templates/             # 範本圖：Baseline A、基準整理圖、臉 A、臉 B、身形 A、項鍊三款示意
└── videos/                    # 耶誕影片與草稿
```

目前版本 v1.1.0。移轉時整包複製本 repo 或下載對應版號 zip，不得只取單一檔案，否則基準、範本圖與檢查標準會遺失。安裝方式見 [INSTALL.md](INSTALL.md)，資產授權見 [NOTICE.md](NOTICE.md)。

## LICENSE 說明

授權分層：文件、流程與 prompt 模板採 MIT License，詳見 [LICENSE](LICENSE)，可自由使用、複製、修改與散布，須保留著作權與授權聲明；範本圖與影片不隨 MIT 授權再散布，僅供基準對照，詳見 [NOTICE.md](NOTICE.md)。

Fleurette／Sweet Butterflies／Frivole／Lucky Spring 為 Van Cleef & Arpels 產品線名稱，本 repo 僅作造型比例與風格對照參考，未獲該品牌授權，不代表品牌背書或合作關係。產出圖不得宣稱為品牌正品，不得用於仿冒販售；公開或商用前，須自行評估商標與著作權風險。

## 變更記錄

見 [CHANGELOG.md](CHANGELOG.md)。

## 2026-12-22 規範更新

- 門檻：88 為實務可交付、90 為理想（取代舊 90 硬門檻）；服裝可 85；專案主同人判斷優先於分數。
- Menu 主要人物只有 Face A；EXP／POSE／OUTFIT 只是表情／動作／服裝；臉B、Baseline A、身形A 為參考不可選。
- 外部目錄只取 POSE；服飾太舊不取；沒有其他角色，外部人物只作髮型參考。
- Mid tone 色調、去AI感自然質感、Baseline A tiny waist＋腹部柔軟有肉感無腹肌線、乾淨重生不修舊圖。
- 新增文件：[docs/face-spec.md](docs/face-spec.md)、[docs/workflow-qc.md](docs/workflow-qc.md)、[docs/expression-anchors.md](docs/expression-anchors.md)、[docs/hair-and-looks.md](docs/hair-and-looks.md)（自建髮型 NG-HAIR-01～10、自建服裝 NG-OUTFIT-N01～N10，示意圖原圖不公開）。
