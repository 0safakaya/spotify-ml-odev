# BMM4111 Makine Öğrenmesi – Dönem Ödevi

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/0safakaya/spotify-ml-odev/blob/main/spotify_ml_odev.ipynb)

Balıkesir Üniversitesi, Bilgisayar Mühendisliği

**AD-SOYAD:** Safa Kaya  
**ÖĞRENCİ NUMARASI:** 202313709073

Bu çalışmada tek bir veri kümesi üzerinde, yalnızca hedef değişken değiştirilerek üç farklı makine öğrenmesi problemi çözülmüştür.

| Görev | Hedef | En iyi model | Test sonucu |
|---|---|---|---|
| Sınıflandırma | `explicit` (şarkı müstehcen mi?) | Random Forest | F1 = 0,508 (baseline: 0) |
| Regresyon | `popularity` (0–100) | Random Forest | RMSE = 14,96 (baseline: 19,54), R² = 0,413 |
| Kümeleme | – (gözetimsiz) | K-Means, k = 7 | Silhouette = 0,197 |

## Veri Kaynağı

- **Veri kümesi:** Spotify Tracks Dataset
- **Kaynak:** Kaggle – https://www.kaggle.com/datasets/maharshipandya/-spotify-tracks-dataset
- **Boyut:** 114.000 şarkı, 21 sütun (114 müzik türü × 1000 şarkı)
- Veri bu depoda `dataset.csv.zip` olarak bulunur. Defter veriyi doğrudan bu depodan okur.

## Depo İçeriği

| Dosya | Açıklama |
|---|---|
| `spotify_ml_odev.ipynb` | Tüm kodlar (yorumlu Google Colab defteri) |
| `dataset.csv.zip` | Veri kümesi |
| `README.md` | Bu dosya |

## Çalıştırma Adımları

### Google Colab ile çalıştırma
1. Yukarıdaki **Open in Colab** butonuna tıklayın.
2. Menüden **Çalışma zamanı → Tümünü çalıştır** (Runtime → Run all) seçin.
3. Veri GitHub'dan otomatik indirilir; ek bir dosya yüklemeye gerek yoktur.

> Not: Random Forest ve yapay sinir ağı modellerinin çapraz doğrulaması nedeniyle tüm defterin çalışması Colab'da yaklaşık 30–60 dakika sürebilir.

### Yerel bilgisayarda
```bash
git clone https://github.com/0safakaya/spotify-ml-odev.git
cd spotify-ml-odev
pip install pandas numpy scikit-learn matplotlib jupyter
jupyter notebook spotify_ml_odev.ipynb
```

## Tekrarlanabilirlik ve Veri Sızıntısı Önlemleri

- Tüm rastgele işlemlerde `SEED = 42` kullanılmıştır (bölme, çapraz doğrulama, Random Forest, MLP, K-Means).
- Tekrar eden şarkılar (aynı `track_id` ve aynı sanatçı + şarkı adı + süre) bölmeden önce silinmiştir.
- Eksik değer doldurma, ölçekleme ve One-Hot Encoding bir scikit-learn `Pipeline` içindedir; parametreler yalnızca eğitim verisinden öğrenilir.
- Model seçimi yalnızca eğitim kümesinde 5 katlı çapraz doğrulama ile yapılmış, test kümesi yalnızca son değerlendirmede kullanılmıştır.

## Kullanılan Kütüphaneler

Python 3, pandas, NumPy, scikit-learn, Matplotlib
