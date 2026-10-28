Bazı devreler seri/paralel birleştirmeyle sadeleşmez. En bilinen örneği **Wheatstone köprüsü**dür: ortadaki direnç, iki kolu birbirine bağladığı için hiçbir direnç ne seri ne paraleldir. Bu durumda üç direnci üçgen (Δ) bağlantıdan yıldız (Y) bağlantıya (ya da tersine) çevirmek devreyi açar.

![Wheatstone köprüsünün Thevenin eşdeğeri ve Δ–Y adımı](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/07-delta-y.png)

Ayrı bir yöntem olarak seçilmez; program gerektiğinde kendiliğinden kullanır:

- **[Thevenin ve Norton](Yontem-Thevenin-ve-Norton):** Rth bulunurken seri/paralel adımları tıkanırsa.
- **[Kaynak Dönüşümü](Yontem-Kaynak-Donusumu):** Başka dönüşüm adımı kalmadığında, kaynak içermeyen dirençli üçgen ya da yıldız için.

## Formüller

Üçgenin köşeleri a, b, c; kenarları R_ab, R_bc, R_ca olsun. Yıldızın merkezine yeni bir düğüm eklenir.

**Üçgen → yıldız (Δ→Y):** Her yıldız kolu, o köşeye değen iki üçgen kenarının çarpımı bölü üç kenarın toplamıdır.

```
R_a = R_ab · R_ca / (R_ab + R_bc + R_ca)
R_b = R_ab · R_bc / (R_ab + R_bc + R_ca)
R_c = R_bc · R_ca / (R_ab + R_bc + R_ca)
```

**Yıldız → üçgen (Y→Δ):** Her üçgen kenarı, ikişerli çarpımların toplamı bölü karşıdaki yıldız kolu.

```
R_ab = (R_a·R_b + R_b·R_c + R_c·R_a) / R_c
R_bc = (R_a·R_b + R_b·R_c + R_c·R_a) / R_a
R_ca = (R_a·R_b + R_b·R_c + R_c·R_a) / R_b
```

**Kolay hatırlama:** Üç direnç eşitse R_Y = R_Δ / 3, R_Δ = 3·R_Y. Örneğin her kenarı 30 Ω olan bir üçgen, kolları 10 Ω olan bir yıldıza eşdeğerdir.

## Program nasıl anlatır?

Anlatımda önce hangi üç direncin üçgen bağlı olduğu söylenir, sonra her yeni yıldız kolu formülü, sayıları ve hangi düğümler arasında olduğu ile yazılır. Ardından seri/paralel adımlarına devam edilir. AC devrelerde aynı formüller empedanslarla (Z) uygulanır.

## İlgili sayfalar

- [Thevenin ve Norton](Yontem-Thevenin-ve-Norton)
- [Kaynak Dönüşümü](Yontem-Kaynak-Donusumu)
- [Başlarken](Baslarken) (Wheatstone köprüsü örneği)
