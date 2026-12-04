# 🛍️ K-Means Kümeleme Analizi ile Müşteri Segmentasyonu (RFM)

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-KMeans-orange.svg)
![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-150458.svg)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen.svg)

Bu proje, **Yüksek Lisans – Makine Öğrenmesi Algoritmaları** dersi kapsamında hazırlanmıştır. Gerçek bir çevrimiçi perakende veri seti üzerinde **RFM (Recency, Frequency, Monetary)** metrikleri hesaplanarak, denetimsiz makine öğrenmesi algoritmalarından **K-Means Kümeleme** ile müşteri segmentasyonu gerçekleştirilmiş ve her segment için veriye dayalı pazarlama politikaları geliştirilmiştir.

---

## 📌 Projenin Amacı

Geleneksel RFM puanlamasındaki manuel eşik değerleri yerine, verinin doğal dağılımını matematiksel uzaklık (Öklid mesafesi / L2 normu) üzerinden keşfeden **K-Means** algoritması kullanılarak müşterileri homojen gruplara ayırmak ve elde edilen segmentleri somut iş aksiyonlarına dönüştürmektir.

---

## 📊 Veri Seti ve Ön İşleme

* **Kaynak:** [UCI Machine Learning Repository – Online Retail Dataset](https://archive.ics.uci.edu/ml/machine-learning-databases/00352/Online%20Retail.xlsx) (İngiltere merkezli çevrimiçi perakende işlem kayıtları)
* **Ham Veri Boyutu:** ~550.000 satır, 4.300+ tekil müşteri
* **Veri Temizleme (~135.000 hatalı/eksik satır çıkarıldı):**
  * `CustomerID` değeri boş olan anonim kayıtlar silindi.
  * İptal/iade faturaları (`InvoiceNo` değeri `C` ile başlayanlar) filtrelendi.
  * `Quantity` ve `UnitPrice` değerleri `<= 0` olan hatalı kayıtlar çıkarıldı.
* **Özellik Çıkarımı (Feature Engineering):**
  * Her işlem satırı için `TotalPrice = Quantity * UnitPrice` hesaplandı.
  * Müşteri bazında **Recency** (son alışverişten bu yana geçen gün), **Frequency** (toplam eşsiz fatura sayısı) ve **Monetary** (toplam harcama tutarı) değerleri oluşturuldu.
* **Dönüşüm ve Ölçeklendirme:**
  * Ham RFM dağılımlarında yüksek düzeyde sağa çarpıklık (*right-skewness*) ve Pareto (80/20) etkisi gözlemlendi.
  * K-Means'in aykırı değer hassasiyetini azaltmak ve tüm metriklere eşit ağırlık vermek amacıyla **Logaritmik Dönüşüm** (`np.log(rfm + 1)`) ve **Standartlaştırma** (`StandardScaler`) uygulandı.

---

## 🧠 Modelleme ve Optimum Küme Sayısı (K)

Algoritma, küme içi hata kareleri toplamını (**SSE / WCSS**) minimize edecek şekilde eğitilmiştir:

$$J = \sum_{k=1}^{K} \sum_{x \in C_k} \|x - \mu_k\|^2$$

* **Optimum K Seçimi:** `K = 1..10` aralığında uygulanan **Dirsek Yöntemi (Elbow Method)** sonucunda kırılma noktası **K = 4** olarak belirlenmiştir.
* **Model Parametreleri:** `KMeans(n_clusters=4, random_state=42, n_init=10)`

![Dirsek Yöntemi](images/elbow_method.png)

---

## 📈 Model Sonuçları ve Müşteri Segmentleri

Toplam **4.338** müşteri 4 belirgin segmente ayrılmıştır:

| Küme | Segment Adı | Ort. Recency (Gün) | Ort. Frequency (Sipariş) | Ort. Monetary (Tutar) | Müşteri Sayısı | Oran (%) |
| :---: | :--- | :---: | :---: | :---: | :---: | :---: |
| **1** | 🏆 **Şampiyonlar** | 12.1 | 13.7 | 8.074,3 | 716 | %16,5 |
| **2** | 💙 **Sadık Müşteriler** | 71.1 | 4.1 | 1.802,8 | 1.173 | %27,0 |
| **0** | 🌱 **Yeni Müşteriler** | 18.1 | 2.1 | 551,8 | 837 | %19,3 |
| **3** | 💤 **Kaybedilenler / Uyuyanlar** | 182.5 | 1.3 | 343,5 | 1.612 | %37,2 |

### Görselleştirmeler

* **Müşteri Segmentleri Dağılımı (Recency vs. Monetary):** Kümelerin ölçeklenmiş uzaydaki ayrışımını gösterir.
* **Yılan Grafiği (Snake Plot):** Farklı birimlerdeki R, F ve M metriklerinin segment bazında genel ortalamadan sapmasını karşılaştırır.

![Yılan Grafiği](images/snake_plot.png)

---

## 🎯 Segment Bazlı Pazarlama Stratejileri

* **🏆 Şampiyonlar (%16,5):** VIP üyelik ve puan biriktirme gibi sadakat programlarıyla aidiyet artırılmalı; *"Arkadaşını Getir"* referans bonusları sunulmalıdır.
* **💙 Sadık Müşteriler (%27,0):** Tamamlayıcı ürün önerileriyle **çapraz satış (Cross-Selling)** ve kişiselleştirilmiş indirimlerle **üst segment teşviki (Up-Selling)** uygulanmalıdır.
* **🌱 Yeni Müşteriler (%19,3):** İlk alışveriş sonrası *"ikinci alışverişe %20 indirim"* kuponlarıyla alışkanlık kazandırılmalı ve ilk deneyim geri bildirimi toplanmalıdır.
* **💤 Kaybedilenler / Uyuyanlar (%37,2):** *"Seni özledik"* temalı süreli (FOMO etkili) reaktivasyon kampanyaları kurgulanmalı; ödüllü kısa anketlerle **kayıp analizi (Churn Analysis)** yapılmalıdır.

---

## 🛠️ Kullanılan Teknolojiler

* **Dil:** Python
* **Veri İşleme:** `pandas`, `numpy`
* **Makine Öğrenmesi:** `scikit-learn`
* **Görselleştirme:** `matplotlib`, `seaborn`
* **Ortam:** Google Colab
---
