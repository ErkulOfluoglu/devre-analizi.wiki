Her düğümün toprağa göre gerilimini bilinmeyen alıp Kirchhoff Akım Yasası (KCL) ile denklem kuran yöntemdir. Programın en genel yöntemidir; başka bir yöntem uygulanamadığında program da çözümü bu yöntemle anlatır.

## Ne zaman kullanılır?

- Bütün düğüm gerilimlerini ve eleman akımlarını birden bulmak istediğinizde.
- Devrede akım kaynakları ya da paralel kollar çoksa (akım kaynakları KCL'ye doğrudan girer).
- Devrede **bağımlı kaynak** varsa.
- DC ve AC (fazör) devrelerin ikisinde de.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım:** Kaynaklar, pasif elemanlar, düğüm sayısı. Toprak düğümü referans alınır: V₀ = 0 V.
2. **Empedanslar ve Fazörler** (yalnız AC): ω = 2πf, her elemanın empedansı (Z_L = jωL, Z_C = 1/(jωC)) ve kaynakların fazörleri.
3. **Bilinen Düğüm Gerilimleri:** Bir ucu toprağa bağlı gerilim kaynaklarının düğüm gerilimi doğrudan yazılır (ör. V₁ = 12 V); bu düğümler için denklem kurulmaz.
4. **Düğüm Denklemleri (KCL):** Gerilimi bilinmeyen her düğümde "çıkan akımların toplamı sıfırdır" yazılır; her kolun akımı (V_düğüm − V_komşu)/Z biçimindedir.
   - İki bilinmeyen düğüm arasında gerilim kaynağı varsa bu iki düğüm **süperdüğüm** olarak birlikte ele alınır: süperdüğümün KCL'si ve kaynağın kısıt denklemi yazılır.
   - Bağımlı kaynak varsa önce kontrol büyüklüğü düğüm gerilimleriyle yazılır (ör. Vx = V₂ − V₃).
5. **Denklemlerin Çözümü:**
   - 1 bilinmeyende doğrudan bölme.
   - 2 bilinmeyende **Cramer kuralı**.
   - 3 bilinmeyende **Cramer kuralı**, determinantlar **Sarrus** yöntemiyle (ilk iki sütun sağa tekrar yazılır, köşegen çarpımları toplanıp çıkarılır).
   - Daha büyük sistemlerde Gauss yok etme.
   - DC'de katsayılar kesirliyse program önce **"Kesirlerden kurtulalım"** adımıyla satırları uygun sayılarla çarpar; Δ'ler tam sayılarla hesaplanır. Bunu kendisi karar verir, ayarı yoktur.
6. **Eleman Akımları (Ohm Yasası):** Her elemanın akımı I = (V_a − V_b)/Z ile bulunur. Akımın yönü "(1→2)" gibi yazılır.
7. **Güç Hesabı:** Her elemanın aldığı ya da verdiği güç.
8. **Kontrol: Düğümlerde Akım Dengesi:** Bulunan akımlarla her düğümde KCL yeniden toplanır ve sıfır çıktığı gösterilir.
9. **Zaman Domenine Dönüş** (yalnız AC): Fazörler zamana bağlı ifadeye çevrilir.
10. **Sonuç:** Bütün düğüm gerilimleri ve eleman akımları.

Anlatımdaki her sayı, sembolik çözücünün (lcapy) kesin sonucuyla karşılaştırılarak yazılır.

## İpuçları

- Akımın işareti, okunan yöne göredir. "−2 mA (1→2)" ile "2 mA (2→1)" aynı şeydir.
- Aynı iki düğüm arasına farklı değerli iki gerilim kaynağı bağlamayın; böyle bir devrenin çözümü yoktur.
- Farklı frekanslı AC kaynaklar varsa bu yöntem tek başına yetmez; program [Süperpozisyon](Yontem-Superpozisyon) kullanmanızı önerir.

## İlgili sayfalar

- [Çevre Akımları](Yontem-Cevre-Akimlari)
- [Thevenin ve Norton](Yontem-Thevenin-ve-Norton)
- [Elemanlar ve Çizim](Elemanlar-ve-Cizim) (bağımlı kaynaklar)
