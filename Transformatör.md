İki sargılı bir transformatörün gerilim, akım ve güç değerlerini bulur. İki model vardır: **ideal transformatör** (yalnız dönüştürme oranı) ve **kuplajlı bobinler** (L₁, L₂ ve ortak endüktans M).

## Nasıl kullanılır?

Araç kutusunun **Pasif elemanlar** grubundan **Transformatör**'ü yerleştirin, değerlerini çift tıklayarak girin, sağ panelden **Transformatör** yöntemini seçip **Çöz**'e basın.

Elemanın dört ucu vardır: solda primer (p+, p−), sağda sekonder (s+, s−). Nokta işaretli uçlar p+ ve s+'dır.

| Mod | Girilen değerler |
|---|---|
| **İdeal** | Oran a = N₂/N₁ ya da sarım sayıları N₁ ve N₂ |
| **Kuplajlı** | L₁, L₂ ve k (0 < k ≤ 1) ya da M |

Sekonder devreye toprakla bağlı olmak zorunda değildir. Yüzen sekonder, çözüm sırasında kendiliğinden referansa bağlanır; bu yalnız hesap içindir ve sonuçları değiştirmez.

## İdeal transformatör

```
a = N₂ / N₁
V₂ = a·V₁        I₂ = I₁ / a
Z₁ = Z₂ / a²     (primere yansıyan empedans)
```

I₁ p+ ucundan girer, I₂ s+ ucundan çıkar. Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**
2. **Dönüştürme Oranı**
3. **Yansıyan Empedans:** Sekonderdeki yük primere taşınır.
4. **Primere İndirgenmiş Devre:** I₁ bulunur.
5. **Primer Gerilimi**
6. **Sekonder Değerleri:** V₂ ve I₂
7. **Güç:** Giren güç, çıkan güce eşittir.
8. **Kontrol:** Elle türetilen değerler çözücünün sonucuyla karşılaştırılır.
9. **Sonuç**

## Kuplajlı bobinler

```
M = k·√(L₁·L₂)
(Z_seri + jωL₁)·I₁ + jωM·I₂ = E
jωM·I₁ + (Z_yük + jωL₂)·I₂ = 0
```

I₁ p+ ucundan, I₂ s+ ucundan girer. Program **Ortak Endüktans**, **Nokta Kuralı**, **Çevre Denklemleri**, **Çözüm**, **Eleman Gerilim ve Akımları**, **Güç**, **Kontrol** adımlarını anlatır. Bu modda frekans gerekir.

## Devre bu kalıba uymazsa

Adım adım anlatım için devrede bir transformatör ve primer tarafta tek bir AC gerilim kaynağı bulunmalıdır. Devre bu kalıba girmiyorsa program sebebini yazar ve **Çözücü Sonuçları** bölümünde değerleri verir; sayılar yine doğrudur.

## Başka yöntem seçilirse

Trafolu devrede başka bir yöntem seçilirse çözüm Transformatör yöntemiyle anlatılır ve başa bu yönde bir not düşülür.

**Thevenin** ya da **Norton** seçip iki uç belirtirseniz, anlatımın sonuna **Thevenin Eşdeğeri** ya da **Norton Eşdeğeri** bölümü eklenir: V<sub>th</sub> uçlar açıkken ölçülen gerilimdir; Z<sub>th</sub>, bağımsız kaynaklar sıfırlanıp uçlara 1 A test akımı uygulanarak bulunur.

## Örnek (uydurma sayılarla)

100 V kaynak, primerde seri 10 Ω, a = 0,5, sekonderde 10 Ω yük:

```
Z₁ = 10 / 0,5² = 40 Ω
I₁ = 100 / (10 + 40) = 2 A
V₁ = 2 · 40 = 80 V
V₂ = 0,5 · 80 = 40 V
I₂ = 2 / 0,5 = 4 A
```

Thevenin örneği: 100 V kaynak, a = 2, sekonderden seri 10 Ω ve uçlara paralel 10 Ω. V₂ = 200 V olur; uçlardan bakınca V<sub>th</sub> = 100 V, Z<sub>th</sub> = 5 Ω.

## İlgili sayfalar

- [Thevenin ve Norton](Thevenin-ve-Norton)
- [Güç ve Güç Katsayısı](Güç-ve-Güç-Katsayısı)
- [Üç Faz](Üç-Faz)
