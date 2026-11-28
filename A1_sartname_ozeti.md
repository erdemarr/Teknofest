# TEKNOFEST 2026 Çelikkubbe Hava Savunma Sistemleri Yarışması - Teknik Şartname Özeti

**Belge Kaynağı:** TEKNOFEST Resmi İnternet Sitesi (`www.teknofest.org`) _(Madde 2.1)_  
**İncelenen Sürüm ve Tarihi:** V1.4 - 23.06.2026 _(Tablo 1 - Not: İndirilen dosya adında v1.5 ibaresi geçse de belge içindeki Versiyonlar Tablosunda yer alan son güncelleme V1.4'tür.)_

---

## 1. Görev Aşamaları ve Otonomi Beklentileri

Yarışma sahada icra edilecek üç farklı görev aşamasından oluşuyor. Tasarlayacağımız sistemin hem manuel hem de otonom çalışma modlarını desteklemesi ve bu modlar arasındaki geçişin operatör kontrolünde yapılması gerekiyor _(Madde 5, Madde 6)_.

- **Aşama 1 - Farklı Menzillerde Duran Hedef İmhası (Manuel Mod):**
  Bu aşama tamamen kullanıcı kontrolünde (manuel modda) gerçekleştirilecek _(Madde 6)_. Operatör; arayüz üzerinden iki eksende hassas yönelim sağlayarak farklı mesafelerde sabit duran hedeflere nişan alıp ateş edecek _(Madde 5.1)_. Parkurda 4 farklı tipte hedef bulunuyor ve sistemden beklenen, hazırlık süresi bitiminde takıma kapalı zarfla verilen rastgele sıraya uyarak bu hedefleri vurması _(Madde 6.1)_. Zarftaki 4 hedef doğru sırayla imha edildikten sonra hala süremiz kalırsa, parkurdaki diğer hedeflere yine aynı sıralamaya sadık kalarak atış yapmaya devam edebiliyoruz _(Madde 6.1)_.

- **Aşama 2 - Sürü Saldırısı ve Hedeflerin İmhası (Otonom Mod):**
  Sistem başlatıldıktan sonra otonom moda alınacak ve bu noktadan itibaren hedef tespiti, takibi ve atış kararları hiçbir insan müdahalesi olmadan sistem tarafından yürütülecek _(Madde 6)_. 3 farklı koldan (her kolda 1 hedef olmak üzere tur başına toplam 3 hedef) tanımlı bir rota üzerinde A noktasından B noktasına doğru yaklaşan hedeflerin, parkurdan çıkış yapmadan önce imha edilmesi gerekiyor _(Madde 5.2, Madde 6.2)_. Toplam 4 tur sürecek bu aşamada hedeflerin tipini sınıflandırmamız beklenmiyor _(Madde 6.2)_.

- **Aşama 3 - Farklı Katmanlardaki Hareketli Hedeflerin İmhası (Otonom Mod):**
  Bu aşamada sistemin renk ve şekil algılama kabiliyetleri devreye giriyor. Otonom modda arama, tespit, hedef sınıflandırma, doğru hedefe yönelme ve imha işlemleri arka arkaya yürütülecek _(Madde 5.3)_. Toplam 8 turdan oluşan bu görevde her turda 3 koldan 1 düşman ve 2 dost unsur sisteme doğru yaklaşacak _(Madde 6.3)_. Sistemin dost hedeflere ateş etmeden yalnızca düşman unsuru ayırt etmesi, tipini belirlemesi ve o hedef tipi için şartnamede tanımlanan uygun menzil aralığında imhayı tamamlaması isteniyor _(Madde 6, Madde 6.3)_.

---

## 2. Aşamalar Arası Geçiş Koşulları ve Yarışma Sonucunun Belirlenmesi

Bir sonraki aşamaya geçebilmek için mevcut aşamada belirlenen baraj puanını aşmak zorundayız _(Madde 6)_.

- **Geçiş Barajları:**
  - 1. Aşamadan 2. Aşamaya geçmek için en az **20 puan** _(Madde 6.1)_,
  - 2. Aşamadan 3. Aşamaya geçmek için en az **20 puan** _(Madde 6.2)_ alınması gerekiyor.
  - 3. Aşamada başarılı sayılmak ve ödül sıralamasına dahil olabilmek için ise bu aşamadan minimum **10 puan** toplamak şart _(Madde 6.3, Madde 7.1)_. Ayrıca 3. aşamada **4 tur üst üste** düşman hedefi vuramayan takımlar aşamadan elenerek 0 puan alıyor _(Madde 6.3)_.

- **Puanlama ve Sıralama Sistemi:**
  Genel değerlendirme toplam **500 puan** üzerinden yapılıyor _(Madde 6.4)_. Bu puanın dağılımı şu şekilde: Ön Tasarım Raporu (10 puan), Kritik Tasarım Raporu (50 puan), Final Değerlendirme Sunumu (40 puan), Ebat Puanlaması (sistemin en uzun kenarı $\le 60\text{ cm}$ ise 20 puan, $60-100\text{ cm}$ arasındaysa 0 puan), 1. Aşama (80 puan + kalan süreye bağlı en fazla 20 bonus puan = 100 puan), 2. Aşama (120 puan) ve 3. Aşama (160 puan) _(Madde 4.4.1, Madde 4.4.2, Madde 6.1, Madde 6.4)_.

  Sıralama belirlenirken önce takımlar ulaştıkları aşamaya göre gruplandırılıyor, ardından her grup kendi içinde toplam puana göre sıralanıyor _(Madde 7.1)_. Yukarıdan aşağıya sıralama hiyerarşisi şöyle işliyor: _Ödül Grubu (3. Aşamadan $\ge 10$ puan alanlar) -> 3. Aşamaya Geçenler -> 2. Aşamaya Geçenler -> 1. Aşamada Kalanlar_. Ödül kriterini sağlamayan bir takım, rapor ve ilk aşama puanlarıyla genel toplamda ilk 3'e girse bile dereceye alınmıyor _(Madde 7.1)_.

---

## 3. Hedeflerin Özellikleri

- **Hedef Türleri ve İmha Kriteri:**
  Parkurda **Balistik Füze, Helikopter, Savaş Uçağı (F-16) ve Mini/Mikro İHA** olmak üzere 4 farklı hedef maketi yer alıyor _(Madde 5.4, Madde 6.3)_. Maketlerin kendisi sadece görüntü işleme ve hedef teşhisi için kullanılıyor; bir hedefin vurulmuş sayılması için maketin hemen altına bağlanan **kırmızı renkli balonun patlatılması** gerekiyor _(Madde 5.4)_.

- **Menzil Bilgileri:**
  Genel olarak hedefler sistemden **5, 10 ve 15 metre** uzaklıklarda konumlanıyor _(Madde 4.1)_.
  - **Aşama 1'de:** Yakın menzil (5 m) 5 puan, orta menzil (10 m) 10 puan, uzun menzil (15 m) ise 20 puan değerinde _(Madde 6.1)_.
  - **Aşama 3'te (Hedef Tipine Göre Zorunlu Angajman Mesafeleri):**
    - **F-16:** $10 - 15\text{ metre}$ aralığında vurulmalı (10 metreden daha yakında vurulursa puan verilmiyor) _(Madde 6.3)_.
    - **Helikopter ve Balistik Füze:** $5 - 15\text{ metre}$ aralığında vurulmalı (5 metreden daha yakında vurulursa puan verilmiyor) _(Madde 6.3)_.
    - **Mini/Mikro İHA:** $0 - 15\text{ metre}$ aralığında vurulabilir _(Madde 6.3)_.

- **Hareket Durumu ve Hızlar:**
  - Aşama 1'deki hedefler tamamen **durağan** halde duruyor _(Madde 6.1)_.
  - Aşama 2 ve Aşama 3'teki hedefler ise **hareketli**; 3 farklı hat üzerinden A noktasından B noktasına doğru sisteme yaklaşıyorlar _(Madde 6.2, Madde 6.3)_.
  - **Hedef Hızları:** Şartnamede belirtilmemiş. _(Hedeflerin ilerleme hızına veya bir turun kaç saniyede tamamlandığına dair herhangi bir sayısal veri paylaşılmamış)._

---

## 4. Dost-Düşman Ayrımı ve Hatalı Atış Cezaları

- **Dost / Düşman Ayrımı:**
  İlk iki aşamada parkurda sadece kırmızı renkli (düşman) maketler bulunuyor _(Madde 5.4)_. Dost-düşman ayrımı **Aşama 3'te** başlıyor ve doğrudan maketlerin gövde rengine göre yapılıyor: **Mavi renkli maketler dost**, **kırmızı renkli maketler ise düşman** unsurları ifade ediyor _(Madde 5.4)_.

- **Yanlış Hedef Vurma / Sıra Hatası Cezaları:**
  - **Aşama 1:** Zarfta belirtilen sıranın dışına çıkılarak yanlış sıradaki bir hedef vurulursa her hatalı atış için **-5 ceza puanı** kesiliyor _(Madde 6.1)_.
  - **Aşama 2:** Bu aşamada dost hedef bulunmuyor; ancak tur bitene kadar vurulamayan hedefler için tur başına **-5 ceza puanı** uygulanıyor _(Madde 6.2)_.
  - **Aşama 3:** Dost hedefin vurulması veya düşman hedefin kaçırılması durumunda **-10 ceza puanı** veriliyor. Bir turda alınabilecek toplam ceza puanı 10 puanla sınırlandırılmış durumda _(Madde 6.3)_.

---

## 5. Emniyet Kuralları

- **Yasak Bölgeler:**
  Sistem test alanının ortasına yakın bir noktaya yerleştirilecek ve yalnızca hedeflerin bulunduğu yöne doğru dönebilecek _(Madde 4.2)_. Sistemde hem mekanik/yazılımsal olarak **harekete yasak alan** hem de **atışa yasak alan** tanımlamalarının aktif olarak çalışması zorunlu tutuluyor _(Madde 4.2)_.

- **Acil Durdurma (E-Stop):**
  Sistemden dışarıya uzanan bir kablo vasıtasıyla güvenli bir mesafeden erişilebilen fiziksel bir **Acil Durdurma Butonu** (basmalı, çevirmeli veya manyetik tipte) bulunması şart _(Madde 6)_. Butona basıldığı anda sistemin tüm eksen hareketleri durmalı ve ateşleme mekanizması anında kesilmelidir _(Madde 2.4.4.1)_. Acil durdurma sonrası yarışmaya devam edilip edilmeyeceğine hakem heyeti karar veriyor _(Madde 6)_.

- **Mühimmat ve Genel Güvenlik Şartları:**
  - Hedef imhası için **patlayıcı madde kullanımı kesinlikle yasak** _(Madde 6)_.
  - Sistemin tüm boyutları ($E \times B \times D$) $100\text{ cm}$'nin altında olmalı; gövde üzerinde keskin köşe veya sivri uç bulunmamalı, kenarlar yuvarlatılmış olmalı _(Madde 4.1, Madde 4.2)_.
  - Tüm kablolama yırtılmalara ve elektrik kaçaklarına karşı tam izole edilmeli, açıkta hiçbir elektriksel bağlantı bırakılmamalı _(Madde 4.1, Madde 4.2)_.
  - Hakemlerden güvenlik onayı alınmadan sisteme enerji verilemiyor ve hakemler herhangi bir risk gördükleri anda yarışmayı durdurup gücü kesme yetkisine sahip _(Madde 3, Madde 4.2)_.

---

## 6. Yarışma Takvimi ve Teslim Edilmesi Gerekenler

### Yarışma Takvimi _(Madde 2.2 - Tablo 2)_

| Tarih                                                                                                    | Süreç / Teslimat                                 |
| -------------------------------------------------------------------------------------------------------- | ------------------------------------------------ |
| **28.02.2026** _(Tablo 2'de yazım hatasıyla 28.20.2026, Madde 2.1'de ise 28 Şubat 2026 olarak yazılmış)_ | Yarışma Son Başvuru Tarihi                       |
| **17.03.2026 - 17:00**                                                                                   | Ön Tasarım Raporu (ÖTR) Son Teslim Tarihi        |
| **13.04.2026**                                                                                           | Ön Tasarım Raporu Sonuçlarının Açıklanması       |
| **02.06.2026 - 17:00**                                                                                   | Kritik Tasarım Raporu (KTR) Son Teslim Tarihi    |
| **25.06.2026**                                                                                           | Kritik Tasarım Raporu Sonuçlarının Açıklanması   |
| **17.08.2026 - 17:00**                                                                                   | Sistem Kabiliyeti Videolarının Son Teslim Tarihi |
| **31.08.2026**                                                                                           | Finale Kalan (Finalist) Takımların Açıklanması   |
| **30 Eylül - 4 Ekim 2026**                                                                               | Yarışma Finalleri / TEKNOFEST                    |

### Teslim Edilecek Belgeler ve Çıktılar

1. **Ön Tasarım Raporu (ÖTR):** KYS üzerinden yükleniyor. Kapak, içindekiler, görseller ve kaynakça dahil **en fazla 10 sayfa** olabilir; sayfa sınırını aşan raporlar doğrudan eleniyor _(Madde 2.4.1)_.
2. **Kritik Tasarım Raporu (KTR):** KYS üzerinden yükleniyor. Kapak, içindekiler, teknik çizimler ve kaynakça dahil **en fazla 30 sayfa** sınırı bulunuyor _(Madde 2.4.3)_.
3. **Görev Kabiliyet Gösterimi Videosu:** KTR aşamasını geçen takımların teslim etmesi gerekiyor. En az **720p** kalitesinde, **2 ile 5 dakika** arasında tek parça halinde YouTube'a ("Liste dışı" olarak yüklenebilir) yüklenip bağlantısı T3 KYS formuna giriliyor _(Madde 2.4.4.2)_. Videoda şu 6 zorunlu yetenek sırasıyla gösterilmeli: kullanıcı arayüzü tanıtımı, 15 metreden sabit balon patlatma, hareket halindeyken acil durdurma, ateş ederken acil durdurma, hareketli hedef takibi ve 5-10-15 metrelerdeki hedeflerin (F-16, İHA, Füze, Helikopter) arayüzde sınıflandırılması. Otonom dost/düşman ayrımı ve acil durdurma senaryosunu içeren 7. yetenek ise opsiyonel olarak puanlanıyor _(Madde 2.4.4.1)_.
4. **Resmi Evraklar ve Final Sunumu:** Finale kalan takımlar ıslak imzalı öğrenci ve danışman belgelerini KYS'ye yüklüyor _(Madde 2.1)_. Yarışma alanında ise etapların ardından hakemlere tasarım ile gerçek uygulamanın karşılaştırıldığı **Final Değerlendirme Sunumu** yapılıyor ve danışmanların alınmadığı teknik mülakata giriliyor _(Madde 2.4.5, Madde 3)_.

---

## 7. Şartnamede Açıkça Yazmayan Ama Takım Olarak Bilmemiz Gereken 3 Kritik Detay

1. **İmha Yöntemi Seçimi ve Mühimmat Balistiği:**
   Şartnamede sadece patlayıcı kullanımının yasak olduğu _(Madde 6)_ ve asıl hedefin kırmızı balonu patlatmak olduğu _(Madde 5.4)_ yazıyor; ancak kullanılacak mekanizma (yüksek güçlü lazer, Airsoft/BB boncuk atan pnömatik veya elektrikli mekanizma vb.) takımlara bırakılmış. Kapalı/yarı izole fuar ortamında lazer kullanmanın yansıma ve göz güvenliği açısından hakem onayından geçme riski var. Diğer yandan Airsoft/BB tarzı fiziksel mühimmat seçilirse, özellikle 15 metredeki yerçekimi düşüşünü (balistik sapmayı) hesaplamak ve balonun esneyip patlamama ihtimaline karşı doğru namlu çıkış hızını yakalamak gerekiyor.

2. **Ortam Işığı Değişimi ve Dost Balona Ateş Etme Riski:**
   Aşama 3'te dost/düşman ayrımı maket rengine göre yapılıyor ama **tüm maketlerin (dost maketler dahil) altında kırmızı balon bulunuyor** _(Madde 5.4)_. Eğer görüntü işleme algoritması sadece "kırmızı renk ara ve vur" mantığıyla kurulursa, sistem dost bir mavi maketin altındaki kırmızı balona kilitlenip bize -10 ceza puanı yazdırabilir. Ayrıca çadır veya yarı açık hangar ortamındaki gün ışığı değişimleri mavi ve kırmızı tonlarını bozacağı için, önce maket gövdesini tespit edip rengini sınıflandıran, ardından yalnızca kırmızı gövdeli maketin altındaki balona nişan alan iki katmanlı bir algılama mimarisi kurmak zorundayız.

3. **Mühimmat/Batarya Kapasitesi ve Bakım Süresi Yönetimi:**
   Yarışma boyunca 3 aşama için toplam **10 dakikalık bakım molası** hakkımız var ve her durdurma en az 30 saniye olarak bu süreden düşülüyor _(Madde 6)_. Şartnamede turlar veya aşamalar arasında mühimmat doldurma ya da batarya değiştirme için ekstra ücretsiz bir süre verilip verilmeyeceği yazmıyor. Özellikle 4 tur süren Aşama 2 ve 8 tur süren Aşama 3 boyunca sistemin tek dolumla (ve tek batarya ile) kesintisiz atış yapabilecek kapasitede tasarlanması, değerli bakım süremizi ikmal için harcamamamız adına çok önemli.
