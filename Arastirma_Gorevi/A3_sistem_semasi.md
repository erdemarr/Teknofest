# A3. Sistem Mimari Şeması ve Emniyet Akışı

Aşağıdaki blok şema, hava savunma sisteminin sahadaki algılama-karar-tepki döngüsünü ve herhangi bir arıza veya güvenlik ihlali anında devreye giren acil durdurma (E-Stop) mekanizmasını göstermektedir.

```mermaid
flowchart TD
    A["1. KAMERA VE ALGILAMA<br/>(Görüntü Yakalama)"] --> B["2. KARAR VE SINIFLANDIRMA<br/>(Dost/Düşman & Menzil Analizi)"]
    B -->|Düşman Hedef Onaylandı| C["3. HAREKET VE YÖNELİM<br/>(Pan-Tilt / İki Eksen Kontrol)"]
    B -->|Dost Hedef veya Tehdit Yok| A
    C --> D["4. ATIŞ VE EMNİYET KONTROLÜ<br/>(Yasak Bölge Denetimi & Ateşleme)"]
    D -->|Tur Devam Ediyor| A

    E["⚠️ ACİL DURDURMA (E-STOP)<br/>(Fiziksel Buton / Yazılım Kesicisi)"] -.->|Donanımsal Güç Kesme| C
    E -.->|Tetik Devresini Kilitleme| D
    E -.->|Sistemi Güvenli Moda Alma| B
```

*(Not: GitHub üzerinde `.md` dosyası görüntülendiğinde yukarıdaki Mermaid kodu otomatik olarak görsel kutu-ok diyagramına dönüşür.)*

---

## Blokların Görev Açıklamaları

* **1. Kamera ve Algılama:** Ortamdan alınan anlık kamera görüntüleri üzerinden parkurdaki hedef maketlerin ve altlarındaki kırmızı balonların konum tespiti yapılır.
* **2. Karar ve Sınıflandırma:** Tespit edilen hedefin rengine ve şekline göre dost/düşman ayrımı yapılır; düşman hedef ise hedefin tipine (F-16, İHA vb.) uygun menzil aralığında olup olmadığına karar verilir.
* **3. Hareket ve Yönelim:** Karar biriminden gelen hedef koordinatlarına göre yan (pan) ve yükseliş (tilt) eksen motorları tahrik edilerek namlunun hedef balon merkezine kilitlenmesi sağlanır.
* **4. Atış ve Emniyet Kontrolü:** Namlunun harekete ve atışa yasak bölge sınırları dışında olduğu doğrulandıktan sonra ateşleme mekanizması tetiklenerek hedef imha edilir.
* **5. Acil Durdurma (E-Stop) ve Sorun Müdahalesi:** Sistemde mekanik bir takılma, yazılımsal kilitlenme veya güvenlik riski oluştuğunda operatörün kablo ile erişebildiği fiziksel acil durdurma butonuna basılarak motor sürücülerin ve ateşleme devresinin gücü donanımsal olarak anında kesilir.