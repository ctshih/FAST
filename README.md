# FAST
3D 神經元影像 Tracing 與 SWC 產生工具

## 1. 程式目的
FAST 用於對 3D AmiraMesh 影像進行神經元 tracing，建立骨架與分支拓樸，並輸出 SWC 與多種分析檔案。

通常會在使用 ImageSegmentation 將原始影像分割成主要區塊後，對單一區塊進行 tracing。也可以直接對原始影像進行，但是只會 trace 其中一個區塊，至於會 trace 哪一個，視 `Tracing_Mode` 參數之設定而定。

## 2. 執行環境與必要檔案
- 可執行檔：FAST_RV_W64.exe
- 設定檔：*.in
- 輸入影像：AmiraMesh

注意事項：
- .in 檔內 YES / NO 必須全大寫
- 所有輸出檔皆產生於 .in 所在資料夾底下，`<原始影像檔主檔名>-Results` 的資料夾中。

## 3. .in 設定檔說明
### 3.1 輸入影像設定

`Image_File_Path` 原始影像所在路徑
`Image_File_Name` 原始影像檔名
`Intensity_Threshold` Tracing 前，先刪除亮度低於此值的畫素。注意：設太高可能會把影像切斷

```
Image_File_Path = path/to/image/
Image_File_Name = image.am
Intensity_Threshold = 20
```

### 3.2 Tracing 模式
`Tracing_Mode = MAX`
可選值：`MAX`（只 trace 最大的區塊）、`INPUT`（輸入起點座標，trace 該座標所在的區塊）、`ALL`（逐一 trace 所有區塊，但此選項尚無法使用）

### 3.3 Tracing 起點設定
`Starting_Mode` 可以是 `VERTEX`（程式自動選取，此為預設值）；`INPUT`（從指定座標 (`Starting_X`, `Starting_Y`, `Starting_Z`) 為 Tracing 起點）
```
Starting_Mode = INPUT
Starting_X = 0
Starting_Y = 0
Starting_Z = 0
```

### 3.4 輸出設定

`LineSegments_Width`、`LineSegments_Smooth`、`Landmarks_Size` 都是給 Avizo 的視覺化設定。

各種 `Output_xxxxx_Field` 會輸出獨立的 am 檔，Boundary、Source、Center Field 分別是各點到「最近的邊界」、「Tracing 起點」、「最近的骨架中心點」的距離。這些都是比較佔空間的 voxel 檔案，如無分析需要可以關掉不輸出。

```
Output_SWC = YES
Output_Branch_Results = YES
Output_Branch_Results_Into_One_File = YES
Output_Boundary_Field = NO
Output_Source_Field = NO
Output_Center_Field = NO
LineSegments_Width = 2
LineSegments_Smooth = 3
Landmarks_Size = 5
```

## 4. 執行方式
單一檔案：
1. 準備 .in
2. 將 .in 拖曳至 FAST_RV_W64.exe
3. 至 .in 所在資料夾檢查輸出

批次處理：
使用 .bat 腳本呼叫多個 .in 檔

## 5. 主要輸出檔案
- SWC：標準神經元骨架格式，使用真實空間座標
- LineSegments.am：骨架線段資料
- Landmarks.am：SP / BP / EP 節點
- Branches.txt：每一段 branch 的詳細資訊
- Branchinfo.txt：全神經元統計與各 branch 彙總

## 6. 輔助 Field（皆以 *.am 檔輸出）
- Boundary Field：到最近背景的距離
- Source Field：距起點的累積距離
- Center Field：到最近骨架中心的距離

## 7. 視覺化建議（Avizo）
- 建議使用 .hx script 載入 LineSegments 與 Landmarks
- 確保所有資料套用相同 transform
- 避免使用中文路徑或檔名

## 8. 常見問題
- Tracing 結果過於複雜：輸入影像雜訊過多
- 找不到輸出檔案：檢查 .in 所在資料夾
- 起點設定無效：確認 Starting_Mode 與座標設定
