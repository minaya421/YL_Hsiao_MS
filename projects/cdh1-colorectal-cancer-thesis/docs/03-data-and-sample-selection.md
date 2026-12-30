# 資料來源與樣本整理

## 1. 資料來源

本研究使用 The Cancer Genome Atlas（TCGA）公開 bulk RNA-seq 資料，樣本皆屬於 **TCGA-COAD** 專案，並透過 Genomic Data Commons（GDC）Data Portal 取得。論文記載重新下載的資料版本對應 **GDC Data Release 45.0**，下載日期為 2026 年 5 月 18 日及 5 月 27 日。

### GDC 篩選條件（腫瘤樣本）

| 欄位 | 設定 |
|---|---|
| Program | TCGA |
| Project | TCGA-COAD |
| Experimental Strategy | RNA-Seq |
| Data Category | transcriptome profiling |
| Data type | Gene expression quantification |
| Data format | TSV |
| Workflow type | STAR-count |
| Platform | illumina |
| Access | open |
| Tissue Type | tumor |
| Tumor descriptor | primary |

正常樣本採相同條件，但 Tissue Type 改為 normal，且不勾選 Tumor descriptor。研究使用 TCGA 官方提供的 TPM（Transcripts Per Million）數值進行跨樣本比較。

## 2. 樣本數整理流程

論文記載的整理流程如下：

| 階段 | 樣本數／處理 |
|---|---|
| 初次取得 | 共 518 份：腫瘤 477 份、正常 41 份。 |
| 初步去重 | 腫瘤樣本先刪除 39 份重複個案，留下 438 份。 |
| 分期一致化 | 依 AJCC 第七版原則重新分類；因資訊不足而無法重新分類的 12 份樣本刪除。 |
| Stage IV 合併 | Stage IVA、Stage IVB 及已確診 Stage IV 但無法細分者合併為 Stage IV，共 65 份。 |
| 重複個案再檢視 | 再次檢視前述 39 份重複個案，其中 13 份確認可納入。 |
| 最終腫瘤樣本 | 439 份。 |
| 最終正常樣本 | 41 份。 |

## 3. 最終臨床分期樣本數

| 分期 | 樣本數 |
|---|---:|
| Stage 0 | 1 |
| Stage I | 76 |
| Stage IIA | 163 |
| Stage IIB | 1 |
| Stage IIC | 2 |
| Stage IIIA | 10 |
| Stage IIIB | 89 |
| Stage IIIC | 32 |
| Stage IV | 65 |
| **合計** | **439** |

正常樣本 41 份作為對照組，不依腫瘤分期分類。

## 4. 主要分析所使用的分期

因 Stage 0（n=1）、Stage IIB（n=1）、Stage IIC（n=2）及 Stage IIIA（n=10）樣本數較少，論文在主要箱型圖討論及分期相關分析中，聚焦於 Normal、Stage I、Stage IIA、Stage IIIB、Stage IIIC 及 Stage IV。Kruskal–Wallis 的腫瘤分期比較亦排除上述樣本數不足的分期。

## 5. 樣本來源對解讀的影響

所有腫瘤樣本皆為 primary tumor。即使 Stage IV 病患已被診斷有遠端轉移，本研究分析的仍是其原發腫瘤樣本，不能將 Stage IV 的表達模式描述為遠端轉移病灶本身的分子特徵。

## 6. 資料範圍

TCGA-COAD 是本研究實際使用的資料集名稱。故本專案應明確描述為 TCGA-COAD cohort analysis，不應將結果無條件擴大為所有 CRC 病患、直腸癌或臨床族群的結論。

**本章依據：** 碩士論文第 2.1 節及附表一（PDF 第 24–26 頁、54 頁；印刷頁 21–23、51）。
