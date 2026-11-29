# 空拍小物件偵測與跨場景泛化
![VisDrone 官方驗證集小物件占比](assets/VisDrone_104.png)

把整張空拍影像縮到模型輸入尺寸後，遠處行人可能只剩幾個像素。本專題先量化資料中的小框比例，再比較提高輸入解析度、重疊切片、亮度增強、小物件加權抽樣對偵測與速度的影響。

## 已完成的資料分析
以原圖框面積 < 1,024 px² 定義小物件。官方 DET 驗證集 548 張圖共有 38,759 個有效框，小框 26,575 個（68.6%）。統計涵蓋所有驗證影像；Colab 的 smoke 與 study 預設使用子集。分母經過排除忽略區域、others、無效框、重複框及越界裁切等清理程序。此比例描述資料組成，模型準確率與速度待 GPU 實測。

- [十類物件的尺寸分布](results/validation_class_sizes.csv)
- [逐圖資料稽核](results/validation_audit.csv)
- [輸入資料雜湊與範例影像名稱](results/summary.json)
- [原尺寸人工標註疊圖](assets/ground_truth.jpg)（來源 VisDrone；綠框為小物件、橘框為其餘有效物件）

## 重現偵測實驗
在 Google Colab 上傳 [Small_Object_Generalization_Colab.ipynb](Small_Object_Generalization_Colab.ipynb)，選 GPU 並執行全部。首次需下載 train、val、test-dev 三包資料及模型。smoke 用 64/16/16 張原圖與 1 個 epoch 驗證流程。將 MODE 改為 study 並重跑即可比較五種設定。要重現上方整份驗證集統計，把 LIMIT 的第二個值設為 None，執行至資料稽核儲存格，查看 class_sizes.csv 的 val 列。

| 組別 | 與基準的差異 |
|---|---|
| baseline | 整圖 640 px、YOLOv8n |
| highres | 同權重，整圖 960 px 推論 |
| tiles | 同權重，640 px 切片、25% 重疊；框回原圖後進行逐類別 NMS |
| augmentation | 同一預訓練起點，額外使用 HSV 亮度擾動 |
| sampling | 同一預訓練起點，每輪維持相同張數，以每圖小框比例加權抽樣 |

## 如何讀取模型結果
validation.csv 比較五種設定，以 AP_small 優先、相同時取較快者。test_conditions.csv 比較基準與入選方案在原圖、自然較亮／暗、模擬低亮度、模擬失焦下的表現。自然亮暗分界取自驗證集，不代表日夜或城市標籤。計時含前處理、推論、後處理與切片合併，不含讀檔，需記錄 GPU 型號。採十類清理版 COCO 評估；忽略區內的預測可能計入誤報。解讀時請使用同流程基準。

## 成果展示
先看人工標註與小框數量，再看同一張圖的基準和切片預測。GPU 實驗後，可將 validation.csv、test_conditions.csv 與 accuracy_latency.png 加入 results/，選一個找回的小目標和一個跨片邊界誤報說明取捨。

資料和使用條件請參閱 [VisDrone 官方資料集](https://github.com/VisDrone/VisDrone-Dataset)。模型框架為 [Ultralytics](https://github.com/ultralytics/ultralytics)。
