# Hayvan Türleri Görüntü Sınıflandırma (Transfer Learning - MobileNetV2)

Bu depo, **Transfer Learning** yöntemi kullanılarak **hayvan türleri** üzerinde görüntü sınıflandırma gerçekleştirmek amacıyla **Google Colab** ortamında geliştirilen uygulama ödevini içerir.

## Kullanılan Teknolojiler ve Model
* **Geliştirme Ortamı:** Google Colab
* **Dil ve Kütüphaneler:** Python, TensorFlow / Keras, NumPy, Pillow, Matplotlib
* **Hazır Model:** `MobileNetV2` (`weights="imagenet"`, `include_top=False`)
* **Sınıflandırma Başlığı:** `GlobalAveragePooling2D`, `Dropout(0.2)`, `Dense(..., activation="softmax")`
* **Veri Artırma (Data Augmentation):** `RandomFlip("horizontal")`, `RandomRotation(0.1)`, `RandomZoom(0.1)`

## Veri Seti ve Sınıflar
* **Sınıflar:** `cat`, `dog`, `horse`
* **Ön İşleme ve Ayrım:**
  * Bozuk dosyalar temizlenip görseller standart RGB JPEG formatına dönüştürüldü ve `224x224` boyutuna getirildi.
  * Veri seti eğitim (`train`), doğrulama (`val`) ve modelin eğitimde hiç görmediği test (`test_unseen`) olarak ayrıldı.

## Çalışma Adımları
1. **Ortam ve Klasör Hazırlığı:** `raw_images`, `dataset_split` ve `test_unseen` klasörlerinin oluşturulması ve sabit `seed` ayarlanması.
2. **Veri Temizleme ve Bölme:** Görsellerin doğrulanması, `train` / `val` / `test_unseen` setlerine bölünmesi ve `tf.data.Dataset` pipeline'ının kurulması.
3. **Transfer Learning Eğitimi:** `MobileNetV2` taban katmanlarının dondurulması (`trainable=False`), üst sınıflandırma katmanlarının eğitilmesi ve doğrulama başarısı ile eğitim/doğrulama grafiklerinin alınması.
4. **Test Tahminleri:** `test_unseen` klasöründeki hiç görülmemiş örnekler üzerinde tahmin yapılması ve doğru/yanlış tahminlerin incelenmesi.

## Değerlendirme Soruları ve Cevaplar

### 1. Hangi problemi seçtiniz?
Hayvan türleri sınıflandırma problemini seçtim (`cat`, `dog`, `horse` sınıfları üzerinden görüntü sınıflandırma).

### 2. Hangi veri setini kullandınız?
`cat`, `dog` ve `horse` sınıflarına ait görsellerden oluşan, bozuk dosyaları temizlenmiş ve eğitim (`train`), doğrulama (`val`) ile görülmemiş test (`test_unseen`) olarak ayrılmış görüntü veri setini kullandım.

### 3. Hangi hazır modeli kullandınız?
ImageNet ağırlıklarıyla eğitilmiş **MobileNetV2** (`include_top=False`) taban modelini kullandım ve üzerine `GlobalAveragePooling2D`, `Dropout` ve `softmax` çıkış katmanlarını ekledim.

### 4. Neden bu modeli tercih ettiniz?
Hafif mimarisi sayesinde Google Colab'da hızlı eğitilmesi, az/orta ölçekli veri setlerinde Transfer Learning ile etkili özellik çıkarımı yapması ve yaygın kullanılan bir mimari olması nedeniyle MobileNetV2'yi tercih ettim.

### 5. Modelinizin elde ettiği başarı sonucu nedir?
* **Doğrulama Başarısı (Validation Accuracy):** `%[DOGRULUK_ORANINI_YAZ]`
* **Eğitim / Doğrulama Gözlemi:** `[GRAFIKLERDEN_GOZLEMLEDIGIN_OZETI_YAZ]`

### 6. Model hangi örneklerde hata yaptı?
* **Doğru Tahmin Örnekleri:** `[DOGRU_TAHMIN_ORNEKLERINI_YAZ]`
* **Yanlış Tahmin Örnekleri:** `[YANLIS_TAHMIN_ORNEKLERINI_VE_NEDENINI_YAZ]`

### 7. Sizce uygulama nasıl geliştirilebilir?
* Her sınıf için görsel sayısını artırarak genelleme başarımını güçlendirmek,
* Veri artırma (`data augmentation`) dönüşümlerini çeşitlendirmek,
* Üst katmanların bir kısmını açarak düşük öğrenme hızıyla **fine-tuning** uygulamak,
* Confusion matrix ve sınıf bazlı metriklerle hata analizini genişletmek.

## Teslim İçeriği
* Google Colab not defteri (`.ipynb` veya bağlantı)
* Veri seti açıklaması / kaynağı
* Eğitim sonuçlarını ve grafiklerini gösteren ekran görüntüsü
* En az 5 test tahmin sonucu (doğru ve yanlış örneklerle)
* Kısa sonuç ve değerlendirme
