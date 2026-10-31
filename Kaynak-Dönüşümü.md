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
| İdeal gerilim kaynağına paralel eleman | Direnç ya da akım kaynağı devrenin kalanını etkilemez, çıkarılır. |
| Tek düğümden bağlı parça | Devreye yalnız bir düğümden bağlı parçadan akım dönmez, çıkarılır. |
| Hiçbir adım kalmadıysa | Kaynak içermeyen dirençli üçgen yıldıza (Δ→Y), gerekirse yıldız üçgene (Y→Δ) çevrilir. Bkz. [Δ–Y Dönüşümü](Üçgen-Yıldız-Dönüşümü). |
| Kolunda akım kaynağı olan üçgen | Dirençler yıldıza çevrilir; akım kaynağı yıldız düğümü üzerinden ikiye bölünür (akım kaynağı kaydırma: u → w yerine u → Y ve Y → w). |
| Seri direnci olmayan gerilim kaynağı | Bir ucundaki düğümün her koluna seri taşınır, o düğüm ortadan kalkar (gerilim kaynağı kaydırma). |
| Terminaller arasında ideal gerilim kaynağı | Çözüm biter: Vth = E, Rth = 0. |

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım** ve amaç.
2. **Kaynak Dönüşümü — Yöntem:** Kullanılacak kurallar.
3. **Kaynak Dönüşümü — Adım Adım:** Her adımda hangi elemanların birleştiği ya da dönüştüğü ve yeni değerleri. Ara düğümler harflerle adlandırılır.
4. **Kaynak Dönüşümü — Sonuç:** Uçlar arasında tek gerilim kaynağı + seri direnç (Thevenin) ve tek akım kaynağı + paralel direnç (Norton) kalınca durulur.

Bulunan Vth ve Rth, çözücünün Thevenin sonucuyla karşılaştırılır.

## Uygulanamadığında

Devrede bağımlı kaynak ya da AC kaynak varsa, ya da devre bu adımlarla uçlara kadar sadeleştirilemiyorsa (ör. dört ya da daha çok kolun buluştuğu bir köprü) program sebebini söyler ve çözümü [Thevenin](Thevenin-ve-Norton) adımlarıyla anlatır.

## İlgili sayfalar

- [Thevenin ve Norton](Thevenin-ve-Norton)
- [Δ–Y Dönüşümü](Üçgen-Yıldız-Dönüşümü)
- [Millman](Millman)
