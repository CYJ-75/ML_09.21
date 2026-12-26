# ML_09.21
# 降維方法與參數敏感度實驗（PCA / t-SNE / UMAP）

透過企鵝資料集與手寫數字資料集，觀察特徵未標準化、UMAP 鄰居數調整，以及移除類別上色後對降維視覺化的影響[cite: 11]。

## 檔案結構
* `2026-09-21-412422347.docx`：課堂實驗紀錄與結果截圖[cite: 11]

## 實驗內容與觀察
* **PCA 不標準化實驗（Penguins in 2D）**：將 `pca.fit_transform(X_scaled)` 改為 `X`，尺度較大的特徵主導主成分，使 Adelie 與 Chinstrap 重疊度偏高[cite: 11]
* **UMAP 鄰居數實驗（Handwritten digits）**：將 `umap.UMAP(n_components=2, random_state=42)` 改為 `umap.UMAP(n_neighbors=5, random_state=42)`，局部群聚更細碎，部分數字出現零散小簇[cite: 11]
* **無類別上色對照（PCA / t-SNE / UMAP）**：移除 `hue`（`y.astype(str)`）後，t-SNE 與 UMAP 仍可看出分群輪廓，但無法直接對應 0–9 類別標籤，PCA 則呈現較連續的點雲分布[cite: 11]
