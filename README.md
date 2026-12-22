# El Çizimlerinden Parkinson Hastalığının Ayırt Edilmesi

Parkinson hastaları ve sağlıklı bireylerin spiral ve dalga çizimlerinin **görüntü işleme ölçümleri**
ve **önceden eğitilmiş bir derin öğrenme modeli (ResNet18)** ile analizi. Tüm değerlendirmeler
**kişiye göre** yapıldı: bir kişinin çizimleri ya eğitimde ya testte.

📄 **Rapor:** [rapor.pdf](rapor.pdf)

## Öne çıkan sonuçlar
- **Veri sızıntısı:** Veri setinin hazır eğitim/test ayrımında 28 kişi kodunun 25'i iki tarafta da
  bulunuyor. Model kişinin el yazısını tanıyarak doğru tahmin yapabildiği için başarı şişebiliyor
  (dalga çizimlerinde ResNet18 AUROC'u 0,947'den 0,870'e düştü).
- **Ayırt eden şey çizimin geometrisi:** Spiralde halka aralıklarının, dalgada tepe yüksekliklerinin
  düzensizliği grupları ayırıyor. Çizgi kalınlığı, parlaklığı ve pürüzlülüğünde belirgin fark yok.
- **Kişi düzeyinde sonuçlar (28 kişi, %95 bootstrap aralıkları):**
  - İki yorumlanabilir ölçüm: 20/28 doğru, AUROC 0,851 (0,69–0,97)
  - ResNet18 gömmesi: 24/28 doğru, AUROC 0,928 (0,81–1,00)
  - Fark yönü ResNet18 lehine, ancak kesin değil (fark için %95 aralık −0,07 ile 0,25).
- **Model nereye bakıyor?** Sınıf aktivasyon haritaları, kararın çizimin kendisine (birbirine dolanan
  spiral halkaları, titrek dalga bölümleri) dayandığını gösteriyor.
- **Sınırlılıklar:** Küçük örneklem, kişi kimliklerindeki belirsizlik (kaynak çalışma 55 kişi bildiriyor,
  dosya adlarından 28 kod çıkıyor) ve hasta ile kontrol gruplarının farklı ortamlardan toplanmış olması.

## İçerik
- `parkinson_cizim_analizi.ipynb`: Tüm analiz, adım adım açıklamalı ve çıktılarıyla.
  1. Veriyi tanıma ve veri kontrolü (kopyalar, kişi kimlikleri, sızıntı)
  2. Görüntü ön işleme ve özellik çıkarma
  3. Yorumlanabilir model ve kişiye göre değerlendirme
  4. Transfer öğrenme (ResNet18)
  5. Sınıf aktivasyon haritaları
  6. Bootstrap ile belirsizlik
- `rapor.pdf`: Yöntem, sonuçlar, tartışma ve sınırlılıklar.

## Veri
[Parkinson's Drawings](https://www.kaggle.com/datasets/kmader/parkinsons-drawings) (Kaggle),
Zham ve ark. (2017), *Frontiers in Neurology* 8:435 çalışmasına dayanır.
Veri not defterinin içinden `kagglehub` ile otomatik olarak indiriliyor.

## Çalıştırma
Not defteri Google Colab'da hazırlandı. Colab'da açıp **Run All** ile baştan sona çalıştırılabilir.
Kullanılan kütüphaneler: NumPy, pandas, scikit-image, SciPy, scikit-learn, PyTorch, torchvision.

## İlgili proje
Aynı hastalığa gen düzeyinde bakan önceki projem:
[Ağ tabanlı Parkinson geni önceliklendirme](https://github.com/FGulseKocakaplan/parkinson-network-gene-prioritization)

## Yazar
Fatma Gülse Kocakaplan, Bilgisayar Mühendisliği
