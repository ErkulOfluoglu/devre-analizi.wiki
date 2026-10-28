İki ana düğüm arasına paralel bağlı kollardan oluşan devrelerde, bu iki düğüm arasındaki gerilimi **tek formülle** bulan yöntemdir. Denklem sistemi çözmeye gerek kalmaz.

![Koyu temada Millman teoremi anlatımı](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/08-millman.png)

## Ne zaman kullanılır?

Devre, seri elemanlar tek kolda birleştirildikten sonra **tam olarak iki ana düğüm** (A ve B) arasındaki paralel kollardan oluşuyorsa. Her kol şunlardan biri olmalıdır:

- dirençler ve onlara seri bağımsız **DC gerilim kaynakları**, ya da
- bir bağımsız **DC akım kaynağı**.

Yöntem bu programda **yalnızca DC** devreler için anlatılır.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**
2. **Millman Teoremi — Kolları Belirleyelim:** Ana düğümler (A, B) ve her kolun eşdeğeri: E_k (kolun gerilim kaynaklarının işaretli toplamı) ve R_k (kolun seri dirençleri). Kaynağın + ucu A düğümüne bakıyorsa E pozitif, B'ye bakıyorsa negatif yazılır.
3. **Millman Formülü — V_AB:**

   `V_AB = (E₁/R₁ + E₂/R₂ + … + ΣI) / (1/R₁ + 1/R₂ + …)`

   Akım kaynaklı bir kolun akımı (ΣI) yalnızca **paya** eklenir; o kolun paydaya katkısı yoktur.
4. **Kol Akımları:** Her kolun akımı I_k = (E_k − V_AB) / R_k.
5. **Güç Hesabı**, **Kontrol: Düğümlerde Akım Dengesi**, **Sonuç**

Her sayı çözücünün kesin sonucuyla karşılaştırılarak yazılır.

## Uygulanamadığında

Devre bu biçimde değilse (ör. üç ana düğüm kalıyorsa, kolda bağımlı kaynak ya da AC kaynak varsa) program sebebini söyler ve çözümü [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri) adımlarıyla anlatır.

## İlgili sayfalar

- [Kaynak Dönüşümü](Yontem-Kaynak-Donusumu)
- [Süperpozisyon](Yontem-Superpozisyon)
- [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri)
