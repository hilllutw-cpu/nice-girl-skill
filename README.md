# Nice Girl Skill

> **一句話**：Nice Girl 是一套讓 AI 女工程師角色「每次生成都是同一個人」的資產庫＋操作手冊——基準圖、模板、目錄、生成方法與品管門檻全部文件化，換平台、換使用者、換生圖引擎都能接軌重現。

本 repo 同時是**備份**與**跨平台移轉包**：不靠單一平台的記憶，讀本 README → 對應模組 → 模板圖與 catalog，即可開工。參考影片連結與個人資料不上公開 repo。

---

## 1. 我們有什麼（資產總覽）

| 資產 | 內容 | 位置 | 狀態 |
| --- | --- | --- | --- |
| 身份基準 | Face A（自然身份／色調）、Face B（眼神精緻度上限）、Baseline A、身形 A | [references/](references/) | 已鎖定 |
| 臉部 90 法 | 黑白素描框架底稿＋分層上色 SOP、提示詞模板、QC 清單、失敗模式、流程圖、灰階底稿圖 | [face-framework/](face-framework/) | 已落地，頭像／高馬尾過 90 |
| 髮型模板 | NG-HAIR-01～15（長直、馬尾、辮子、丸子、短髮五款） | [hair/](hair/) | 01～15 過 90 專家審 |
| 身形範本 | 頸下範本 01 皮克球／02 主範本／03 變體＋底稿報告 | [body/](body/) | 範本可用；素描底稿未定版 |
| 目錄 Catalog | 73 筆：身份／表情／姿勢／服裝／髮型／身形／配飾，可組套餐 | [catalog/catalog.json](catalog/catalog.json) | 可用；外部姿勢縮圖待裁入 |
| 規範文件 | 標準、流程、品管、影片、服裝、臉部規格、表情錨點、髮型服裝 | [docs/](docs/) | 持續更新 |
| 影片記錄 | 耶誕手勢舞 10 秒等基線影片 | [videos/](videos/) | 基線已允收 |

### 人物是誰

Nice Girl，AI 女工程師：甜美外表、眼神明亮，工作專注、日常放鬆開朗。特質：運動（棒球、皮克球、拳擊有氧、瑜伽）、唱歌（清亮氣聲風格）、吉他、手勢舞。招牌：反戴黑帽（造型明示時）、細肩帶短版上衣、小比例金飾。

### 核心概念（先懂這五條，再看方法）

1. **一致性優先**：同一人跨姿勢／服裝／髮型／表情穩定重現，比單張好看重要。
2. **臉與身形比例是重點**：眼神、臉型、膚色、體態比例不可漂移；胸腹是魅力呈現，落差不大即可，不追求每張完全完美，也不要鬆垮或過壯的極端。
3. **精確描述**：身形可用三圍等量化規格描述，讓生圖引擎理解需求；量化是工程規格，不是物化或色情化。數字進 QC 區間，不盲目塞進提示詞——地標未定義的比例會把軀幹做窄或做壯（已實證，見身形進度）。
4. **乾淨重生**：不修補舊圖、不貼回拼接；方法錯就換方法重跑，不越修越亂。
5. **誠實標籤**：渲染圖不稱實機照、未送檢不稱通過、合成圖標明合成、自製樣張不稱原圖。未過門檻必列專家問題＋修正建議與方式，自修重跑不降標。

---

## 2. 怎麼應用（使用者怎麼用）

### 2.1 Menu 選單 → 套餐 → 送出

使用者不需要寫提示詞，只要在選單挑組合、送出套餐，Muse 負責整合：

```text
┌─ Menu 選單 ─────────────────────────────┐
│ 人物   Face A（唯一，固定）              │
│ 表情   E00 靜態微笑 / E02 露齒微笑 / …   │
│ 姿勢   手勢舞 / 站立 / 坐姿 / 皮克球 …    │
│ 髮型   NG-HAIR-01～15                   │
│ 服裝   優先黑套 / 版1～4 / N01～N10 …    │
│ 配飾   Fleurette / Sweet Butterflies / │
│        Frivole ＋ Lucky Spring          │
│ 場景   攝影棚暖灰 / 日常 / 舞台 …         │
└──────────────┬──────────────────────────┘
               │ 送出套餐（ID 清單）
               ▼
   Muse 整合階層化提示詞（見 §3）
               ▼
   生圖引擎生成 3 候選 → 自檢 → 三專家 → 交付
```

規則：Menu 主要人物只有 Face A；EXP／POSE／OUTFIT 只管表情／動作／服裝；Face B、Baseline A、身形 A 是參考不可選。外部目錄只取 POSE，外部人物只作髮型參考、不取身份與服裝。

### 2.2 套餐範例

| 情境 | 套餐（ID 組合） | 用途 |
| --- | --- | --- |
| 日常定裝 | Face A ＋ E00 ＋ 站立 ＋ Hair01 ＋ 優先黑套 ＋ Frivole | 基準半身 |
| 皮克球 | Face A ＋ E02 ＋ 皮克球姿勢 ＋ Hair04 高馬尾（不戴帽）＋ N05 ＋ 身形範本 01 | 運動場景 |
| 唱歌舞台 | Face A ＋ 唱歌表情 ＋ Hair05 半扎 ＋ N08 酒紅舞台 | 表演 |
| 吉他日常 | Face A ＋ E00 ＋ Hair08 側低單辮 ＋ N09 吉他襯衫 | 生活感 |
| 身形驗證 | 頸下裁切 ＋ 標準服裝（黑細肩帶＋韻律褲）＋ 身形範本 02 | 只驗比例不看臉 |

### 2.3 直接下指令也可以

不用選單時，一句話講清「換什麼、不換什麼」即可，例如：

- 「用黑色優先套，髮型換高馬尾，其他不變，乾淨重生一張。」
- 「身形模板頸下膝上，標準服裝，先給提示詞我看。」
- 「這張未過，列專家問題和修正方式，自修重跑。」

Muse 會先呈現提示詞（生圖前必呈現），確認後生成；未過門檻主動回報問題＋修正，不等使用者抓錯。

---

## 3. Muse 怎麼用（整合階層化提示詞）

收到套餐後，Muse 不是把 ID 拼成長句丟給引擎，而是依固定階層組裝。每一層有唯一職責，互不污染：

```mermaid
flowchart TD
    A[套餐 ID 清單] --> B[L0 讀規格＋取樣成功案例<br/>色值/服裝定義，不憑記憶]
    B --> C[L1 幾何層<br/>臉部灰階框架底稿 / 身形剪影座標]
    C --> D{底稿過門檻?}
    D -- 否 --> C
    D -- 是 --> E[L2 膚色層<br/>粉白 RGB 203,180,177、背景暖灰]
    E --> F[L3 五官層<br/>眼眉鼻唇、內摺雙眼皮、眼神]
    F --> G[L4 髮型層<br/>NG-HAIR 模板、空氣瀏海不變]
    G --> H[L5 服裝層<br/>細肩帶規格/套餐服裝、身形比例]
    H --> I[L6 配飾層<br/>小比例項鍊、單腕手鍊]
    I --> J[L7 負向清單<br/>黃膚/瓷化/管狀上臂/手指黏連…]
    J --> K[自包含提示詞<br/>跨平台無 Skill 可貼用]
    K --> L[生圖 3 候選 → 自檢三問題 → 三專家]
    L --> M{88/90 門檻}
    M -- 未過 --> N[列專家問題＋修正建議<br/>單變因乾淨重生]
    N --> C
    M -- 過 --> O[交付＋提示詞回寫模板]
```

![生成流程圖](face-framework/flowchart.png)

### 階層職責表

| 層 | 管什麼 | 不管什麼 | 依據 |
| --- | --- | --- | --- |
| L0 規格取樣 | 色值、服裝定義、成功條件 | 不生成 | docs/、成功案例取樣 |
| L1 幾何 | 臉型比例、身形剪影、姿勢結構 | 不上色、不加細節 | 灰階底稿、座標驗證 |
| L2 膚色 | 膚色、背景、光線色溫 | 不改五官 | Face A 取樣色票 |
| L3 五官 | 眼神、眉、鼻、唇、腮紅 | 不換身份 | face-spec |
| L4 髮型 | 收攏／捲度／長度 | 不換瀏海髮色 | NG-HAIR 模板 |
| L5 服裝身形 | 服裝規格、腰腹比例 | 不改臉 | outfits、body 範本 |
| L6 配飾 | 項鍊手鍊小比例 | 不搶眼 | 配飾規格 |
| L7 負向 | 歷史失敗模式封鎖 | — | FAILURE-MODES |

### 提示詞原則

- **自包含**：完整陳述取景、比例、色票、服裝規格與負向清單；貼到不同平台、未導入 Skill 也能跑出高相似，不靠「你懂的」記憶。
- **分層架構**：自包含的是內容，執行仍分層（底稿先過門檻才上色），不是單層長提示硬抽。
- **生圖前先呈現**：Muse 先給提示詞，使用者確認或授權自主後才跑。
- **過關回寫**：專家過關後，提示詞納入對應模板並更新版本，下次直接複用。
- **單變因**：每批只改一個變因，同條件 3 候選，結果可歸因。

### 品管門檻

| 門檻 | 意義 |
| --- | --- |
| 88 | 實務可交付 |
| 90 | 理想；只卡重大缺陷（臉型、眼神、膚色、體態、胸／腹／身長比例），小缺失給優化建議不卡圖 |
| 服裝 85 | 定裝時服裝細節可讓步，臉與比例不可 |

流程：自檢三問題 → 三專家（人物／攝影妝髮／服裝體態，含敵對把關）→ 未過列問題＋修正建議自修重跑 → 過關才交付並附對比圖（同裁切、同尺度、眼線對齊；手機看圖附重點區域原比例放大，不拉扯）。

---

## 4. 示意圖集

### 4.1 臉型：灰階框架 → 成品

Face A 為自然身份／色調基準，Face B 只作眼神精緻度上限（不借其外摺雙眼皮型），Baseline A 不參與生臉。眼：大圓杏眼、深棕大虹膜近乎全露、低位內摺無第二線、長細上揚眼線翼；膚色粉白低飽和（約 RGB 203,180,177），背景中性暖灰（約 RGB 150,143,132），不黃。素描只是建構方法，成品永遠是真實照片式肖像。

| 灰階框架底稿（L1 幾何） | Face A（身份基準） | Face B（精緻上限） |
| --- | --- | --- |
| ![Face A 灰階框架底稿](face-framework/assets/faceA-framework-draft.webp) | ![Face A](references/templates/fixed-a-face.webp) | ![Face B](references/templates/fixed-b-face.webp) |

| Baseline A | 基準整理圖 | 身形 A（服裝／比例參考） |
| --- | --- | --- |
| ![Baseline A](references/templates/baseline-a.webp) | ![基準整理圖](references/templates/baseline-board.jpg) | ![身形 A](references/templates/fixed-outfit-body-a.webp) |

### 4.2 髮型 NG-HAIR-01～15

只換收攏／捲度／長度，不換空氣瀏海、臉側碎髮與蜂蜜棕髮色；高馬尾（04）預設不戴帽，除非造型明示。01～15 以 90 法建模板並經專家審查（11 鎖骨 Lob 經乾淨重生修正後通過）。

| 01 經典長直＋反戴帽 | 02 不戴帽長直 | 03 低馬尾＋帽 | 04 高馬尾 | 05 半扎公主頭 |
| --- | --- | --- | --- | --- |
| ![Hair01](hair/NG-HAIR-01-90.webp) | ![Hair02](hair/NG-HAIR-02-90.webp) | ![Hair03](hair/NG-HAIR-03-90.webp) | ![Hair04](hair/NG-HAIR-04-ponytail-90.webp) | ![Hair05](hair/NG-HAIR-05-90.webp) |
| 06 大波浪 | 07 C 彎內扣 | 08 側低單辮 | 09 雙低辮 | 10 低丸子 |
| ![Hair06](hair/NG-HAIR-06-90.webp) | ![Hair07](hair/NG-HAIR-07-90.webp) | ![Hair08](hair/NG-HAIR-08-90.webp) | ![Hair09](hair/NG-HAIR-09-90.webp) | ![Hair10](hair/NG-HAIR-10-90.webp) |
| 11 鎖骨 Lob | 12 肩上直髮 | 13 耳下短直 | 14 Lob 低馬尾 | 15 肩上微捲 |
| ![Hair11](hair/NG-HAIR-11-90.webp) | ![Hair12](hair/NG-HAIR-12-90.webp) | ![Hair13](hair/NG-HAIR-13-90.webp) | ![Hair14](hair/NG-HAIR-14-90.webp) | ![Hair15](hair/NG-HAIR-15-90.webp) |

### 4.3 身形範本（頸下判定，不看臉）

身形模板只截頸部以下。02 為主範本（原型），01 皮克球場景用，03 為變體。量化基準 165cm／59kg、94-63-93、7.4 頭身（Body A 量測）；腹部平坦微肉、微腹肌線可，下腹外凸淘汰。身形比例一致是重點——不要每次高矮胖瘦不同；胸腹落差不大即可。

| 範本 01 皮克球 | 範本 02 主範本 | 範本 03 變體 |
| --- | --- | --- |
| ![Body01](body/NG-BODY-TEMPLATE-01.webp) | ![Body02](body/NG-BODY-TEMPLATE-02.webp) | ![Body03](body/NG-BODY-TEMPLATE-03.webp) |

**身形進度（誠實狀態，未定版）**：反向工程素描底稿 v4／v5 未全過 90（上臂管狀待修、胸壓扁待修、短褲遮髖改貼身無口袋韻律褲；手指黏連在草圖僅示意、後續生圖須注意）。座標驗證發現舊比例 85/71/85 的「肩寬」地標未定義，模型以三角肌理解會把軀幹做窄，校準前禁用該比例生成；校準共識胸／腰 ≈1.35 優先查，數字只進 QC。下一步：完美身形（略側身）先轉正面標準姿勢＋標準服裝再反向工程，避免側身投影失真。構圖順序：部位結構（頸肩優先）→ 透視／動作線 → 結構草圖 → 剪影檢查 → 草稿細節 → 線稿上色，未過門檻不上色。報告見 [body/REPORT.md](body/REPORT.md)、[body/REPORT-v5.md](body/REPORT-v5.md)。

### 4.4 服裝與配飾

| 類別 | 內容 |
| --- | --- |
| 標準服裝（身形模板） | 黑細肩帶貼身短版（低磅薄棉、無羅紋無紋路、平滑深 U、下緣肚臍上方）＋貼身無口袋韻律褲；腰腹腿全露驗比例，服裝只是載體 |
| 優先兩套 | 黑細肩帶＋淺藍高腰牛仔褲（主）；白細肩帶＋淺灰短裙（變體） |
| 四套穿搭 | 版 1 率性街頭／版 2 清新約會／版 3 輕熟都會／版 4 度假鬆弛，見 [docs/outfits.md](docs/outfits.md)，不混搭 |
| 自建服裝 | NG-OUTFIT-N01～N10（招牌街頭、約會、都會、度假、皮克球、瑜伽、工程師、舞台、吉他、肖像），見 [docs/hair-and-looks.md](docs/hair-and-looks.md) |
| 配飾 | Fleurette／Sweet Butterflies／Frivole 小比例擇一；Lucky Spring 單腕中等鬆度；無手套、無戒指耳環（除非明示）；淘汰 10／20 長鍊 |

| Fleurette | Sweet Butterflies | Frivole |
| --- | --- | --- |
| ![Fleurette](references/templates/locked-halfbody-fleurette.webp) | ![Sweet Butterflies](references/templates/sweet-butterflies-lucky-spring.webp) | ![Frivole](references/templates/locked-halfbody-frivole.webp) |

### 4.5 動作／表情／影片

- 動作只取姿勢結構：動作線 → 肩臀反傾對稱平衡 → 四肢 → 草圖細節。外部目錄只取 POSE。
- 表情錨點已建（A 級核心錨點＋10 張手勢舞模板幀，本地資產）；缺真中性／嚴肅／疑惑／生氣／害羞／唱歌，待大臉鎖定後補，不以笑臉冒充。
- 影片基線：固定機位半身手勢舞；參考影片須逐幀分析音樂／動作／服裝，QC 核對相似度，不拿舊模板換裝交卷。影片檔見 [videos/](videos/)，規範見 [docs/video.md](docs/video.md)。

---

## 5. 文件地圖（想深入看哪）

| 你想知道 | 看這裡 |
| --- | --- |
| 臉部怎麼鎖 90 | [face-framework/README.md](face-framework/README.md)（SOP）、[PROMPT-TEMPLATE](face-framework/PROMPT-TEMPLATE.md)、[QC-CHECKLIST](face-framework/QC-CHECKLIST.md)、[FAILURE-MODES](face-framework/FAILURE-MODES.md) |
| 臉部規格細節 | [docs/face-spec.md](docs/face-spec.md)、[references/baseline.md](references/baseline.md) |
| 服裝怎麼搭 | [docs/outfits.md](docs/outfits.md)、[docs/hair-and-looks.md](docs/hair-and-looks.md) |
| 流程與品管 | [docs/workflow.md](docs/workflow.md)、[docs/workflow-qc.md](docs/workflow-qc.md)、[docs/quality-check.md](docs/quality-check.md)、[docs/standards.md](docs/standards.md) |
| 表情錨點 | [docs/expression-anchors.md](docs/expression-anchors.md) |
| 影片怎麼做 | [docs/video.md](docs/video.md) |
| 目錄資料 | [catalog/catalog.json](catalog/catalog.json)（73 筆） |
| Skill 入口 | [SKILL.md](SKILL.md)、[INSTALL.md](INSTALL.md)、[NOTICE.md](NOTICE.md) |

```text
nice-girl-skill/
├── README.md            # 本文件：有什麼／怎麼應用／Muse 怎麼用
├── SKILL.md             # Skill 入口
├── docs/                # 規範、流程、品管、影片、服裝、臉規格、表情、髮型服裝
├── references/          # 基準說明與範本圖（Face A/B、Baseline A、身形 A、項鍊）
├── face-framework/      # 臉部 90 法 SOP/模板/QC/失敗模式/流程圖/灰階底稿
├── hair/                # NG-HAIR-01～15 髮型模板圖
├── body/                # 身形範本 01～03 與底稿報告
├── catalog/             # catalog.json（73 筆）
└── videos/              # 影片基線記錄
```

移轉時整包複製本 repo，不得只取單一檔案，否則基準、範本與檢查標準會遺失。

---

## 6. 授權與聲明

文件、流程與 prompt 模板採 MIT License，見 [LICENSE](LICENSE)；範本圖與影片不隨 MIT 再散布，僅供基準對照，見 [NOTICE.md](NOTICE.md)。Fleurette／Sweet Butterflies／Frivole／Lucky Spring 為 Van Cleef & Arpels 產品線名稱，本 repo 僅作造型比例參考，未獲品牌授權，不代表背書；產出不得宣稱為品牌正品或用於仿冒販售。人物為成年女性，健康、自然、得體；不用未授權真人肖像、商標或受保護角色造型。

變更記錄見 [CHANGELOG.md](CHANGELOG.md)。
