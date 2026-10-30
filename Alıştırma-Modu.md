Alıştırma modunda program sonuçları gizler, size sorular sorar ve cevaplarınızı denetler. Cevap yanlışsa yalnızca "yanlış" demez; **neden** yanlış olabileceğini söyler.

![Alıştırma modu: bir cevap doğru, diğeri için ipucu](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/02-alistirma.png)

## Nasıl kullanılır?

1. Bir devre çizin, bir örnek açın ya da **Yeni soru** ile soru üretin.
2. Sağ panelde **Alıştırma modu** anahtarını açın ("Önce kendim çözeceğim").
3. **Çöz**'e basın. Sonuçlar gizlenir ve sorular çıkar (ör. bir düğümün gerilimi, Thevenin gerilimi, eşdeğer direnç). **Asıl sorular** üstte, isteğe bağlı **Ek sorular** altta açılır kutudadır.
4. Cevaplarınızı yazıp **Kontrol et**'e basın (ya da kutudayken Enter).
5. Takılırsanız **İpucu** düğmesi ipuçlarını sırayla gösterir ("İpucu (1/11)" gibi).
6. **Çözümü göster** adım adım anlatımı açar. Asıl soruların hepsi doğruysa program sizi tebrik eder.

Geçici durum devrelerinde τ, belirli bir andaki değer ve "ne kadar sürede … olur?" soruları sorulur. [Güç](Güç-ve-Güç-Katsayısı) yönteminde P, Q, S, cos φ (hedef verildiyse Q<sub>C</sub> ve C); [Rezonans](Rezonans) yönteminde f₀, Q, BW, kesim frekansları ve rezonans büyüklükleri sorulur.

## Cevap nasıl yazılır?

| Yazım | Örnek |
|---|---|
| Düz sayı (virgül ya da nokta) | `4`, `0,004`, `2,5` |
| Önek ve birim | `4m`, `4 mA`, `2,5kΩ`, `10 µA`, `10uA`, `1,59 kHz` |
| Önek ortada | `1k5` (= 1,5k) |
| Üslü | `4e-3`, `4·10^-3`, `4x10^(-3)` |
| AC kutupsal | `3,03∠-72,3`, `3,03<-72,3`, `3∠1,26rad` |
| AC dikdörtgen | `0,92-j2,89`, `(0,92 - j2,89) mA`, `-j31,8`, `5+5i` |

Önek harflerinde büyük/küçük harf önemlidir: **m = mili, M = mega**. Birim yazmak zorunlu değildir; yazarsanız denetlenir (ör. güç sorusunda W yerine VAR yazarsanız uyarır).

## Program hangi hataları tanır?

| Durum | Ne der? |
|---|---|
| Doğru sonuca **%1** içinde | Doğru kabul eder. |
| **%5** içinde | "Çok yakın!" der; ara sonuçları erken yuvarlamış olabileceğinizi söyler. |
| İşaret ters | Büyüklüğün doğru, işaretin ters olduğunu; seçilen akım yönüne ya da kutuplara bakmanızı söyler. |
| 1000, 10⁶ … kat fark | Birim önekini kontrol etmenizi söyler (mA ile A gibi). |
| √2 kat fark (AC) | Tepe değer ile etkin (RMS) değerin karışmış olabileceğini söyler. Beklenen cevap, paneldeki **Sonuçlar: Etkin / Tepe** seçimine göredir. |
| 2π kat fark (AC) | Reaktansta ω yerine f kullanmış olabileceğinizi söyler. |
| Açı radyan yazılmış | Açıyı derece yazmanızı söyler. |
| Açının işareti ters | Empedans işaretlerini (Z_L = +jωL, Z_C = −j/(ωC)) kontrol etmenizi söyler. |
| Açı 90° kaymış | Bir j çarpanının eksik ya da fazla olabileceğini söyler. |
| Başka bir yanlış | O sorunun ipucunu gösterir. |

## Soru kodları (öğretmenler için)

**Yeni soru** düğmesine basınca bir menü açılır:

- **Yeni soru üret:** Rastgele (her tür), Düğüm gerilimleri (DC), Çevre akımları (DC), Thevenin eşdeğeri, Norton eşdeğeri, Süperpozisyon, AC devre (fazör).
- **Soru koduyla aç…**

Her üretilen sorunun **4 haneli bir kodu** vardır. Aynı kod her bilgisayarda aynı devreyi ve aynı değerleri açar. Öğretmen tahtaya yalnızca kodu yazar ("3412'yi açın"); öğrenciler **Soru koduyla aç…**'a kodu yazınca bütün sınıf aynı soruyu çözer.

## Alıştırma yaprağı

Alıştırma modu açıkken **Yazdır / PDF** (Ctrl+P) bir **alıştırma yaprağı** hazırlar: devrenin çizimi ve sorular, cevaplar olmadan. Kâğıda basabilir ya da "Microsoft Print to PDF" ile PDF olarak kaydedip paylaşabilirsiniz.

![Yazdırılabilir alıştırma yaprağı](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/05-alistirma-yapragi.png)

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim) (değer yazımı)
- [Yapay Zekâ Yardımcısı](Yapay-Zekâ-Yardımcısı)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
