Seçtiğiniz iki uçtan bakıldığında devreyi, gerilim ⇄ akım kaynağı dönüşümleri ve seri/paralel birleştirmelerle **adım adım tek bir kaynak ve tek bir dirence** indirir. Sonuçta Thevenin ve Norton eşdeğeri birlikte bulunur.

![Kaynak dönüşümüyle merdiven devrenin sadeleştirilmesi](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/09-kaynak-donusumu.png)

## Nasıl seçilir?

Sağ panelden **Kaynak Dönüşümü**'nü seçin, **+ terminal** ve **− terminal** düğümlerini seçin, **Çöz**'e basın. Yöntem **yalnızca DC** devreler içindir.

## Kullanılan kurallar

| Kural | Ne olur? |
|---|---|
| Gerilim kaynağı E + seri R | Akım kaynağı I = E/R + paralel R olur (ok, gerilim kaynağının + ucu tarafına bakar). |
| Akım kaynağı I + paralel R | Gerilim kaynağı E = I·R + seri R olur. |
| Paralel dirençler | R = R₁·R₂ / (R₁ + R₂). Paralel akım kaynakları toplanır (ters yönlü olan çıkarılır). |
| Seri dirençler | Toplanır. Seri gerilim kaynakları kutuplarına göre toplanır. |
| Akım kaynağına seri eleman | Akımı değiştirmez, çıkarılır. Boşta kalan ya da iki ucu aynı düğümde olan eleman da çıkarılır. |
| Hiçbir adım kalmadıysa | Kaynak içermeyen dirençli üçgen yıldıza (Δ→Y), gerekirse yıldız üçgene (Y→Δ) çevrilir. Bkz. [Δ–Y Dönüşümü](Delta-Yildiz-Donusumu). |

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım** ve amaç.
2. **Kaynak Dönüşümü — Yöntem:** Kullanılacak kurallar.
3. **Kaynak Dönüşümü — Adım Adım:** Her adımda hangi elemanların birleştiği ya da dönüştüğü ve yeni değerleri. Ara düğümler harflerle adlandırılır.
4. **Kaynak Dönüşümü — Sonuç:** Uçlar arasında tek gerilim kaynağı + seri direnç (Thevenin) ve tek akım kaynağı + paralel direnç (Norton) kalınca durulur.

Bulunan Vth ve Rth, çözücünün Thevenin sonucuyla karşılaştırılır.

## Uygulanamadığında

Devrede bağımlı kaynak ya da AC kaynak varsa, ya da devre bu adımlarla uçlara kadar sadeleştirilemiyorsa (ör. kaynağı üçgenin içinde kalan bir köprü) program sebebini söyler ve çözümü [Thevenin](Yontem-Thevenin-ve-Norton) adımlarıyla anlatır.

## İlgili sayfalar

- [Thevenin ve Norton](Yontem-Thevenin-ve-Norton)
- [Δ–Y Dönüşümü](Delta-Yildiz-Donusumu)
- [Millman](Yontem-Millman)
