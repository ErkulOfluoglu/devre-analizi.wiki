Anahtarı t = 0 anında konum değiştiren **birinci dereceden** DC devrelerde (tek kondansatörlü RC ya da tek bobinli RL) kondansatör geriliminin ya da bobin akımının zamanla nasıl değiştiğini bulur: şarj, deşarj, enerjilenme, sönümlenme.

![Anahtarlı RC devresi: geçici durum anlatımı ve zaman grafiği](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/06-gecici-durum.png)

## Devreyi nasıl kurarım?

1. Devreyi DC kaynak, dirençler ve **tek bir kondansatör ya da tek bir bobin** ile çizin.
2. Soldaki şeritte **Anahtar** kategorisinden bir **Anahtar** (kapanan/açılan) ya da **İki konumlu anahtar** ekleyin. Ayrıntılar: [Elemanlar ve Çizim](Elemanlar-ve-Çizim#anahtarlar).
3. Sağ panelden **Geçici Durum (Anahtar)** yöntemini seçip **Çöz**'e basın.

## Program hangi adımları anlatır?

Hedef üç büyüklüğü bulmaktır: başlangıç değeri x(0), son değer x(∞) ve zaman sabitesi τ. Sonra hepsi tek formülde birleşir:

```
x(t) = x(∞) + [x(0) − x(∞)] · e^(−t/τ)        (t ≥ 0)
```

1. **Devreyi Tanıyalım:** Elemanlar, anahtarların t < 0 ve t ≥ 0 konumları, hangi büyüklüklerin aranacağı. Not: kitaplarda gerilim **U** ile de gösterilir (U_C = V_C); program **V** kullanır.
2. **t = 0⁻ Anı (Anahtar Değişmeden Önce):** Devre uzun süredir bu konumda olduğu için DC kararlı hâldedir: **kondansatör açık devre, bobin kısa devre** kabul edilir. V_C(0⁻) ya da I_L(0⁻) bulunur.
3. **Süreklilik: t = 0⁺ Anı:** Kondansatör gerilimi ve bobin akımı bir anda değişemez: V_C(0⁺) = V_C(0⁻), I_L(0⁺) = I_L(0⁻). Kondansatör akımı ve bobin gerilimi ise sıçrayabilir; t = 0⁺ değerleri hesaplanır.
4. **t → ∞ (Yeni Kararlı Hâl):** Anahtarın yeni konumunda devre yeniden kararlı hâle gelir; kondansatör yine açık, bobin yine kısa devredir. V_C(∞) ya da I_L(∞) bulunur.
5. **Zaman Sabitesi τ:** Kondansatörün ya da bobinin uçlarından bakılan direnç **R_th** bulunur (bağımsız kaynaklar sıfırlanır; seri/paralel, gerekirse [Δ–Y](Üçgen-Yıldız-Dönüşümü) adımlarıyla). Sonra **τ = R_th · C** ya da **τ = L / R_th**.
6. **Zamana Bağlı İfade:** Sayılar formüle konur. Kitaptaki kısa biçimler de gösterilir: boştan dolmada x(t) = x(∞)·(1 − e^(−t/τ)), boşalmada x(t) = x(0)·e^(−t/τ). Kondansatör akımı ya da bobin gerilimi de aynı τ ile yazılır.
7. **τ Tablosu:** Değişimin ne kadarının tamamlandığı:

   | t | 1τ | 2τ | 3τ | 4τ | 5τ |
   |---|---|---|---|---|---|
   | Tamamlanan değişim | %63,2 | %86,5 | %95,0 | %98,2 | %99,3 |

   5τ sonunda geçici durum pratikte bitmiş kabul edilir.
8. **Depolanan Enerji:** Kondansatörde W = ½·C·V², bobinde W = ½·L·I²; başlangıçta ve sonda.
9. **Kontrol:** Aynı devre t > 0 konumunda, başlangıç koşuluyla **Laplace dönüşümü** kullanılarak (lcapy) ayrıca çözülür; x(0⁺), x(∞) ve τ karşılaştırılıp ✓ ile gösterilir.
10. **Sonuç:** R_th, τ, x(0⁻), x(0⁺), x(∞) ve 5τ süresi.

## Zaman grafiği

Çözümden sonra sonuç panelinde **Zaman Grafiği** çıkar:

- Kondansatör (ya da bobin) gerilimi ve akımının eğrileri; t < 0 kısmı da görünür.
- Yatay eksende **τ, 2τ … 5τ** işaretleri.
- Fareyle eğrinin üzerinde gezince o andaki zaman ve değer yazılır.
- **Büyüt** düğmesi grafiği **program penceresinin içinde** büyük açar; **Esc** ile kapanır.

## Hangi devreler çözülmez?

Program bu durumlarda sebebi söyler ve devreyi anahtarların **t > 0 konumunda** Düğüm Gerilimleri yöntemiyle çözer:

- AC modunda ya da devrede AC kaynak varsa,
- devrede bağımlı kaynak ya da empedans (Z) elemanı varsa,
- devrede anahtar yoksa,
- kondansatör ya da bobin yoksa,
- hem kondansatör hem bobin varsa (ikinci dereceden RLC devresi),
- birden fazla kondansatör ya da birden fazla bobin varsa.

## Alıştırma

Alıştırma modunu açıp çözerseniz program τ, belirli bir andaki değer ve "ne kadar sürede … olur?" gibi sorular sorar. Bkz. [Alıştırma Modu](Alıştırma-Modu).

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim) (anahtarlar)
- [Thevenin ve Norton](Thevenin-ve-Norton) (R_th)
- [Δ–Y Dönüşümü](Üçgen-Yıldız-Dönüşümü)
