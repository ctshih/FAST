# *-Branches.txt

`*-Branches.txt` 為 FAST tracing 後所輸出的「**branch 級別（segment-level）的結構描述檔**」，  
用來記錄神經元中**每一段 branch 的拓樸關係、幾何量測與上下游連結資訊**。

與 `Branchinfo.txt` 不同的是：
- `*-Branches.txt`：以「**單一 branch 段落**」為單位，保留完整結構描述
- `Branchinfo.txt`：以「**表格化統計**」為主，適合大量分析與比較

---

## 1. 檔案整體結構

`*-Branches.txt` 由**多個段落（block）**組成，每一個段落對應一條 branch。  
段落之間通常以空行分隔。

每個段落的內容包含：
- branch 的識別資訊
- 與上游、下游 branch 的拓樸關係
- 幾何量測（長度、端點距離）
- 分岔資訊（若存在）

---

## 2. Branch 基本資訊

每個 branch 段落開頭通常包含以下欄位：

- `ID`  
  此 branch 的唯一識別編號。

- `Parent ID`  
  上游 branch 的 ID。  
  用於建立整棵神經元的樹狀拓樸結構。  
  若為最上游（起始）branch，Parent ID 通常為 0。

注意事項：  
建立 branch 關係時，**請以 Parent ID 為主要依據**。

---

## 3. Central Point（CP）資訊

- `CP#`  
  此 branch 所包含的 central point 數量。

Central point 為 FAST tracing 過程中建立的骨架取樣點，  
branch 的幾何形狀與長度即由這些 CP 所決定。

---

## 4. 幾何量測（Geometry Measurements）

每個 branch 通常會提供以下量測數值，且同時給出兩種尺度：

- `(V)`：voxel 尺度  
  假設 voxel 為 1 × 1 × 1

- `(R)`：真實空間尺度  
  考慮實際 voxel size（例如 Z 方向不等於 X、Y）

常見欄位包括：

- `Length (V)` / `Length (R)`  
  branch 沿骨架的累積長度。

- `End-to-End (V)` / `End-to-End (R)`  
  branch 起點到終點的直線距離。

使用建議：  
- 進行物理或生物意義的比較時，請使用 `(R)`  
- `(V)` 適合用於演算法或內部一致性檢查

---

## 5. 分岔資訊（Branching）

若該 branch 為分岔點（branch point），段落中會出現：

- `BP = N`  
  代表此 branch 向下游分出 N 條 branch。

在 `BP` 之後，通常會列出：
- 每一條下游 branch 的起始座標
- 或對應的 branch ID（依版本而異）

此資訊可用於：
- 建立完整的分支拓樸樹
- 辨識主要幹枝與側枝結構

---

## 6. 座標順序注意事項

在 `*-Branches.txt` 中，座標以：

(z, y, x)


的順序列出。

注意：  
此順序**可能與 SWC 或 AmiraMesh 中的 (x, y, z) 不同**，  
在進行資料轉換或視覺化時請特別留意。

---

## 7. 與其他輸出檔的關係

- 與 `SWC`  
  - SWC 提供完整骨架節點關係
  - `*-Branches.txt` 提供 branch 層級的分段描述

- 與 `LineSegments.am`  
  - LineSegments 描述每條 branch 包含哪些 central points
  - `*-Branches.txt` 提供對應的幾何與拓樸資訊

- 與 `Branchinfo.txt`  
  - `*-Branches.txt` 為「結構描述」
  - `Branchinfo.txt` 為「彙總與統計」

---

## 8. 使用建議

- 若需要重建神經元的**完整分支拓樸**，請使用 `*-Branches.txt`
- 若僅進行數量或長度統計，請使用 `Branchinfo.txt`
- 進行程式分析時，建議先解析 Parent ID，再建立樹狀結構

---

## 9. 常見注意事項

- `*-Branches.txt` 為純文字檔，適合直接由 Python / R / MATLAB 讀取
- 若 branch 數量異常偏多，通常代表輸入影像雜訊過高
- 建議在 FAST 前回到 ImageSegmentation 調整參數以改善結果
