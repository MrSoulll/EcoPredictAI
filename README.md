# EcoPredictAI

### English

## About the Project

EcoPredictAI is a machine learning project I developed to predict NOx emissions using real industrial gas turbine data. My goal was to understand regression algorithms, analyze sensor data and compare the performance of different machine learning models.

## Technologies Used

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Dataset

The dataset contains 36,733 gas turbine measurements collected between 2011 and 2015. Nine sensor variables were used to predict NOx emissions.

[UCI Machine Learning Repository - Dataset](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set)

## Project Steps

- Data exploration and visualization
- Data preprocessing
- Linear Regression and Random Forest training
- Model validation and testing
- Error analysis
- Prediction with new sensor values

## Model Results

Random Forest was selected based on the validation results.

| Metric | Test Result |
|---|---:|
| MAE | 10.622 |
| MSE | 147.7081 |
| RMSE | 12.1535 |
| R² | -0.3204 |

The model showed limited performance on unseen test data. In future improvements, I plan to experiment with different algorithms, optimize model parameters and use more recent sensor data.

---

### Türkçe

## Proje Hakkında

EcoPredictAI, gaz türbinlerinden elde edilen gerçek endüstriyel verileri kullanarak NOx emisyonunu tahmin etmek amacıyla geliştirdiğim bir makine öğrenmesi projesidir. Bu projede regresyon algoritmalarını öğrenmeyi, sensör verilerini analiz etmeyi ve farklı modellerin tahmin performanslarını karşılaştırmayı amaçladım.

## Kullanılan Teknolojiler

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Google Colab

## Veri Seti

Veri seti, 2011-2015 yılları arasında toplanan 36.733 gaz türbini ölçümünden oluşmaktadır. NOx emisyonunu tahmin etmek için 9 farklı sensör değişkeni kullanılmıştır.

[UCI Machine Learning Repository - Veri Seti](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set)

## Proje Aşamaları

- Veri keşfi ve görselleştirme
- Veri ön işleme
- Linear Regression ve Random Forest model eğitimi
- Model doğrulama ve test
- Hata analizi
- Yeni sensör değerleriyle tahmin

## Model Sonuçları

Doğrulama sonuçlarına göre Random Forest modeli seçilmiştir.

| Metrik | Test Sonucu |
|---|---:|
| MAE | 10.622 |
| MSE | 147.7081 |
| RMSE | 12.1535 |
| R² | -0.3204 |

Modelin daha önce görmediği test verilerindeki tahmin performansının geliştirilmesi gerekmektedir. İlerleyen süreçte farklı algoritmalar denemeyi, model parametrelerini iyileştirmeyi ve daha güncel sensör verileri kullanmayı planlıyorum.

---

**Developer / Geliştirici**

Eren Soyer | Ermelia
