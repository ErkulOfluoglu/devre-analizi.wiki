AC bir devrenin çektiği aktif, reaktif ve görünür gücü, güç üçgenini ve güç katsayısını (cos φ) bulur. İsterseniz güç katsayısını yükseltmek için gereken **kompanzasyon kondansatörünü** de hesaplar.

![Güç üçgeni ve kompanzasyon](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/10-guc.png)

## Nasıl seçilir?

1. AC bir devre çizin.
2. Sağ panelden **Güç ve Güç Katsayısı** yöntemini seçin.
3. Kompanzasyon isterseniz **Hedef cos φ** kutusuna hedefi yazın (ör. `0,95`). Boş bırakabilirsiniz.
4. **Çöz**'e basın. Sonuç panelinde **Güç Üçgeni** kartı çıkar; kompanzasyon varsa ikinci, kesikli bir üçgen ve "Q<sub>C</sub>, C, akım" satırı eklenir.

## Üç güç

| Güç | Simge | Birim | Anlamı |
|---|---|---|---|
| Aktif | P | W | Gerçekten harcanan güç (dirençlerde) |
| Reaktif | Q | VAR | Bobin ve kondansatörle kaynak arasında gidip gelen güç |
| Görünür | S | VA | Kaynağın sağlaması gereken toplam: S = √(P² + Q²) |

Güç katsayısı **cos φ = P / S**'tir. Akım gerilimden gerideyse **geri** (endüktif, Q > 0), ilerideyse **ileri** (kapasitif, Q < 0) yazılır.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**, **Empedanslar ve Fazörler**, ardından düğüm çözümü ve eleman akımları (bkz. [Düğüm Gerilimleri](Düğüm-Gerilimleri)).
2. **Güç Hesabı:** Her elemanın P ve Q değeri.
3. **Güç Üçgeni:** Toplam P, Q, S; S = √(P² + Q²); φ = arctan(Q/P); cos φ.
4. **Kompanzasyon** (hedef verildiyse):
   - Q<sub>C</sub> = P·(tan φ₁ − tan φ₂)
   - C = Q<sub>C</sub> / (ω·V²), V kaynağın **etkin** gerilimi; kondansatör kaynağa paralel bağlanır.
   - Yeni akım I′ = P / (V·cos φ₂)
   - Aktif güç değişmez; reaktif gücün bir kısmını kondansatör karşıladığı için hat akımı azalır.
5. **Kontrol:** Güç dengesi. Kompanzasyon varsa bulunan kondansatör devreye eklenip devre **yeniden çözülür** ve cos φ₂ ile yeni akım doğrulanır.
6. **Sonuç**

## Örnek (uydurma sayılarla)

220 V etkin, 50 Hz kaynak; 100 Ω ve 100 Ω reaktanslı (318,3 mH) bobin seri:

- I = 220 / 141,4 = 1,556 A; P = Q = 242; S = 342,2 VA; cos φ = 0,707 geri
- Hedef 0,95: Q<sub>C</sub> = 242·(1 − 0,3287) = 162,5 VAR; C = 10,68 µF; I′ = 1,158 A

## Kompanzasyonun yapılmadığı durumlar

Program nedenini yazar, güç adımlarını yine gösterir:

- Devrede tek bir AC **gerilim** kaynağı yoksa (akım kaynağında paralel kondansatör gerilimi de değiştirir; birden çok kaynakta tek bir "kaynak gerilimi" yoktur).
- Devre zaten ileri (kapasitif) ya da birim güç katsayılıysa.
- Mevcut cos φ hedefe eşit ya da yüksekse.

## Uygulanamadığında

DC devrelerde bu yöntem uygulanmaz; program nedenini mavi kutuda söyler ve devreyi düğüm gerilimleriyle çözer. Farklı frekanslı kaynaklar için [Süperpozisyon](Süperpozisyon) kullanın.

## İlgili sayfalar

- [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer)
- [Rezonans](Rezonans)
- [Alıştırma Modu](Alıştırma-Modu)
