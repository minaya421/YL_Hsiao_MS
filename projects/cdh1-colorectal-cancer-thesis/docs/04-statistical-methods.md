# 統計方法與分析設計

## 1. 軟體與資料處理

論文記載使用 Python 3.13.7 處理 TSV 轉檔、資料清理、統計運算及圖表繪製；程式撰寫由人工及 LLM（Gemini Pro）輔助。主要套件包括：

- pandas、NumPy：TSV 轉檔、資料提取與整理。
- SciPy：統計檢定及相關係數計算。
- statsmodels：多重假設檢定的 FDR 校正。
- scikit-learn：PCA 及資料標準化。
- matplotlib、seaborn：箱型圖、相關係數熱圖及 PCA biplot。

## 2. 表達量轉換

跨樣本比較使用 TCGA 官方提供的 TPM 數值。用於箱型圖的表達量採用：

\[
\log_2(\mathrm{TPM}+1)
\]

## 3. 為何使用無母數統計

論文指出腫瘤樣本表達量呈現非常態分布並具有極端值，因此採用無母數統計方法。所有統計皆為雙尾檢定。

## 4. 正常與腫瘤樣本比較：Mann–Whitney U test

用於比較個別基因在正常樣本與腫瘤樣本之間是否有表達量差異。結果以 p-value 及 BH-FDR 校正後的數值呈現。

## 5. 不同腫瘤分期比較：Kruskal–Wallis test

用於判斷個別基因在不同腫瘤臨床分期之間是否存在群體層級的表達量差異。此分析排除 Stage 0、IIB、IIC、IIIA 等樣本數不足的分期。

## 6. 事後比較：Dunn's post-hoc test

對於整體分期比較顯示差異的基因，進一步確認哪些分期組合之間有差異。論文對 PTK2 進行 Dunn 事後比較，並在 Stage IIA 與 Stage IV 之間觀察到 FDR 校正後的顯著差異。

## 7. 分期內基因相關性：Spearman's rank correlation

用於分析各分期內十個基因表達量的相關係數。為避免過度詮釋微弱相關，論文主要討論符合以下兩項條件的結果：

- 相關強度：\(\rho \geq 0.3\) 或 \(\rho \leq -0.3\)。
- 統計顯著性：FDR < 0.05。

主要討論 Normal、Stage I、Stage IIA、Stage IIIB、Stage IIIC 與 Stage IV。

## 8. 多重比較校正：Benjamini–Hochberg FDR

為控制多重假設檢定的偽陽性比率，對計算後的 p-value 使用 Benjamini–Hochberg 方法校正。論文以 FDR < 0.05 作為統計顯著性標準，並使用星號標示：

| 標記 | FDR 門檻 |
|---|---|
| * | FDR < 0.05 |
| ** | FDR < 0.01 |
| *** | FDR < 0.001 |

## 9. 主成分分析：PCA

PCA 用於呈現全部腫瘤樣本在十個基因表達變異上的整體分布，以及各基因對主成分的載荷（loading）。論文以 biplot 觀察樣本分布和基因載荷方向；PC1 與 PC2 分別解釋 37.6% 與 22.5% 的變異。

**本章依據：** 碩士論文第 2.2 節及第 3 章分析方法說明（PDF 第 26–28、34–40 頁；印刷頁 23–36）。
