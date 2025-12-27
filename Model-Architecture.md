# 🧠 Model Mimarisi (Model Architecture)

Bu projede ana model olarak **Random Forest Regressor** tercih edilmiştir.

## Neden Random Forest?
* **Outlier Direnci:** Ağaç tabanlı bir model olduğu için, finansal verilerdeki ani sapmalara (outliers) karşı daha dirençlidir.
* **Lineer Olmayan İlişkiler:** Finansal rasyolar arasındaki karmaşık ve doğrusal olmayan ilişkileri yakalayabilir.
* **Overfitting Kontrolü:** Tek bir karar ağacı yerine birden fazla ağacın ortalamasını alarak aşırı öğrenme riskini azaltır.

## 🔧 Hiperparametre Optimizasyonu
En iyi model performansını elde etmek için **GridSearchCV** kullanılmıştır. Belirlenen en iyi parametreler şunlardır:

```python
best_params = {
    'n_estimators': 100,      # Ağaç sayısı
    'max_depth': 20,          # Maksimum derinlik
    'min_samples_split': 2,   # Bölünme için gereken minimum örnek
    'max_features': 1.0       # Özelliklerin tamamı
}