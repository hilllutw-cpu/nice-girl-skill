# Changelog

本檔案記錄 Nice Girl Skill 的重要變更。格式參考 Keep a Changelog，版本號採語意化版本。

## [Unreleased]

# Changelog

## 2026-12-22（待專案主核准推送）
- 門檻更新：88 為實務穩定可交付門檻、90 為理想（取代低於 90 不交付）；服裝可 85、瓷化可接受。
- 新增 `docs/face-spec.md`：醫美五官剖析、臉A低位內摺眼型（廢止舊「低窄平行」）、比例包、韓系偶像淡妝非素顏、禁用詞、量化 QC。
- 穩定配方定案：臉A單參考＋中性描述＋臉高約 40% 最佳 88.5；眼放大圖實測有害、不再加回；Baseline A 不得參與生臉。
- 兩路線分工：服裝/影片原生生成優先，貼回合成降為備用且須明示；接縫放大檢查（臉頰/腮幫子/下頜線/髮際線）列必查（曾漏檢左臉頰/下頜接縫陰影）。
- 新增 `docs/workflow-qc.md`：鎖版流程、三專家、量測門檻、已知失敗模式。
- `docs/outfits.md` 更新：原始定裝下身更正為工程師/工作褲（非短褲）；新增兩套優先服裝文字索引（原圖不上公開 repo）與狀態；首飾含已否決 Alhambra 長鍊。
- 新增 `references/outfits/` 四套穿搭示意圖（候選非定版，三專家未全過 90）。
- 新增 `docs/expression-anchors.md`：表情錨點庫 A/B/C 級索引與缺口（圖片上傳待裁決）。
- 新增 `docs/video.md`：手勢舞兩版實測——黑裙版臉高 13–20% 身份 86、白灰裙版臉高 25–28% 身份 87/眼 85、末段恢復 88–89、中段笑瞇眼漂移；未過 88 者不定版。
- README/SKILL 同步上述更新與文件索引。

## [1.1.0] - 2026-12-21

### Fixed

- Baseline A 項鍊改 Fleurette 為 Base 預設；臉 A 上衣改細肩帶素面、臉 B 移除麥克風與背景污染並改 Fleurette、身形 A 項鍊改 Fleurette。
- 黑色反戴棒球帽定義為簽名造型並同步 prompt 與檢查清單。
- baseline.md 補 8 圖登記表與取用／忽略清單；基準整理圖重製並註明禁止餵圖。
- 80 分邊界改為 79 分以下（<80）重建；workflow 補自檢三問題與三專家順序。
- 範本檔名全小寫；新增 INSTALL.md 與 NOTICE.md；zip 改版號封裝。

### Added

- `INSTALL.md`、`NOTICE.md`、8 圖登記表與版號化 zip（不含影片記錄）。

## [1.0.0] - 2026-12-21

### Added

- 建立公開 repo `nice-girl-skill`（原名 `nv-gong-cheng-shi-skill`，已改名同步）。
- 上傳 Skill 檔案 `nice-girl-skill.zip`。
- 新增 README：說明、基準、規範、產圖流程與檢查 90 分門檻。
- 納入項鍊手鍊經驗：Fleurette／Sweet Butterflies／Frivole 原廠小比例、Lucky Spring 中等鬆度、淘汰 10／20、比例太搶眼淘汰、手腕外不加。
- 納入完整基準：臉 A／B、身形 A、眼神眉鼻、膚色偏黃淘汰、唇腮橘淘汰、頭髮僵硬銳化淘汰、身形修長豐滿緊實、上衣細肩帶棉質無紋短版、無手套。
- 納入影片規範：首幀抽幀、LOMO 耶誕分鏡與音樂。
