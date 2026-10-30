Bobinin ve kondansatörün reaktanslarının eşitlendiği frekansı (f₀) ve devrenin bu frekanstaki davranışını bulur: kalite faktörü, bant genişliği, kesim frekansları ve frekans eğrisi.

![Seri RLC devresinin rezonans eğrisi](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/11-rezonans.png)

## Nasıl seçilir?

Devreyi çizin, sağ panelden **Rezonans**'ı seçin, **Çöz**'e basın. Kaynağın frekansı rezonans hesabına **girmez**; f₀ devrenin L ve C değerlerinden bulunur ve devre f₀'da çözülür. Kaynağın frekansı farklıysa anlatımda bu belirtilir.

## Hangi devreler?

Tam olarak bir bobin, bir kondansatör ve tek AC kaynak bulunmalıdır. Üç biçim desteklenir:

| Biçim | Bağlantı | Q | Rezonansta |
|---|---|---|---|
| **Seri RLC** | Gerilim kaynağı, R, L, C tek gözde seri (birden çok R toplanır) | Q = X / R | Akım en büyük: I<sub>max</sub> = V / R. V<sub>L</sub> = V<sub>C</sub> = Q·V (aşırı gerilim) |
| **Paralel RLC** | R, L, C ve kaynak aynı iki düğüm arasında | Q = R / X | Empedans en büyük: Z₀ = R. I<sub>L</sub> = I<sub>C</sub> = Q·I<sub>R</sub> |
| **Seri R + paralel LC** | Gerilim kaynağı, seri R; L ve C o düğümle kaynağın diğer ucu arasında paralel | Q = R / X | Kaynak akımı 0, düğüm gerilimi = V. I<sub>L</sub> = I<sub>C</sub> = V / X |

Üçüncü biçim, kaynak dönüşümüyle (V + seri R → I = V/R + paralel R) paralel RLC'ye dönüşür; aynı formüller geçerlidir ve anlatımda bu adım gösterilir. Grafikte dönüştürülmüş devrenin empedansı çizilir.

Başka devrelerde (iki bobin, Z elemanı, bağımlı kaynak, bobinin iç direnci gibi karma bağlantılar) program nedenini **mavi kutuda** söyler ve normal AC çözümüne geçer. Bu durumda frekans gerekir.

## Formüller

```
ω₀ = 1 / √(L·C)        f₀ = ω₀ / (2π)
X = ω₀·L = 1 / (ω₀·C)
BW = f₀ / Q            f₁ = f₀ − BW/2        f₂ = f₀ + BW/2
```

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**
2. **Rezonans Koşulu:** X<sub>L</sub> = X<sub>C</sub>
3. **Rezonans Frekansı:** ω₀ ve f₀, sayılarla
4. **Reaktanslar**
5. **Kaynak Dönüşümü** (yalnız seri R + paralel LC)
6. **Rezonansta Empedans ve Akım**
7. **Kalite Faktörü Q**
8. **Bant Genişliği:** BW, f₁, f₂
9. **Eleman Gerilimleri / Akımları**
10. **Kontrol:** Devre çözücüyle f₀'da ve tam yarım güç frekanslarında yeniden çözülür ve sayılar karşılaştırılır.
11. **Sonuç**

## f₁ ve f₂ hakkında

Kitaplardaki f₀ ∓ BW/2 formülü, Q yüksekken doğruya çok yakındır. Q 10'un altındaysa program bunu bir notla belirtir ve tam değerleri de yazar:

```
f₁,₂ = √(f₀² + (BW/2)²) ∓ BW/2
```

Eğrideki f₁ ve f₂ işaretleri tam değerlere konur, çünkü eğri 0,707 seviyesini orada keser. Alıştırma modunda iki değer de doğru kabul edilir.

## Rezonans eğrisi

- Seri devrede **akım**, öteki biçimlerde **empedans** frekansa göre çizilir.
- f₀, f₁, f₂ dikey çizgilerle, 0,707 seviyesi yatay çizgiyle işaretlidir; bant genişliği gölgelidir.
- Fareyle üzerinde gezince değer okunur. **Büyüt** düğmesi eğriyi program içinde büyütür, **Esc** kapatır.

## Örnek (uydurma sayılarla)

V = 10 V, R = 10 Ω, L = 10 mH, C = 1 µF, seri: ω₀ = 10 000 rad/s, f₀ = 1,592 kHz, X = 100 Ω, Q = 10, BW = 159,2 Hz, I<sub>max</sub> = 1 A, V<sub>L</sub> = 100 V.

## İlgili sayfalar

- [Güç ve Güç Katsayısı](Güç-ve-Güç-Katsayısı)
- [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer)
- [Kaynak Dönüşümü](Kaynak-Dönüşümü)
