## Branchinfo.txt

`Branchinfo.txt` 為 FAST tracing 後所產生的「**整體神經元結構與分支統計檔**」，內容同時包含：
1. 影像與 voxel 尺度資訊
2. 全神經元層級的拓樸與幾何統計
3. 每一條 branch 的詳細量測結果

此檔案是進行**定量分析、跨神經元比較、或後續統計處理**時最重要的輸出之一。

---

### 1. 檔頭資訊（Header）

檔案開頭通常包含：
- 產生日期與時間
- 使用程式（FAST）
- 神經元或資料名稱

此部分主要用於追蹤資料來源與分析版本。

---

### 2. 影像與座標資訊

此區段描述輸入影像的基本性質，例如：
- `Bounding box` 範圍
- `Voxel size`（X, Y, Z 方向的實際尺寸）
- `Intensity threshold` 設定
- `Branch size threshold` 設定，至少要有幾畫素才列入 branch

注意事項：
- Branchinfo.txt 同時提供 **voxel 座標（V）** 與 **真實空間尺度（R）** 的量測結果
- 在 Z 方向 voxel size 不等於 X、Y（例如常見為 3.875）的資料中，R 尺度才具有物理意義

---

### 3. 全神經元統計（Global Statistics）

此區段提供整體神經元的拓樸與幾何摘要，例如：
- `Total branch #`：branch 總數
- `Max branch level`：最深的分支層級
- `Total branch point #`（BP，分叉點）
- `Total end point #`（EP，末端點）
- `Total loop point #`（LP，迴路點。一般神經為樹狀結構不會有迴路，但可能因影像解析度不足而發生）

幾何量測通常同時提供兩種版本：
- `(V)`：以 voxel 為單位計算（假設 voxel 為 1×1×1）
- `(R)`：考慮實際 voxel size 的真實尺度結果

這些數值可用於不同神經元之間的整體比較。

---

### 4. 每條 Branch 的詳細列表（Branch Table）

在檔案後半部，會列出每一條 branch 的詳細資訊。  
每一列對應一條 branch，常見欄位包括：

- Branch ID  
  每條 branch 的唯一識別編號

- Parent ID  
  上游 branch 的 ID  
  用於建立整棵神經元的樹狀拓樸  
  最上游（起始）branch 的 Parent ID 通常為 0

- Level  
  此 branch 所在的分支層級（距離起點的拓樸深度）

- CP number  
  該 branch 所包含的 central point 數量

- Length (V) / Length (R)  
  branch 的累積長度  
  V 為 voxel 尺度，R 為真實尺度

- End-to-End (V) / End-to-End (R)  
  branch 起點到終點的直線距離  
  可用於判斷 branch 彎曲程度

- Volume (V) / Volume (R)  
  該 branch 所對應的體積估計值

- Type  
  branch 類型，常見包括：
  - BP：branch point
  - EP：end point
  - LP：loop point（若存在）

---

### 5. 使用建議

- 若只需要神經元骨架拓樸，請使用 SWC
- 若需要進行**定量分析或統計比較**，請以 Branchinfo.txt 為主要依據
- 進行跨樣本比較時，建議使用 `(R)` 欄位，以避免 voxel 尺度差異造成偏差
- 建立 branch 關係時，請以 `Parent ID` 欄位為準

