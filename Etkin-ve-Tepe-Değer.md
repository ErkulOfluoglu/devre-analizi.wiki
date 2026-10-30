Sinüs biçimli bir gerilim ya da akım iki farklı sayıyla söylenebilir: **tepe değer** (Um) dalganın en yüksek noktasıdır, **etkin değer** (RMS, U) ise aynı gücü veren DC karşılığıdır. Aralarındaki ilişki:

```
Um = √2 · U        U = Um / √2
```

Evdeki prizin "220 V"u etkin değerdir; tepe değeri yaklaşık 311 V'tur. Kitaplarda AC değerleri çoğunlukla etkin verilir, ama bazı sorular tepe değer verir. Program bu yüzden ikisini de destekler. İki ayrı seçim vardır:

## 1. Kaynağa girdiğiniz değer ne?

AC kaynağa çift tıklayın, **Değer türü** satırından seçin:

- **Etkin:** "220 V" yazıp bunu seçerseniz etkin 220 V girmiş olursunuz. Yeni eklenen kaynaklar böyle başlar.
- **Tepe:** Soru "Um = 311 V" diyorsa bunu seçin.

Seçim değişince yazdığınız sayı değişmez; yalnızca sayının ne anlama geldiği değişir. Bu seçim `.devre` dosyasına kaydedilir. Eski sürümlerde kaydedilmiş dosyalar **tepe** olarak açılır, yani sonuçları aynı kalır.

## 2. Sonuçları nasıl görmek istiyorsunuz?

AC devrelerde sağ panelde **Sonuçlar: Etkin / Tepe** düğmesi görünür; varsayılan **Etkin**'dir. Sonuç ekrandayken değiştirirseniz devre kendiliğinden yeniden çözülür. Düğüm gerilimleri, akımlar, anlatım ve alıştırma cevapları bu seçime göre çıkar.

## Ne değişir, ne değişmez?

| | Etkin gösterim | Tepe gösterim |
|---|---|---|
| Gerilim ve akımlar | Etkin değer | √2 kat büyük |
| Açılar | Aynı | Aynı |
| Empedans | Aynı | Aynı |
| Aktif ve reaktif güç (P, Q) | Aynı | Aynı |
| Güç formülü | S = V·I*, P = \|I\|²·R | S = ½·V·I*, P = ½·\|I\|²·R |
| Maksimum güç | Pmax = \|Vth\|² / (4·Rth) | Pmax = \|Vth\|² / (8·Rth) |
| Zaman ifadesi | Tepe değerle: v(t) = Um·sin(ωt + θ) | Aynı |

Girdiğiniz değer ile gösterim farklıysa anlatımın başında dönüşüm satırı çıkar, örneğin: "Um = 311,1 V (tepe) → V = Um/√2 = 220 V (etkin)".

DC devrelerde bu seçimlerin bir etkisi yoktur. DC + AC karışık devrelerde DC kısmı hiç ölçeklenmez.

> Kitaplarda gerilim **U** ile de yazılır; program **V** kullanır, ikisi aynı büyüklüktür.

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
- [Güç ve Güç Katsayısı](Güç-ve-Güç-Katsayısı)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
