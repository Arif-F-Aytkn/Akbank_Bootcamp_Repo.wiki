# 📊 Veri ve Yöntem (Data & Methodology)

## Veri Seti
Bu çalışmada Kaggle üzerinden temin edilen **"Audit opinions of Turkish Public Companies"** veri seti kullanılmıştır. Veri seti, şirketlerin bilanço verilerinden türetilen çeşitli finansal oranları içerir.

> **Veri Kaynağı:** [Kaggle Dataset Linki](https://www.kaggle.com/datasets/agrafintech/financial-data-of-turkish-public-companies)

## ⚙️ Veri Ön İşleme (Preprocessing)

Modelin başarısını artırmak için aşağıdaki işlemler uygulanmıştır:

1.  **Kategorik Dönüşüm:** `Company Code` gibi değişkenler Label Encoding ile sayısal verilere dönüştürüldü.
2.  **Aykırı Değer (Outlier) Analizi:** Finansal verilerin doğası gereği yüksek varyans içerdiği görüldü. Veri kaybını önlemek adına aykırı değerler **baskılanmadı**, bunun yerine bu yapıya uygun modeller seçildi.
3.  **Korelasyon Analizi:** Hedef değişken (Z-Score) ile ilişkisi çok düşük (mutlak değeri < 0.01) olan değişkenler özellik setinden çıkarıldı.
4.  **Problem Tanımı:** Başlangıçta sınıflandırma olarak düşünülen problem, Z-Score'un sürekli bir sayısal değer olması nedeniyle **Regresyon** problemi olarak yeniden kurgulandı.