# 研究結果

## 1. 正常樣本的相關性模式

正常樣本（n=41）的相關係數分析大致符合傳統 EMT 理論：CDH1 與 CDH2、SNAI1、TWIST1、ZEB1 呈顯著負相關；CDH2 與 EMT 轉錄因子呈正相關。正常樣本中 PTK2 與 PIK3CA 的相關係數為 0.79（FDR < 0.001），RAB5A 與 RAB11A 亦呈正相關。

![Normal tissue Spearman heatmap](../figures/fig02_normal_spearman_heatmap.png)

## 2. 正常與腫瘤樣本比較

Mann–Whitney U test 的結果如下（中位數與檢定統計量依論文表二列示）：

| Gene | Median_Normal | Median_Tumor | P-value | FDR | 結果 |
|---|---:|---:|---:|---:|---|
| SNAI1 | 3.111 | 11.269 | <0.001 | <0.001 | *** |
| TWIST1 | 0.977 | 3.412 | <0.001 | <0.001 | *** |
| PTK2 | 18.231 | 27.550 | <0.001 | <0.001 | *** |
| ZEB1 | 8.304 | 4.148 | <0.001 | <0.001 | *** |
| POU5F1 | 1.721 | 2.668 | <0.001 | 0.001 | ** |
| RAB5A | 39.188 | 44.149 | 0.004 | 0.007 | ** |
| CDH2 | 0.599 | 0.466 | 0.070 | 0.100 | ns |
| CDH1 | 334.414 | 312.491 | 0.117 | 0.146 | ns |
| PIK3CA | 3.094 | 3.250 | 0.704 | 0.782 | ns |
| RAB11A | 100.366 | 100.941 | 0.985 | 0.985 | ns |

其中 CDH1 正常組與腫瘤組差異未達顯著（FDR = 0.146）。這是本研究的重要觀察之一：CDH1 mRNA 並未在此 cohort 的腫瘤樣本中呈現顯著的整體下降。

## 3. 腫瘤樣本內不同分期的表達差異

Kruskal–Wallis test 結果：

| Gene | H-statistic | P-value | FDR | 顯著性 |
|---|---:|---:|---:|---|
| CDH1 | 0.5862 | 0.9646 | 0.9646 | ns |
| PTK2 | 15.0189 | 0.0047 | 0.0466 | * |
| PIK3CA | 7.4034 | 0.1160 | 0.1934 | ns |
| CDH2 | 11.0838 | 0.0256 | 0.1189 | ns |
| SNAI1 | 10.2991 | 0.0357 | 0.1189 | ns |
| TWIST1 | 6.6227 | 0.1572 | 0.2246 | ns |
| ZEB1 | 7.8468 | 0.0974 | 0.1934 | ns |
| RAB11A | 6.2257 | 0.1829 | 0.2286 | ns |
| RAB5A | 1.5323 | 0.8209 | 0.9121 | ns |
| POU5F1 | 7.8698 | 0.0965 | 0.1934 | ns |

10 個基因中，只有 PTK2 在 FDR 校正後達到顯著。CDH1 的 H-statistic 為 0.5862，FDR 為 0.9646，未見顯著的分期差異。

## 4. PTK2 事後比較

Dunn's post-hoc test 顯示，PTK2 只有 **Stage IIA 與 Stage IV** 的比較在 FDR 校正後達顯著（FDR = 0.0061）。由於部分中間分期樣本數較少，無法據此精確判定 PTK2 從哪個階段開始改變。

## 5. 各基因表達量分布

### EMT 相關標記

- **CDH1：** 正常樣本與腫瘤樣本的表達量中位數均約在 8–9（log2(TPM+1)）範圍，未呈現整體明顯下降；部分樣本仍可見較低表達。
- **CDH2：** 整體表達量低，部分中晚期分期呈現微幅上升及較高值樣本。
- **SNAI1、TWIST1：** 腫瘤樣本表達量高於正常樣本；但在腫瘤分期之間並未經 FDR 校正後呈現顯著差異。
- **ZEB1：** 正常樣本表達量高於腫瘤樣本的趨勢與 SNAI1、TWIST1 不同；Stage IIIB 至 IIIC 可見表達分布變化。

![EMT boxplots A and B](../figures/fig03_emt_boxplots_A_B.png)

![EMT boxplots C and D](../figures/fig03_emt_boxplots_C_D.png)

![EMT boxplot E](../figures/fig03_emt_boxplots_E.png)

### 腫瘤細胞生長與遷移相關基因

- **PIK3CA：** 正常與腫瘤樣本的中位數相近，各分期未呈現經 FDR 校正後的顯著差異。
- **PTK2：** 腫瘤樣本表達量高於正常樣本，且是本研究十個基因中唯一在分期整體比較中達 FDR 顯著的基因。
- **POU5F1：** 腫瘤樣本高於正常樣本，但分期內未見顯著整體差異。

![Growth and migration gene boxplots](../figures/fig04_growth_migration_boxplots.png)

### 囊泡運輸分子

- **RAB5A：** 正常與腫瘤樣本比較達顯著差異，但在腫瘤不同分期的 Kruskal–Wallis test 中未達顯著。
- **RAB11A：** 正常與腫瘤比較及不同腫瘤分期比較均未達顯著。

![RAB family boxplots](../figures/fig05_rab_boxplots.png)

## 6. 分期內 Spearman 相關性

以下整理與 CDH1 相關、且符合論文主要討論門檻（|ρ| ≥ 0.3 且 FDR < 0.05）的代表性結果。數值為 Spearman's ρ。

| 分期 | CDH1 相關基因 | ρ | FDR 顯著性 |
|---|---|---:|---|
| Stage I | PTK2 | 0.484 | *** |
| Stage I | PIK3CA | 0.633 | *** |
| Stage I | ZEB1 | 0.469 | *** |
| Stage I | RAB11A | 0.312 | * |
| Stage I | RAB5A | 0.570 | *** |
| Stage IIA | PTK2 | 0.455 | *** |
| Stage IIA | PIK3CA | 0.350 | *** |
| Stage IIA | ZEB1 | 0.320 | *** |
| Stage IIA | RAB5A | 0.416 | *** |
| Stage IIA | POU5F1 | 0.391 | *** |
| Stage IIIB | PTK2 | 0.697 | *** |
| Stage IIIB | PIK3CA | 0.578 | *** |
| Stage IIIB | ZEB1 | 0.402 | *** |
| Stage IIIB | RAB11A | 0.414 | *** |
| Stage IIIB | RAB5A | 0.614 | *** |
| Stage IIIB | POU5F1 | 0.352 | ** |
| Stage IIIC | PTK2 | 0.554 | ** |
| Stage IIIC | RAB11A | 0.619 | ** |
| Stage IV | RAB11A | 0.357 | * |
| Stage IV | RAB5A | 0.491 | *** |

Stage IIA 中 CDH1 與 RAB11A 的相關係數為 0.233（FDR < 0.01），但低於研究設定的 |ρ| ≥ 0.3 討論門檻，因此未列入上表。

### Stage I

CDH1 與 PTK2、PIK3CA、ZEB1、RAB5A、RAB11A 呈顯著正相關；其中 CDH1–PIK3CA 的相關性最高（ρ = 0.633）。CDH1 與 SNAI1、TWIST1、CDH2 未見符合討論門檻的顯著相關。

![Stage I correlation heatmap](../figures/fig06_stage_I_heatmap.png)

### Stage IIA

CDH1 與 PTK2、PIK3CA、ZEB1、RAB5A 及 POU5F1 呈中等正相關。與 Stage I 相比，CDH1–PIK3CA 的相關係數下降；CDH1–RAB11A 為 ρ = 0.233，未達本研究設定的相關強度門檻。

![Stage IIA correlation heatmap](../figures/fig07_stage_IIA_heatmap.png)

### Stage IIIB

CDH1 與 PTK2 的相關係數為 0.697，與 RAB5A 為 0.614，與 PIK3CA 為 0.578。POU5F1 在此分期與 CDH1、PTK2 及 RAB5A 出現符合討論門檻的正相關。

![Stage IIIB correlation heatmap](../figures/fig08_stage_IIIB_heatmap.png)

### Stage IIIC

CDH1 只有與 PTK2（ρ = 0.554）及 RAB11A（ρ = 0.619）呈現符合討論門檻的顯著正相關。RAB 家族彼此的相關性在此分期不再顯著。

![Stage IIIC correlation heatmap](../figures/fig09_stage_IIIC_heatmap.png)

### Stage IV

CDH1 再次與 RAB 家族呈正相關：CDH1–RAB11A 的 ρ = 0.357，CDH1–RAB5A 的 ρ = 0.491。CDH1 與本研究的 EMT 相關基因未呈現顯著相關。

![Stage IV correlation heatmap](../figures/fig10_stage_IV_heatmap.png)

## 7. PCA

PCA biplot 中，PC1 解釋 37.6% 變異，PC2 解釋 22.5% 變異，兩者合計 60.1%。腫瘤樣本未呈現明顯的分期富集或群聚。十個基因在 PC1 的載荷方向皆為正；PC2 則將 EMT 相關基因與 CDH1、PIK3CA、PTK2、RAB5A、RAB11A、POU5F1 等基因呈現不同方向的載荷分布。CDH1 與 RAB11A 的載荷夾角最小，顯示兩者在整體變異模式中較為接近。

![PCA biplot](../figures/fig11_pca_biplot.png)

## 8. 本章小結

本研究的結果不支持以 CDH1 mRNA 單獨代表腫瘤分期變化。PTK2 是唯一在整體分期檢定中達 FDR 顯著的基因，而 CDH1 與多個基因的關聯具有分期差異。這些結果將研究焦點從單一標記的升降，延伸至細胞黏附、訊號傳遞及囊泡運輸之間可能存在的共同變異模式。

**本章依據：** 碩士論文第 3 章、表二至表五及圖二至圖十一（PDF 第 28–40 頁、55–73 頁；印刷頁 25–36、52–69）。
