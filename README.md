# ISIC2018-ROI-Segmentation-and-Feature-Extraction
Skin lesion ROI segmentation and feature extraction on ISIC 2018 dataset.
# ISIC2018-ROI-Segmentation-and-Feature-Extractions

Bu depo, **ISIC 2018 Deri Lezyonu Veri Seti** üzerinde gerçekleştirilen **ROI (ilgi alanı) segmentasyonu ve öznitelik çıkarımı** işlemlerini içeren uçtan uca bir görüntü işleme hattını barındırmaktadır.  
Bu çalışma, Yüksek Lisans seviyesinde verilen **Görüntü İşleme** dersi için hazırlanmış bir final projesidir.

---

## 📌 Projenin Amacı

Bu projenin temel amaçları:

- Deri lezyonu görüntülerinden **lezyon bölgesinin (ROI)** otomatik olarak segmentasyonu
- Her görüntü için **tek ve anlamlı bir ROI** elde edilmesi
- Sadece ROI bölgesi üzerinden:
  - İstatistiksel
  - Şekil tabanlı
  - Doku (texture) tabanlı  
  özniteliklerin çıkarılması
- Tüm özniteliklerin **CSV dosyası** olarak kaydedilmesi

---

## 🧠 Kullanılan Yöntem (İşlem Hattı)

Proje aşağıdaki adımlardan oluşmaktadır:

---

### 1️⃣ RGB → Grayscale Dönüşümü

- Tüm görüntüler gri seviyeye dönüştürülmüştür.
- Örnek görüntüler için RGB ve grayscale halleri yan yana görselleştirilmiştir.

---

### 2️⃣ Ön İşleme (Pre-processing)

#### 2.1 Dinamik Kırpma (Dynamic Cropping)

- Lezyon bölgesi korunacak şekilde gereksiz arka plan bölgeleri kırpılmıştır.
- Crop öncesi ve sonrası histogramlar karşılaştırılarak:
  - Ön plan / arka plan ayrımının daha belirgin hale geldiği gösterilmiştir.

#### 2.2 Kontrast Analizi

- Histogramlar incelendiğinde görüntülerin zaten **çift tepe (dark–bright)** yapısına sahip olduğu gözlemlenmiştir.
- Bu nedenle ek bir kontrast iyileştirme (histogram equalization / stretching) uygulanmamıştır.

#### 2.3 Gürültü Azaltma

- Lezyon sınırlarını korumak amacıyla **Median filtre** uygulanmıştır.

---

### 3️⃣ Thresholding ile Segmentasyon

- Üç farklı eşikleme yöntemi karşılaştırılmıştır:
  - Otsu
  - Li
  - Yen
- 9 örnek görüntü üzerinde yapılan görsel karşılaştırmalar sonucunda:
  - **Otsu yöntemi** nihai segmentasyon yöntemi olarak seçilmiştir.

---

### 4️⃣ Post-processing

#### 4.1 Morfolojik İşlemler

- Binary maskeler üzerinde **closing** işlemi uygulanarak:
  - Boşluklar doldurulmuş
  - Maske bütünlüğü artırılmıştır.

#### 4.2 Connected Component Labeling (CCL)

- Bağlantılı bileşenler etiketlenmiştir.
- Her görüntüdeki bileşen sayısı analiz edilmiştir.
- **En büyük alana sahip bileşen**, lezyon ROI olarak seçilmiştir.

#### 4.3 ROI Maskesi ile Görüntü İzolasyonu (Mask × Grayscale)

- Seçilen ROI maskesi, grayscale görüntü ile çarpılmıştır.
- Böylece:
  - Arka plan pikselleri elimine edilmiş
  - Sadece lezyon bölgesine ait yoğunluk bilgisi korunmuştur.

---

## 📊 Öznitelik (Feature) Çıkarımı

Tüm öznitelikler **sadece ROI bölgesi üzerinden** çıkarılmıştır.

### 5.1 First-Order (İstatistiksel) Özellikler

- Mean, Std, Variance
- Min, Max, Median
- Skewness, Kurtosis
- Entropy, Energy

### 5.2 Şekil (Shape) Özellikleri

- Area, Perimeter
- Circularity / Compactness
- Eccentricity
- Solidity, Extent
- Major axis, Minor axis, Aspect ratio
- Convex area, Equivalent diameter

### 5.3 GLCM (Doku) Özellikleri

- Contrast
- Dissimilarity
- Homogeneity
- Energy
- Correlation
- ASM

---

## 📁 Çıktılar

- Tüm görüntüler için çıkarılan öznitelikler:
  - Satır: Görüntü
  - Sütun: Özellikler
- Sonuçlar **CSV dosyası** olarak kaydedilmiştir.

---

## 🏫 Not

Bu proje, akademik amaçlı olarak hazırlanmıştır ve sınıflandırma aşaması içermemektedir.  
Odak noktası, **segmentasyon doğruluğu ve öznitelik çıkarım kalitesidir**.

---
