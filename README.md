<img src="imgs/propeller.jpg">

+ 投影片: https://github.com/rwepa/propeller_design/blob/main/ai_aeronautical_engineering.pdf

+ ai_01_apc_method.py 程式碼: https://github.com/rwepa/propeller_design/blob/main/ai_01_apc_method.py

+ ai_02_aeronautical_engineering.py 程式碼: https://github.com/rwepa/propeller_design/blob/main/ai_02_aeronautical_engineering.py

+ ai_03_gold_price.py 程式碼: https://github.com/rwepa/propeller_design/blob/main/ai_03_gold_price.py

# 主題: AI與飛機工程應用
日期: 2023.12.28

# 大綱

## 1. 資料分析暨視覺化的心法【ai_01_apc_method.py】

1.1 RWEPA 簡介

1.2 資料分析架構暨APC方法

1.3 資料分析暨視覺化工具

1.4 資料分析與視覺化應用

## 2.AI與螺旋槳性能最佳化應用【ai_02_aeronautical_engineering.py】

2.1 螺旋槳資料集簡介

2.2 螺旋槳資料集下載

2.3 安裝模組

2.4 載入模組

2.5 匯入螺旋槳資料集

2.6 計算 solidity

2.7 資料視覺化

2.8 Solidity 遺漏值, 使用 KNN 填補法

| 變數 | 中文名稱 | 建模用途 |
|---|---|---|
| PropName | 螺旋槳名稱 | 識別、分組驗證 |
| Family | 螺旋槳品牌 | 分類特徵 |
| B | 葉片數量 | 輸入變數 |
| D | 螺旋槳直徑 | 輸入變數 |
| P | 螺距 | 輸入變數 |
| J | 進距比 | 輸入變數 |
| N | 旋轉速度 RPM | 輸入變數 |
| Solidity | 葉片疏密比 | 衍生特徵 |
| CT | 推力係數 | 預測目標 |
| CP | 功率係數 | 預測目標 |
| eta | 螺旋槳效率 | 預測目標 |

## 3. AI與黃金價格深度學習預測應用(LSTM) 【ai_03_gold_price.py】

3.1 CRISP-DM 六大步驟

3.2 黃金價格深度學習預測應用(LSTM)

3.3 台灣股市,ETF下載

## 4. 結論

# 建置環境

Windows 11 專業版 + Anaconda3-2023.09版本 + Spyder IDE 5.4.3

# 安裝模組

| 模組 | 功能 |
| --- | --- |
| missingno | 遺漏值視覺化 |
| yfinance | Yahoo 財金網站下載資料 |
| tensorflow | Tensorflow 深度學習 |

+ pip install missingno

+ pip install yfinance

+ pip install tensorflow

# 主題: 數據科學應用實務
日期: 2024.11.20((遠距)

# 主題: AI與航太製造應用
日期: 2025.11.19

# 大綱

## 1. 資料分析暨視覺化的心法

[https://github.com/rwepa/propeller_design/blob/main/ai_aeronautical_engineering.pdf]

1.1 RWEPA 簡介

1.2 資料分析架構暨APC方法

1.3 資料分析暨視覺化工具

1.4 資料分析與視覺化應用

## 2.AI與螺旋槳性能最佳化應用

[https://github.com/rwepa/propeller_design/blob/main/ai_aeronautical_engineering.ipynb]

2.1 螺旋槳資料集簡介

2.2 螺旋槳資料集下載

2.3 安裝模組

2.4 載入模組

2.5 匯入螺旋槳資料集

2.6 計算 solidity

2.7 資料視覺化

2.8 Solidity 遺漏值, 使用 KNN 填補法

## 3.遷移學習 (Transfer learning) 

[https://github.com/rwepa/propeller_design/blob/main/ai_transfer_learning.ipynb]

[https://github.com/rwepa/propeller_design/blob/main/tf2_image_retraining_revised.ipynb]

## 4. 結論
