# 利用 RNA-seq 資料庫分析 CDH1（E-cadherin）表達量與大腸直腸癌進展之間的相關性

**碩士論文研究介紹｜Tunghai University, Department of Life Science｜2026**

> 本專案是碩士論文的研究介紹與成果展示，內容包括研究背景、研究問題、資料來源、樣本整理、統計方法、主要結果、討論、限制與論文圖表。**本專案不包含 Python 程式碼**；研究中使用的原始程式碼另存於作者的其他 GitHub 專案。

## 論文資訊

| 項目 | 內容 |
|---|---|
| 中文題目 | 利用 RNA-sequence 資料庫分析 CDH1（E-cadherin）表達量與大腸直腸癌進展之間的相關性 |
| English title | Using RNA-Sequence Database to Analyze the Correlation Between CDH1 (E-Cadherin) Expression and the Progression of Colorectal Cancer |
| 作者 | Yu-Ling Hsiao（蕭郁苓） |
| 學校／系所 | Tunghai University, Department of Life Science |
| 指導教授 | Ren-Shiang Chen, Ph.D. |
| 完成時間 | July 2026 |
| 研究資料 | TCGA-COAD public bulk RNA-seq data |

## 研究摘要

本研究以 CDH1（E-cadherin）為核心，探討其 mRNA 表達量是否隨大腸直腸癌臨床病程下降，以及 CDH1 與 EMT 相關基因、細胞黏附與遷移相關基因、囊泡運輸分子及癌幹細胞標記之間的表達相關性。研究使用 The Cancer Genome Atlas（TCGA）之 TCGA-COAD 公開 bulk RNA-seq 資料，經樣本整理後納入 439 份腫瘤樣本及 41 份正常樣本，並依 AJCC 第七版原則整理臨床分期。

研究分析 10 個基因：CDH1、CDH2、SNAI1、TWIST1、ZEB1、PIK3CA、PTK2、RAB5A、RAB11A 與 POU5F1。統計方法包括 Mann–Whitney U test、Kruskal–Wallis test、Dunn's post-hoc test、Spearman's rank correlation 及 principal component analysis（PCA），並以 Benjamini–Hochberg 方法進行 false discovery rate（FDR）校正。

結果顯示，CDH1 在正常與腫瘤樣本間未達統計顯著差異，且在納入分析的腫瘤分期之間未呈現顯著表達量變化。10 個基因中，只有 PTK2 在不同腫瘤分期的整體比較經 FDR 校正後達顯著；Dunn 事後比較顯示 Stage IIA 與 Stage IV 之間有顯著差異。分期內相關分析顯示 CDH1 與 PTK2、PIK3CA、RAB5A、RAB11A 等基因的關係會隨分期改變；PCA 則呈現基因間不同的整體變異方向，PC1 與 PC2 分別解釋 37.6% 及 22.5% 的變異。

本研究指出，僅以 CDH1 mRNA 表達量作為大腸直腸癌臨床分期或預後的單一指標並不充分。研究結果支持進一步探討細胞黏附、FAK 訊號及囊泡運輸與 E-cadherin 動態調節之間的關係，但相關性分析本身不能證明分子調控或因果機制。

## 研究問題

1. E-cadherin（CDH1）mRNA 表達量是否隨大腸直腸癌病程呈現傳統 EMT 理論所預期的下降？
2. CDH1 與大腸直腸癌病程相關基因之間，是否存在隨臨床分期改變的表達相關性？

## 研究設計概覽

- **資料集：** TCGA-COAD，公開 bulk RNA-seq，GDC Data Release 45.0。
- **納入樣本：** 439 份腫瘤樣本、41 份正常樣本。
- **表達量：** TCGA 官方提供之 TPM；箱型圖使用 log2(TPM + 1) 轉換。
- **基因數：** 10 個，涵蓋 EMT、PI3K/AKT/mTOR 相關訊號、FAK、RAB 囊泡運輸及 OCT4。
- **統計：** Mann–Whitney U、Kruskal–Wallis、Dunn、Spearman、PCA 與 BH-FDR。

## 主要結果

| 分析 | 主要發現 |
|---|---|
| 正常 vs 腫瘤 | CDH1、CDH2、PIK3CA、RAB11A 未達顯著差異；SNAI1、TWIST1、PTK2、ZEB1、POU5F1、RAB5A 達顯著差異。 |
| 不同腫瘤分期 | 僅 PTK2 的 Kruskal–Wallis test 經 FDR 校正後達顯著（H = 15.0189，FDR = 0.0466）。 |
| Dunn 事後比較 | PTK2 的 Stage IIA vs Stage IV 達顯著（FDR = 0.0061）。 |
| CDH1 相關性 | CDH1 與 EMT 相關因子的關係不符合單純、持續負相關的二元 EMT 預期；與 PTK2 及 RAB 家族的關係隨分期變動。 |
| PCA | PC1 解釋 37.6% 變異，PC2 解釋 22.5%；樣本未形成明顯分期群聚。 |

## 專案導覽

- [研究背景與動機](docs/01-background-and-rationale.md)
- [研究目的與基因面板](docs/02-aims-and-gene-panel.md)
- [資料來源與樣本整理](docs/03-data-and-sample-selection.md)
- [統計方法](docs/04-statistical-methods.md)
- [研究結果](docs/05-results.md)
- [討論與研究意涵](docs/06-discussion.md)
- [研究限制與解讀界線](docs/07-limitations.md)
- [名詞表](docs/08-glossary.md)
- [圖表索引](docs/09-figures-and-tables.md)
- [參考文獻](docs/10-references.md)

## 圖表預覽

### 正常組相關係數熱圖

![Normal tissue Spearman correlation heatmap](figures/fig02_normal_spearman_heatmap.png)

### 不同分期的 CDH1 相關性

| Stage I | Stage IIA |
|---|---|
| ![Stage I heatmap](figures/fig06_stage_I_heatmap.png) | ![Stage IIA heatmap](figures/fig07_stage_IIA_heatmap.png) |

| Stage IIIB | Stage IIIC |
|---|---|
| ![Stage IIIB heatmap](figures/fig08_stage_IIIB_heatmap.png) | ![Stage IIIC heatmap](figures/fig09_stage_IIIC_heatmap.png) |

### PCA

![PCA biplot](figures/fig11_pca_biplot.png)

完整圖表與來源頁碼請見[圖表索引](docs/09-figures-and-tables.md)。論文 Figure 1 的 BioRender 示意圖未放入本專案；在確認其公開再散布授權前，僅以文字說明相關機制。

## 研究範圍與解讀提醒

1. 本研究使用 TCGA-COAD，故結果應以該資料集的腫瘤樣本為範圍，不宜直接擴大解讀為所有大腸直腸癌亞部位或所有族群。
2. 研究使用 primary tumor 樣本；Stage IV 代表已有遠端轉移診斷的病患其原發腫瘤樣本，不是遠端轉移病灶的 RNA-seq 樣本。
3. RNA-seq mRNA 表達量不能直接代表 E-cadherin 蛋白量、膜上定位、蛋白活性或實際細胞功能。
4. Spearman 相關與 PCA 描述共同變動模式，不能證明直接交互作用、上游／下游關係或因果機制。
5. 部分分期樣本數偏少，因此 Stage 0、IIB、IIC、IIIA 未納入主要分期比較或分期相關分析。

## 關於程式碼

本 repository 的本專案目錄只提供論文介紹、研究方法、結果、圖表及參考文獻，不包含程式碼。研究時實際使用的 Python 程式碼另存於作者的其他 GitHub repository；請由作者 GitHub 個人頁面尋找對應專案。

## 資料與引用

本專案的敘述與圖表整理自作者 2026 年東海大學生命科學系碩士論文。若引用研究結果，請優先引用完整學位論文，並同步參考本專案列出的原始文獻。論文內文使用的圖表編號與本專案圖檔名稱相互對應。
