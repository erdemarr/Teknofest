# B Kısmı: Görüntü İşleme Temelleri ve Yöntem Analizi

---

## B1. Temel Görüntü İşleme Kavramları

1. **Piksel (Pixel):**
   Dijital bir görüntüyü oluşturan, kendi başına bölünemeyen en küçük renk veya parlaklık birimidir. Izgara (matris) yapısındaki bir görüntünün her bir hücresi bir piksele karşılık gelir ve koordinatlarıyla (satır, sütun) adreslenir.
   - _Örnek:_ Siyah-beyaz (8-bit gri tonlamalı) bir görüntüde $(120, 340)$ koordinatındaki pikselin `0` değerini alması o noktanın tam siyah, `255` değerini alması ise tam beyaz olduğunu gösterir.

2. **Çözünürlük (Resolution):**
   Bir görüntünün yatay ve dikey eksenlerde barındırdığı toplam piksel sayısıdır ($\text{Genişlik} \times \text{Yükseklik}$). Çözünürlük arttıkça görüntüdeki detay seviyesi yükselir ancak işlenmesi gereken veri miktarı da aynı oranda büyür.
   - _Örnek:_ $1920 \times 1080$ (Full HD) çözünürlüğe sahip bir kamera karesinde toplam $2.073.600$ adet piksel bulunur; 15 metre uzaktaki küçük bir balon bu çözünürlükte düşük çözünürlüklü ($640 \times 480$) bir kareye kıyasla daha fazla pikselle temsil edilir.

3. **FPS (Frames Per Second - Saniyedeki Kare Sayısı):**
   Kameranın bir saniye içerisinde yakaladığı veya görüntü işleme algoritmasının bir saniyede analiz edebildiği ardışık fotoğraf karesi sayısıdır. Hareketli hedeflerin takibinde akıcılığı ve sistemin tepki süresini belirleyen temel hız ölçütüdür.
   - _Örnek:_ 60 FPS hızında çalışan bir kamera, saniyede 60 farklı kare üreterek hızlı hareket eden bir F-16 maketinin parkurdaki konum değişimini 15 FPS'lik bir kameraya göre çok daha sık örnekler.

4. **RGB ve HSV Renk Uzayları:**
   Renkleri sayısal olarak temsil etmek için kullanılan farklı matematiksel modellerdir. **RGB (Red, Green, Blue)**, her rengi kırmızı, yeşil ve mavi ışık bileşenlerinin karışımıyla ifade ederken; **HSV (Hue, Saturation, Value)** rengi insan algısına daha yakın şekilde renk özü (Hue), doygunluk (Saturation) ve parlaklık/değer (Value) bileşenlerine ayırır.
   - _Örnek:_ Ortam ışığı değiştiğinde RGB uzayında kırmızı bir balonun üç kanal değeri de birden değişirken, HSV uzayında renk bilgisi yalnızca `Hue` kanalında tutulduğu için ışık değişimlerinden daha az etkilenen bir renk filtresi yazılabilir.

5. **Hareket Bulanıklığı (Motion Blur):**
   Kameranın pozlama süresi (shutter speed) boyunca hedefin veya kameranın hızlı hareket etmesi sonucu, nesneye ait piksellerin görüntü sensörü üzerinde birden fazla noktaya yayılmasıyla oluşan iz/bulanıklık etkisidir. Kenar keskinliğini bozarak nesne tespitini zorlaştırır.
   - _Örnek:_ Hava savunma kulesi hedefe kilitlenmek için yatay eksende çok hızlı döndüğünde, kamera karesindeki sabit hedefler bile yatay çizgiler halinde uzamış ve bulanık görünür.

6. **Nesne Tespiti (Object Detection):**
   Bir görüntü veya video karesi içerisindeki belirli sınıflara ait nesnelerin (balon, İHA, helikopter vb.) hem varlığını belirleme (sınıflandırma) hem de görüntü üzerindeki konumlarını bulma (konumlandırma) işlemidir.
   - _Örnek:_ Kameradan gelen bir karede "düşman Savaş Uçağı" ve altındaki "kırmızı balon" nesnelerinin birbirinden ayrılarak ekrandaki yerlerinin belirlenmesi bir nesne tespiti görevidir.

7. **Sınırlayıcı Kutu (Bounding Box):**
   Nesne tespiti algoritmalarının bulduğu hedefin konumunu ve boyutunu belirtmek için nesnenin etrafına çizdiği en küçük dikdörtgen çerçevedir. Genellikle sol üst ve sağ alt köşe koordinatları $(x_{\min}, y_{\min}, x_{\max}, y_{\max})$ veya merkez koordinatı ile genişlik-yükseklik $(x_c, y_c, w, h)$ formatında ifade edilir.
   - _Örnek:_ Algoritmanın tespit ettiği kırmızı balonun etrafına çizilen $(310, 200, 360, 250)$ koordinatlı kutu, hedef balonun merkezinin $(335, 225)$ piksel noktasında olduğunu bildirir.

8. **IoU (Intersection over Union - Kesişim Bölü Birleşim):**
   Nesne tespitinde modelin tahmin ettiği sınırlayıcı kutu ile gerçek hedef kutusunun (ground truth) ne kadar örtüştüğünü ölçen $0$ ile $1$ arasındaki doğruluk metriğidir. İki kutunun kesişim alanının birleşim alanına bölünmesiyle hesaplanır.
   - _Örnek:_ Modelin çizdiği kutu gerçek hedef kutusuyla tamamen üst üste biniyorsa $\text{IoU} = 1.0$ olurken, iki kutu hiç temas etmiyorsa $\text{IoU} = 0$ değerini alır.

9. **Güven Skoru (Confidence Score):**
   Nesne tespit modelinin, çizdiği sınırlayıcı kutu içerisinde gerçekten bir nesne bulunduğuna ve o nesnenin tahmin edilen sınıfa ait olduğuna dair ürettiği $0.0$ ile $1.0$ (veya $\%0 - \%100$) arasındaki olasılık değeridir.
   - _Örnek:_ Dedektörün parkurdaki bir maketi `%92` (0.92) güven skoruyla "Helikopter", arka plandaki bir gölgeyi ise `%18` (0.18) güven skoruyla "İHA" olarak etiketlemesi durumunda, eşik değeri $0.50$ seçilerek yanlış alarm elenir.

---

## B2. Görüntüde Hedef Bulma Yöntemlerinin Karşılaştırması

### 1. Renk Eşikleme ve Kontur Bulma (Color Thresholding & Contour Detection)

- **Ne Yapar:** Görüntü genellikle RGB'den HSV renk uzayına dönüştürülür ve hedeflenen renge ait alt-üst sınır değerleri (örneğin kırmızı tonları için `Hue`, `Saturation`, `Value` aralıkları) tanımlanarak ikili (binary) bir maske oluşturulur. Maske üzerinde kalan beyaz bölgelerin dış sınırları (konturlar) çıkarılarak merkez noktası ve alanı hesaplanır.
- **Nerede İyi Çalışır:** Arka planın sade olduğu, ortam aydınlatmasının sabit tutulduğu ve hedef renginin çevreden belirgin şekilde ayrıştığı kontrollü laboratuvar veya kapalı alan senaryolarında yüksek verimle çalışır.
- **Nerede Başarısız Olur:** Ortam ışığı değiştiğinde (gölge düşmesi, güneş ışığı yansıması), arka planda hedefle aynı renkte başka nesneler bulunduğunda veya hedef kısmen başka bir cismin arkasında kaldığında (oklüzyon) tek bir nesneyi iki ayrı kontur olarak böler ya da tamamen kaybeder. Ayrıca şekil sınıflandırması (dost mavi maket ile düşman kırmızı maketi ayırmak gibi ek kurallar yazılmadıkça) zayıftır.
- **Hız ve Doğruluk:** Piksel bazlı basit matris karşılaştırmaları içerdiği için CPU üzerinde dahi çok düşük gecikmeyle (yüksek FPS) çalışır; ancak doğruluk oranı çevresel gürültüye ve ışık değişimlerine karşı oldukça kırılgandır.

### 2. Hareket Tespiti (Kare Farkı ve Arka Plan Çıkarma)

- **Ne Yapar:** **Kare farkı (Frame Differencing)** yönteminde ardışık iki veya üç video karesinin piksel değerleri birbirinden çıkarılarak zaman içinde değişime uğrayan hareketli bölgeler bulunur. **Arka plan çıkarma (Background Subtraction - örn. MOG2, KNN)** yönteminde ise sahnenin durağan arka plan modeli istatistiksel olarak öğrenilir ve mevcut kareden bu arka plan çıkarılarak yalnızca sahneye sonradan giren veya hareket eden ön plan nesneleri ayrıştırılır.
- **Nerede İyi Çalışır:** Kameranın tamamen sabit bir noktaya monte edildiği ve arka plandaki nesnelerin hareketsiz olduğu durumlarda, rengi veya şekli önceden bilinmeyen hareketli hedeflerin yakalanmasında çok etkilidir.
- **Nerede Başarısız Olur:** Kamera hareket etmeye başladığında (örneğin hava savunma tareti hedefi takip etmek için pan-tilt ekseninde döndüğünde) tüm sahne hareketli algılanacağı için yöntem tamamen işlevsiz hale gelir. Ayrıca hedef durduğunda (örneğin Aşama 1'deki durağan hedefler) nesne arka planın parçası sanılarak kaybolur; gölgeler ve ışık titremeleri ise sahte hareket alarmları üretir.
- **Hız ve Doğruluk:** Hesaplama maliyeti düşüktür ve gerçek zamanlı sistemlerde yüksek FPS sağlar; fakat yalnızca sabit kamera şartında anlamlı doğruluk sunar, hareketli platformlarda doğruluğu sıfıra yaklaşır.

### 3. Derin Öğrenme ile Nesne Tespiti (YOLO'nun Temel Fikri)

- **Ne Yapar:** YOLO (_You Only Look Once_), görüntüyü tek seferde evrişimsel sinir ağından (CNN) geçirerek nesne tespitini tek bir regresyon problemi olarak çözer. Görüntüyü $S \times S$ boyutunda bir ızgaraya böler; her bir ızgara hücresi, merkezi kendi içine düşen nesneler için sınırlayıcı kutu koordinatlarını, kutunun nesne içerme güven skorunu ve sınıf olasılıklarını eşzamanlı olarak tahmin eder. Son aşamada _Non-Maximum Suppression (NMS)_ algoritması ile aynı nesne üzerindeki mükerrer kutular elenir.
- **Nerede İyi Çalışır:** Karmaşık arka planlarda, değişken ışık koşullarında, kamera hareket halindeyken ve hedeflerin birbirini kısmen kapattığı durumlarda çok başarılıdır. Aynı anda hem hedef maketin türünü (F-16, Helikopter, İHA, Füze) hem rengini hem de altındaki balonu yüksek güvenilirlikle ayırt edebilir.
- **Nerede Başarısız Olur:** Eğitim veri setinde yer almayan açılardan veya hiç görülmemiş hedef tipleriyle karşılaştığında genelleme hatası yapabilir. Çok küçük piksellere düşen aşırı uzak hedeflerde (özellik haritası kaybı nedeniyle) ve şiddetli hareket bulanıklığında güven skoru düşebilir. Ayrıca iyi bir performans için etiketli veri seti hazırlama ve model eğitimi süreci gerektirir.
- **Hız ve Doğruluk:** Modern gömülü GPU/NPU donanımlarında (NVIDIA Jetson serisi vb.) gerçek zamanlı (30-100+ FPS) çalışabilecek kadar hızlıdır; geleneksel görüntü işleme yöntemlerine kıyasla hem sınıflandırma hem de konumlandırma doğruluğu açık ara en yüksek yaklaşımdır.

### Yöntemlerin Karşılaştırma Tablosu

| Karşılaştırma Kriteri                  | Renk Eşikleme ve Kontur                              | Hareket Tespiti (Kare Farkı / Arka Plan Çıkarma)         | Derin Öğrenme (YOLO)                                              |
| :------------------------------------- | :--------------------------------------------------- | :------------------------------------------------------- | :---------------------------------------------------------------- |
| **Temel Çalışma Prensibi**             | Renk uzayı filtreleme ve sınır çıkarma               | Ardışık kareler veya arka plan modeli arası piksel farkı | Evrişimsel sinir ağı (CNN) ile tek geçişte kutu ve sınıf tahmini  |
| **Hareketli Kamera Uyumu**             | Uyumlu (Renk değişmedikçe çalışır)                   | Uyumsuz (Kamera dönünce tüm sahne hareketli görünür)     | Tam uyumlu (Kamera hareketinden bağımsız nesneyi tanır)           |
| **Durağan Hedef Tespiti**              | Tespit edebilir                                      | Tespit edemez (Hedef durunca kaybolur)                   | Tespit edebilir                                                   |
| **Sınıf / Tip Ayrımı (F-16, İHA vb.)** | Çok zayıf (Sadece kaba geometrik oranlara bakabilir) | Yok (Sadece hareket eden kütleyi bulur)                  | Çok yüksek (Eğitilen tüm sınıfları ayırt eder)                    |
| **Işık Değişimi ve Kısmi Kapanma**     | Hassas, kolayca bozulur                              | Işık değişiminde sahte alarm üretir                      | Veri artırımı (augmentation) ile eğitildiyse oldukça dayanıklıdır |
| **İşlem Hızı (Donanım İhtiyacı)**      | Çok yüksek (Standart CPU'da 100+ FPS)                | Çok yüksek (Standart CPU'da 60+ FPS)                     | Yüksek (GPU/NPU ile 30-100+ FPS, CPU'da yavaş)                    |
| **Genel Doğruluk ve Güvenilirlik**     | Düşük - Orta                                         | Düşük (Yalnızca sabit kamera koşulunda Orta)             | Çok Yüksek                                                        |

### Kaynaklar

1. Redmon, J., Divvala, S., Girshick, R., & Farhadi, A. (2016). _You Only Look Once: Unified, Real-Time Object Detection_. Proceedings of the IEEE Conference on Computer Vision and Pattern Recognition (CVPR), 779-788. [https://arxiv.org/abs/1506.02640](https://arxiv.org/abs/1506.02640)
2. Bradski, G., & Kaehler, A. (2008). _Learning OpenCV: Computer Vision with the OpenCV Library_ (Renk uzayları, kontur analizi ve arka plan çıkarma algoritmaları bölümleri). O'Reilly Media / OpenCV Resmi Dokümantasyonu: [https://docs.opencv.org/](https://docs.opencv.org/)

---

## B3. Kısa Sorular ve Çözümleri

### Soru 1: IoU (Intersection over Union) Hesabı ve Yorumu

- **Verilenler:**
  - $A$ kutusu: sol alt $(0,0)$, sağ üst $(4,4)$
  - $B$ kutusu: sol alt $(2,2)$, sağ üst $(6,6)$

- **Adım 1 - Kutu Alanlarının Hesaplanması:**
  $$\text{Alan}(A) = (4 - 0) \times (4 - 0) = 4 \times 4 = 16\text{ birim}^2$$
  $$\text{Alan}(B) = (6 - 2) \times (6 - 2) = 4 \times 4 = 16\text{ birim}^2$$

- **Adım 2 - Kesişim Alanının (Intersection) Bulunması:**
  İki kutunun ortak kapladığı bölgenin sınırları:
  - $x_{\text{kesişim}} = [\max(0, 2),\ \min(4, 6)] = [2, 4] \implies \text{Genişlik} = 4 - 2 = 2$
  - $y_{\text{kesişim}} = [\max(0, 2),\ \min(4, 6)] = [2, 4] \implies \text{Yükseklik} = 4 - 2 = 2$
    $$\text{Kesişim Alanı} = 2 \times 2 = 4\text{ birim}^2$$

- **Adım 3 - Birleşim Alanının (Union) ve IoU Değerinin Bulunması:**
  $$\text{Birleşim Alanı} = \text{Alan}(A) + \text{Alan}(B) - \text{Kesişim Alanı} = 16 + 16 - 4 = 28\text{ birim}^2$$
  $$\text{IoU} = \frac{\text{Kesişim Alanı}}{\text{Birleşim Alanı}} = \frac{4}{28} = \frac{1}{7} \approx 0.143\ (\%14.3)$$

- **Yorum:** $\text{IoU} \approx 0.143$ değeri standart kabul eşiği olan $0.50$'nin oldukça altında kaldığı için, tahmin edilen kutunun gerçek hedefle örtüşme oranı yetersizdir ve tespit başarısız sayılır.

---

### Soru 2: Kamera Kare Süresi ve İşlem Kapasitesi Hesabı

- **İki kare arasındaki süre (30 FPS kamera için):**
  1 saniye $1000\text{ milisaniye (ms)}$ olduğuna göre:
  $$\Delta t = \frac{1000\text{ ms}}{30\text{ kare}} \approx 33.33\text{ ms}$$
  _(Kameradan her $33.33\text{ ms}$'de bir yeni görüntü karesi gelir.)_

- **Kare başına $50\text{ ms}$ süren işlem ile saniyede işlenebilecek kare sayısı:**
  $$\text{İşlenen FPS} = \frac{1000\text{ ms}}{50\text{ ms/kare}} = 20\text{ FPS}$$
  _(Algoritma $50\text{ ms}$ sürdüğü için saniyede en fazla **20 kare** işlenebilir; bu da kameranın ürettiği 30 karenin 10 tanesinin işlenemeden atlanacağı veya sistemde gecikme birikeceği anlamına gelir.)_

---

### Soru 3: Dengesiz Veri Setinde Doğruluk (Accuracy) Yanılgısı

- **Neden Yanıltıcıdır?**
  Test görüntülerinin $\%95$'inde hedef bulunmadığı (sınıf dengesizliği olduğu) bir veri setinde, hiçbir işlem yapmayıp her kareye otomatik olarak _"hedef yok"_ diyen işlevsiz bir dedektör, boş karelerin tamamını doğru tahmin etmiş görünerek matematiksel olarak $\%95$ genel doğruluk (Accuracy) elde eder. Ancak sistem gerçek amacı olan hedef tespitinde $\%0$ başarı göstermiştir; yani tehditleri tamamen kaçırmaktadır.

- **Hangi Ölçütlere Bakmak Gerekir?**
  - **Recall (Duyarlılık / Yakalama Oranı):** Gerçekte var olan hedeflerin yüzde kaçının yakalanabildiğini gösterir ($\frac{TP}{TP + FN}$). Hedef kaçırmanın kritik olduğu hava savunma sistemlerinde en temel ölçüttür (örneğin bu işlevsiz dedektörde Recall $= 0$'dır).
  - **Precision (Kesinlik):** Sistemin "hedef var" dediği tespitlerin yüzde kaçının gerçekten hedef olduğunu ölçer ($\frac{TP}{TP + FP}$) ve yanlış alarmları (dost unsura veya boşluğa ateş etmeyi) kontrol eder.
  - **F1-Skoru:** Precision ve Recall metriklerinin harmonik ortalaması olarak dengesiz veri setlerinde gerçek performansı özetler.
  - **mAP (mean Average Precision):** Farklı güven eşikleri ve IoU değerleri üzerinden dedektörün hem sınıf doğruluğunu hem de konumlandırma başarısını ölçen standart nesne tespiti metriğidir.

---

## B4. Senaryo Analizi: Kapalı Alanda Sabit Kamera ile Hedef Tespiti

### İlk Tercih Edilecek Yöntem ve Nedeni

Kapalı bir alanda, kameranın tamamen sabit olduğu ve hedeflerin 5-15 metre mesafede hareket ettiği bu senaryoda **ilk aşamada prototip olarak "Arka Plan Çıkarma (MOG2) + HSV Renk Eşikleme" hibrit yaklaşımını** denerdim.

- **Nedeni:** Kamera sabit olduğu için arka plan çıkarma algoritması parkurdaki durağan yapıları (duvarlar, ray sistemleri, kafes telleri) hızla öğrenip yalnızca hareket eden maket ve balonları ön plana çıkarır. Üzerine eklenecek HSV renk filtresi ise hareketli nesneler arasından kırmızı balonları ve kırmızı/mavi maket gövdelerini ayrıştırır. Bu yöntem, veri toplama ve model eğitimi gerektirmeden dakikalar içinde kurulabildiği, standart bir işlemcide dahi yüksek FPS verdiği ve sistemin mekanik/ateşleme testlerini geciktirmeden doğrulamayı sağladığı için en hızlı başlangıç çözümüdür. _(Not: Eğer kamera ilerleyen aşamada taret üzerine alınıp hareket ettirilecekse veya hedef tiplerinin kesin sınıflandırması gerekiyorsa ikinci adımda hafif bir **YOLOv8n / YOLOv11n** modeline geçilmesi gerekir.)_

### Zorlayıcı Durumların Etkisi, Tespit Yöntemi ve Çözüm Adımları

1. **Ortam Işığının Değişmesi:**
   - _Etkisi:_ Kapalı alandaki projektörlerin açılıp kapanması veya çatı pencerelerinden gün ışığı sızması durumunda balonun üzerindeki parlak yansımalar (specular highlight) ve gölgeler HSV kanal sınırlarının dışına taşar. Renk maskesi balonu algılayamaz hale gelirken, arka plan çıkarma algoritması ani parlaklık değişimini hareket sanıp sahte kutular üretir.
   - _Nasıl Fark Ederiz?_ Tespit edilen kontur alanlarının aniden küçülüp parçalanmasından, arka plan maskesinde hedef olmayan bölgelerde yaygın beyaz gürültü oluşmasından ve hedef koordinatlarının (merkez noktasının) kareler arasında rastgele sıçramasından anlaşılır.
   - _Ne Yaparız?_ Kameranın otomatik pozlama (Auto-Exposure) ve otomatik beyaz dengesi (Auto White Balance) ayarlarını kapatıp sabitlerim. HSV uzayında parlaklık (`Value`) ve doygunluk (`Saturation`) alt sınırlarını geniş tutar, maske üzerine morfolojik açma-kapama (_Opening/Closing_) filtreleri uygulayarak küçük ışık gürültülerini temizlerim.

2. **Hedefin Bir Kısmının Kapanması (Kısmi Oklüzyon):**
   - _Etkisi:_ Hedef maket parkurdaki bir direğin, ağın veya başka bir maketin arkasından geçerken tek parça olan renk/hareket konturu ikiye bölünür veya alanı eşik değerinin altına düşer. Bu durum sistemin hedefi bir anlığına kaybetmesine ya da tek hedefi iki ayrı hedef sanıp yanlış noktaya nişan almasına yol açar.
   - _Nasıl Fark Ederiz?_ Hedef takibi sırasında nesne ID'sinin sürekli sıfırlanmasından, sınırlayıcı kutu en-boy oranının (aspect ratio) beklenmedik şekilde daralmasından ve kısa süreli tespit kopmalarından (frame drop) fark edilir.
   - _Ne Yaparız?_ Tespit edilen yakın konumdaki parçalı konturları mesafe tabanlı gruplama ile birleştiririm. Ayrıca görüntü işleme çıktısının arkasına bir **Kalman Filtresi** ekleyerek, hedef birkaç kare boyunca kısmen kapansa bile hız ve yön vektöründen konumunu kestirip takibin kopmamasını sağlarım.

3. **Görüntünün Bulanıklaşması (Motion Blur):**
   - _Etkisi:_ Hedef 5 metre gibi yakın bir mesafeden hızlı geçtiğinde veya kamera titreşime maruz kaldığında balonun keskin kenarları erir, kırmızı rengi arka plan rengiyle karışarak soluklaşır. Renk doygunluğu düştüğü için balon filtreye takılmaz ve tespit tamamen kaçırılır.
   - _Nasıl Fark Ederiz?_ Görüntü karesi üzerinde hesaplanan _Laplacian varyansı_ (keskinlik skoru) değerinin belirlenen eşiğin altına düşmesinden ve hedefin hareket hızı arttığı anlarda tespit sayısının sıfırlanmasından anlaşılır.
   - _Ne Yaparız?_ Yazılımsal keskinleştirme filtreleri gerçek zamanlı sistemde gürültüyü artıracağı için öncelikle donanımsal müdahale yapar; kameranın **pozlama süresini (shutter speed / exposure time) düşürür** ve ışık kaybını dengelemek için sensör kazancını (ISO/Gain) artırırım. Böylece hızlı hareket eden balonlar dahi karelerde keskin ve net yakalanır.

## B5. Demo Denemesi (İsteğe Bağlı)

- **Kullanılan Demo Linki:** https://huggingface.co/spaces/Xenova/yolov9-web _(YOLOv9 Object Detection w/ Transformers.js)_

- **Gözlemler:**
  1. Tarayıcı üzerinden doğrudan çalışan bu demoyu farklı açılardan ve karmaşık arka planlara sahip birkaç örnek görsel ile test ettim.

  2. Modelin görseldeki insan, araç ve nesneleri milisaniyeler içinde algılayıp etraflarına sınırlayıcı kutu (bounding box) çizdiğini ve her kutunun üzerine sınıf etiketiyle birlikte güven skorunu (confidence score) yazdığını gözlemledim.

  3. Ön plandaki büyük ve net nesnelerde güven skorunun 0.85 ile 0.95 arasında oldukça yüksek çıktığı, arka planda kalan veya kısmen başka bir nesnenin arkasında gizlenen küçük nesnelerde ise skorun 0.40–0.55 bandına düştüğü görüldü.

  4. Arayüzdeki güven eşiği (confidence threshold) kaydırıcısını düşürdüğümde daha uzaktaki küçük nesneler yakalanabilse de arka plandaki dokularda yanlış pozitif (false positive) kutular oluşmaya başladı.

  5. Ayrıca tek karede birbirine çok yakın duran nesnelerde IoU tabanlı bastırma (Non-Maximum Suppression) sayesinde aynı nesne üzerine üst üste binen fazladan kutuların elendiği ve tek bir temiz tespit sunulduğu gözlemlendi.
