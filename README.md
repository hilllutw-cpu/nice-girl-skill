# Nice Girl Skill

Nice Girl 是一套女性角色圖像與影片產出 Skill：以臉 A／B 與身形 A 為固定基準，依規範與產圖流程執行，交付前通過自檢三問題、三專家評審與 90 分門檻，確保人物一致、品質穩定、結果可重現與可移轉。

## 2026-12-23 目前進度：概念、生成方式與示意

> 本 repo 同時是備份與跨平台移轉包：換平台／換使用者時，讀本 README → 對應模組文件 → 模板圖與 catalog，即可接軌，不靠單一平台記憶。參考影片連結與個人資料不上公開 repo。

### 概念想法

- **人物**：Nice Girl，AI 女工程師；甜美外表、眼神明亮，工作專注、日常放鬆開朗。運動（棒球、皮克球、拳擊有氧、瑜伽）、唱歌、吉他、手勢舞為人物特質。
- **一致性優先**：同一人跨姿勢／服裝／髮型／表情穩定重現，比單張好看重要。臉／眼神與身形比例是重點；胸腹是魅力呈現，落差不大即可，不追求每張完全完美，也不要鬆垮或過壯的極端。
- **精確描述**：身形可用三圍等量化規格精確描述，讓生圖引擎理解需求；量化是工程規格，不是物化或色情化。數字進 QC 區間，不盲目塞進提示詞（地標未定義會把軀幹做窄／做壯）。
- **誠實標籤**：渲染圖不稱實機照、未送檢不稱通過、合成圖標明合成、自製樣張不稱原圖。未過門檻要列專家問題＋修正建議與方式，自修重跑不降標。

### 生成方式（目前預設）

1. **先讀規格＋取樣成功案例**（色值、服裝定義），不憑記憶猜。
2. **臉部 90 法**：黑白素描框架底稿（Face A 量測比例）鎖幾何 → 多層提示詞分層上色（膚色→眼眉→鼻唇→髮帽→腮紅→服裝）。素描只是建構方法，成品永遠是真實照片式肖像。詳見 [face-framework/README.md](face-framework/README.md)、[提示詞模板](face-framework/PROMPT-TEMPLATE.md)、[QC 清單](face-framework/QC-CHECKLIST.md)、[失敗模式](face-framework/FAILURE-MODES.md)。
3. **身形**：頸下範本只管體態不管臉；反向工程原型 → 結構體塊底層 → 素描草圖區域定義（簡化、零文字不雜亂）→ 剪影／座標驗證 → 分層上色。構圖順序：部位結構（頸肩優先）→ 透視／動作線 → 結構草圖 → 剪影檢查 → 草稿細節 → 線稿上色，未過門檻不上色。
4. **提示詞自包含**：每次生圖前先呈現提示詞；提示詞須完整自包含，貼到不同平台、未導入 Skill 也能跑出高相似；過專家後提示詞納入對應模板並更新。最後架構仍是分層，不是單層長提示。
5. **乾淨重生**：不修補舊圖、不貼回拼接；同條件 3 候選、單變因、自檢三問題、三專家評審。門檻：88 實務可交付、90 理想；90 只卡重大缺陷（臉型、眼神、膚色、體態、胸／腹／身長比例），小缺失給優化建議不卡圖。

![生成流程圖](face-framework/flowchart.png)

### 臉型示意

Face A 為自然身份／色調基準，Face B 只作眼神精緻度上限（不借其外摺雙眼皮型），Baseline A 不參與生臉。眼：大圓杏眼、深棕大虹膜近乎全露、低位內摺無第二線、長細上揚眼線翼；膚色粉白低飽和（取樣約 RGB 203,180,177），背景中性暖灰（約 RGB 150,143,132），不黃。

| 灰階框架底稿 | Face A |
| --- | --- |
| ![Face A 灰階框架底稿](face-framework/assets/faceA-framework-draft.webp) | ![Face A](references/templates/fixed-a-face.webp) |

### 髮型示意（NG-HAIR-01～15）

只換收攏／捲度／長度，不換空氣瀏海、臉側碎髮與蜂蜜棕髮色；高馬尾（04）預設不戴帽，除非造型明示。01～15 已以 90 法建模板並經專家審查（11 鎖骨 Lob 經乾淨重生修正後通過）。

| 01 經典長直＋反戴帽 | 02 不戴帽長直 | 03 低馬尾＋帽 | 04 高馬尾 | 05 半扎公主頭 |
| --- | --- | --- | --- | --- |
| ![Hair01](hair/NG-HAIR-01-90.webp) | ![Hair02](hair/NG-HAIR-02-90.webp) | ![Hair03](hair/NG-HAIR-03-90.webp) | ![Hair04](hair/NG-HAIR-04-ponytail-90.webp) | ![Hair05](hair/NG-HAIR-05-90.webp) |
| 06 大波浪 | 07 C 彎內扣 | 08 側低單辮 | 09 雙低辮 | 10 低丸子 |
| ![Hair06](hair/NG-HAIR-06-90.webp) | ![Hair07](hair/NG-HAIR-07-90.webp) | ![Hair08](hair/NG-HAIR-08-90.webp) | ![Hair09](hair/NG-HAIR-09-90.webp) | ![Hair10](hair/NG-HAIR-10-90.webp) |
| 11 鎖骨 Lob | 12 肩上直髮 | 13 耳下短直 | 14 Lob 低馬尾 | 15 肩上微捲 |
| ![Hair11](hair/NG-HAIR-11-90.webp) | ![Hair12](hair/NG-HAIR-12-90.webp) | ![Hair13](hair/NG-HAIR-13-90.webp) | ![Hair14](hair/NG-HAIR-14-90.webp) | ![Hair15](hair/NG-HAIR-15-90.webp) |

### 身形示意（頸下範本，不看臉）

身形模板只截頸部以下判定。範本 02 為主範本（原型），01 皮克球場景用，03 為變體。量化基準 165cm／59kg、94-63-93、7.4 頭身（由 Body A 量測）；腹部平坦微肉、微腹肌線可，下腹外凸淘汰。

| 範本 01 皮克球 | 範本 02 主範本 | 範本 03 變體 |
| --- | --- | --- |
| ![Body01](body/NG-BODY-TEMPLATE-01.webp) | ![Body02](body/NG-BODY-TEMPLATE-02.webp) | ![Body03](body/NG-BODY-TEMPLATE-03.webp) |

**身形進度（誠實狀態，未定版）**：素描底稿 v4／v5 未全過 90（上臂管狀、胸壓扁、短褲遮髖等待修；手指黏連在草圖僅示意、後續生圖須注意）；下身改貼身無口袋韻律褲。座標驗證發現舊比例 85/71/85 的「肩寬」地標未定義，重測校準前禁用該比例生成；校準共識胸／腰 ≈1.35 優先查，數字只進 QC。下一步：完美身形（略側身）先轉正面標準姿勢＋標準服裝再反向工程，避免側身投影失真。報告見 [body/REPORT.md](body/REPORT.md)、[body/REPORT-v5.md](body/REPORT-v5.md)。

### 服裝示意

- **標準服裝（身形模板用）**：黑細肩帶貼身短版上衣（低磅薄棉、無羅紋／無紋路、平滑深 U、下緣肚臍上方）＋貼身無口袋韻律褲，腰腹腿全露便於驗比例；服裝只是載體，身形才是重點。
- **優先兩套**：黑細肩帶＋淺藍高腰牛仔褲（主風格）；白細肩帶＋淺灰短裙（變體）。
- **四套穿搭**版 1～4 見 [docs/outfits.md](docs/outfits.md)；自建服裝 NG-OUTFIT-N01～N10 見 [docs/hair-and-looks.md](docs/hair-and-looks.md)。
- 配飾：Fleurette／Sweet Butterflies／Frivole 小比例項鍊擇一，Lucky Spring 手鍊單腕中等鬆度；無手套、無戒指耳環（除非明示）。

### 動作／表情示意

- 動作只取姿勢結構（動作線 → 肩臀反傾對稱平衡 → 四肢 → 草圖細節），外部目錄只取 POSE，外部人物只作髮型參考、不取身份與服裝。
- 表情錨點與手勢舞模板已建（A 級核心錨點、10 張影片模板幀，本地資產）；缺真中性／嚴肅／疑惑／生氣／害羞／唱歌等表情，待大臉鎖定後補，不以笑臉冒充。
- 影片：固定機位半身手勢舞為目前最佳基線；參考影片須逐幀分析音樂／動作／服裝並在 QC 核對相似度，不拿舊模板換裝交卷。

### 目錄 Catalog

[catalog/catalog.json](catalog/catalog.json)：73 筆記錄（身份／表情／姿勢／服裝／髮型／身形／配飾），選單主要人物只有 Face A，EXP／POSE／OUTFIT 只管表情／動作／服裝。外部 153 姿勢縮圖裁入目錄仍待完成。

### 模組索引

| 模組 | 內容 |
| --- | --- |
| [face-framework/](face-framework/) | 臉部 90 法 SOP、提示詞模板、QC、失敗模式、流程圖、灰階底稿 |
| [hair/](hair/) | NG-HAIR-01～15 髮型模板圖 |
| [body/](body/) | 身形範本 01～03、底稿報告 |
| [catalog/](catalog/) | catalog.json 目錄資料 |
| [docs/](docs/) | 規範、流程、品質檢查、影片、服裝、臉部規格等 |
| [references/](references/) | 基準說明與範本圖 |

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
├── face-framework/            # 臉部90法SOP/模板/QC/流程圖/灰階底稿
├── hair/                      # NG-HAIR-01～15髮型模板
├── body/                      # 身形範本01～03與底稿報告
├── catalog/                   # catalog.json（73筆）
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
