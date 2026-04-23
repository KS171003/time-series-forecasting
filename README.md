# Time Series Forecasting Pipeline

## 👤 Roll Number
102303330

## 🔢 Personalized Parameters
- window_size = 13
- prediction_horizon = 1
- hidden_size = 14

## 🧠 Models Implemented
- MLP (Baseline)
- Custom RNN (from scratch)
- LSTM (PyTorch)
- Transformer (PyTorch)

## 📊 Datasets Used
1. Electricity Production Dataset
2. World Stock Prices Dataset

## ⚙️ Methodology

- Converted time-series into supervised format using sliding window
- Used chronological split (no shuffling)
- Trained models using MSE loss
- Evaluated using:
  - MSE
  - MAE
  - RMSE

## 🔬 Ablation Study
Tested with:
- Original window size = 13
- Half = 6
- Double = 26

## ⚠️ Failure Analysis

- Small window → loses long-term dependency
- Large window → overfitting risk
- RNN struggles with sudden spikes
- LSTM & Transformer perform better for long dependencies

## ▶️ How to Run

~~~bash
pip install -r requirements.txt
python main.py
~~~

![](1.png)
![](2.png)
![](3.png)
![](4.png)
![](5.png)
![](6.png)
![](7.png)