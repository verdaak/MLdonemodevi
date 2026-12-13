# BMM4111 — Makine Öğrenmesi Dönem Ödevi
**Tek Veri Kümesi, Üç Problem: Sınıflandırma, Regresyon ve Kümeleme**

Bu depo, Balıkesir Üniversitesi Bilgisayar Mühendisliği Bölümü **BMM4111 — Makine Öğrenmesi** dönem ödevi kapsamında **UCI Bike Sharing (`hour.csv`)** veri kümesi üzerinde uçtan uca geliştirilen makine öğrenmesi iş akışını içerir.

## Veri Kümesi ve Kaynak
- **Adı:** Bike Sharing Dataset (`hour.csv`, 17.379 satır × 17 sütun)
- **Kaynak:** Fanaee-T, Hadi & Gama, Joao (2013), UCI Machine Learning Repository  
  https://archive.ics.uci.edu/dataset/275/bike+sharing+dataset
- **Görevler:**
  - **Sınıflandırma:** `weathersit` (`1: Açık`, `2: Sisli/Bulutlu`, `3: Yağışlı/Kötü Hava` — nadir `4` sınıfı bölme öncesi `3` ile birleştirilmiştir).
  - **Regresyon:** `cnt` (saatlik toplam bisiklet kiralama sayısı).
  - **Kümeleme:** Hedefler dışarıda bırakılarak K-Means ($k=2$ Silhouette en yüksek ve $k=4$ alan yorumu karşılaştırması) ile zaman-hava rejimlerinin keşfi.
- **Ortak Özellik Seti (`X`):** `instant`, `dteday`, `casual`, `registered`, `cnt` ve `weathersit` çıkarıldıktan sonra kalan 11 özellik (`season`, `yr`, `mnth`, `hr`, `holiday`, `weekday`, `workingday`, `temp`, `atemp`, `hum`, `windspeed`).

## Depo Yapısı
- `BMM4111_Bike_Sharing_Odev.ipynb`: Google Colab ve Jupyter uyumlu, tüm deneyleri ve grafikleri yeniden üreten ana çalışma defteri.
- `data/hour.csv` ve `data/Readme.txt`: UCI Bike Sharing veri kümesi dosyaları (defter yerelde yoksa UCI'dan otomatik indirir).
- `figures/`: Defter tarafından üretilen karmaşıklık matrisi, gerçek-tahmin, dirsek/silhouette ve PCA küme grafikleri.
- `requirements.txt`: Gerekli Python paketleri.

## Çalıştırma Adımları

### Seçenek 1: Google Colab
1. `BMM4111_Bike_Sharing_Odev.ipynb` dosyasını Google Colab'da açın (GitHub üzerinden *Open in Colab* veya dosya yükleme ile).
2. `Çalışma Zamanı → Tümünü Çalıştır` (Run All) seçeneğini çalıştırın. Veri kümesi yerelde bulunmazsa UCI bağlantısından otomatik indirilir.

### Seçenek 2: Yerel Ortam
```bash
pip install -r requirements.txt
jupyter notebook BMM4111_Bike_Sharing_Odev.ipynb
```

## Yeniden Üretilebilirlik ve Sızıntı Önlemleri
- Tüm bölme, çapraz doğrulama, model eğitimi ve kümeleme adımlarında `RANDOM_STATE = 42` kullanılmıştır.
- `SimpleImputer`, `StandardScaler` ve `OneHotEncoder` adımları `sklearn.pipeline.Pipeline` + `ColumnTransformer` içine alınarak **yalnızca eğitim kümesinden** öğrenilmiştir (`fit`).
- Sızıntı kaynağı olan `casual` ve `registered` sütunları her görevde özellik setinden çıkarılmıştır.
