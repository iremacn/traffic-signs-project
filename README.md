# Giriş

Traffic Signs Preprocessed veri seti ile Sigmoid, Tanh, ReLU, LeakyReLU, ELU, Swish aktivasyon fonksiyonları kullanılarak bir model eğitildi.
Learning rates için 1e-3, 1e-2, 1e-1 değerler denendi.
Momentum ve Adam optimizer fonksiyonları denendi.
10 epoch sayısı ile eğitimler ve testler yapıldı.

Toplamda 360 adet döngü sonucunda en iyi model belirlendi.

# Metrikler

Classification Report:

              precision    recall  f1-score   support

           0     1.0000    1.0000    1.0000        60
           1     0.9944    0.9806    0.9874       720
           2     0.9614    0.9960    0.9784       750
           3     0.9540    0.9689    0.9614       450
           4     0.9893    0.9833    0.9863       660
           5     0.9759    0.9651    0.9705       630
           6     0.9524    0.9333    0.9428       150
           7     0.9877    0.8956    0.9394       450
           8     0.8974    0.9911    0.9419       450
           9     0.9736    0.9979    0.9856       480
          10     0.9970    0.9909    0.9939       660
          11     0.9835    0.9952    0.9893       420
          12     1.0000    0.9362    0.9671       690
          13     0.9903    0.9944    0.9924       720
          14     1.0000    1.0000    1.0000       270
          15     0.9676    0.9952    0.9812       210
          16     0.9934    1.0000    0.9967       150
          17     1.0000    1.0000    1.0000       360
          18     1.0000    0.8641    0.9271       390
          19     0.5045    0.9333    0.6550        60
...
    accuracy                         0.9561     12630
   macro avg     0.9317    0.9141    0.9124     12630
weighted avg     0.9601    0.9561    0.9548     12630

Bu projede trafik işaretlerinin sınıflandırılması amacıyla derin öğrenme tabanlı bir evrişimsel sinir ağı (CNN) modeli tasarlanmış ve eğitim/test işlemleri gerçekleştirilmiştir. Kullanılan traffic-signs-preprocessed veri seti 86.989 eğitim, 4.410 doğrulama ve 12.630 test örneğinden oluşmaktadır. Modelin özellik çıkarımı için çok katmanlı Conv2D + Batch Normalization + ReLU + MaxPooling blokları, sınıflandırma için ise tam bağlı katmanlar (fully connected) kullanılmıştır.

Eğitim sürecinin sonunda model, test seti üzerinde:

Doğruluk (Accuracy): %95.61

Precision, Recall, F1-score: Genel olarak %95’in üzerinde, bazı sınıflarda %99’a kadar ulaşmaktadır.

Elde edilen sonuçlar, modelin trafik işaretlerini yüksek doğrulukla ayırt edebildiğini göstermektedir. Ancak sınıf dağılımındaki dengesizlikler nedeniyle düşük örnek sayısına sahip bazı sınıflarda (örneğin sınıf 19) performansın düştüğü gözlemlenmiştir. Bu sınıflarda precision değerinin düşük kalması, modelin benzer sınıflarla karıştırma eğiliminde olduğunu göstermektedir.

Genel olarak:

Yüksek örnek sayısına sahip sınıflar → çok başarılı sonuçlar (%97–100 arası F1).

Az örnekli sınıflar → daha düşük sonuçlar (özellikle %65 civarı F1).

Veri artırma (data augmentation) teknikleri veya sınıf dengesi sağlanarak bu farklar azaltılabilir.

Bu çalışma sonucunda, geliştirilen modelin trafik işaretlerinin otomatik olarak tanınması için pratikte kullanılabilir düzeyde yüksek doğruluk sağladığı, fakat düşük örnekli sınıflarda ek iyileştirmelere ihtiyaç duyduğu söylenebilir.


# Sonuç ve Gelecek Çalışmalar

Bu proje ile birlikte trafik işaretlerinin sınıflandırılmasında derin öğrenme yöntemlerinin ne kadar güçlü sonuçlar ortaya koyabildiğini deneyimleme fırsatı buldum. İlerleyen süreçte bu çalışmayı daha ileriye taşıyarak gerçek zamanlı trafik işareti tanıma sistemi geliştirmeyi hedefliyorum. Böyle bir sistem, araç kameralarından gelen görüntüleri anlık olarak işleyebilir ve sürücülere uyarılar verebilir.

Projeyi daha kaliteli hale getirmek için:

Gerçek zamanlı veri işleme: Kamera veya sensörlerden gelen verilerin anlık olarak işlenmesi.
Donanım entegrasyonu: Raspberry Pi veya gömülü sistemlerde çalıştırılarak otonom araç uygulamalarına doğru bir adım atmak.
Veri artırma ve çeşitlendirme: Daha geniş ve farklı koşullarda toplanan veri setleri ile modelin dayanıklılığını artırmak.

Ayrıca, bu proje sayesinde derin öğrenmenin bilgisayarlı görü (computer vision) alanındaki gücünü deneyimledim. Kariyer yolumda bilgisayarlı görü ve yapay zeka uygulamalarına odaklanarak, özellikle akıllı ulaşım sistemleri alanında katkı sunmayı hayal ediyorum.

# Linkler

https://www.kaggle.com/code/eneserenseven/notebookb513f712a0/notebook
https://www.kaggle.com/code/iremacinan/notebook0b53253caa