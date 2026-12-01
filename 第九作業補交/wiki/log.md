# 知識庫操作日誌（Log）

> 本檔僅可於末尾追加（Append-only），記錄每次 `ingest`、`query` 與 `lint` 作業。

## [2026-12-01] init | 初始化植物花卉 LLM Wiki 知識庫結構
- 新增：`AGENTS.md`、`wiki/index.md`、`wiki/log.md`
- 建立目錄：`raw/{papers,articles,notes,assets}`、`wiki/{sources,species,taxonomy,concepts,syntheses}`
- 備註：完成三層架構與通用相容 Markdown 規範設定，待納入首批原始文獻。

## [2026-12-01] ingest | Evolution and development of complex floral displays (Khojayori et al., 2024)
- 來源：`raw/papers/花基礎.pdf`
- 新增：1 篇來源摘要（`wiki/sources/Khojayori_2024_複雜花展示的演化與發育.md`）、1 篇專題綜論（`wiki/syntheses/複雜花展示的四大發育模組與演化機制.md`）、5 篇概念頁（`花部構造與ABCE模型.md`、`花序結構.md`、`花對稱性.md`、`花色與色素調控.md`、`植物繁殖性別系統.md`）、4 篇科別頁（`菊科.md`、`茄科.md`、`禾本科.md`、`毛茛科.md`）、9 篇物種頁（`阿拉伯芥.md`、`金魚草.md`、`矮牽牛.md`、`水稻.md`、`非洲菊.md`、`耬斗菜.md`、`白花蠅子草.md`、`溝酸漿.md`、`東方黑種草.md`）
- 更新：`wiki/index.md`
- 備註：建立全庫花部發育與分類演化理論骨幹；依嚴謹性原則，未於本文獻記載之科別（如金魚草、白花蠅子草、溝酸漿）、花期與花程式皆明確標註「來源未載」待後續文獻補齊。

## [2026-12-01] ingest | Does pollen form follow function? (Rosbakh et al., 2026)
- 來源：`raw/papers/花補充.pdf`
- 新增：1 篇來源摘要（`wiki/sources/Rosbakh_2026_花粉形態與功能適應.md`）、3 篇概念頁（`花粉形態與外壁構造.md`、`授粉媒介與傳粉生態.md`、`柱頭類型與花粉水合動力學.md`）
- 更新：`wiki/concepts/花部構造與ABCE模型.md`、`wiki/concepts/花對稱性.md`、`wiki/concepts/花色與色素調控.md`、`wiki/syntheses/複雜花展示的四大發育模組與演化機制.md`、`wiki/index.md`
- 備註：補齊微觀花粉形態、授粉模式與乾／濕柱頭水合動力學軸線；同時標記古典協調膨縮（Harmomegathy）假說未獲水分梯度支持，以及論文內 Table 2／Fig. 3d 與正文對濕柱頭「穿孔外壁」方向相反之數據矛盾。
