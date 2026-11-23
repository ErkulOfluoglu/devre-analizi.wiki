Karşıtlık (resiprosite) teoremi: doğrusal ve **tek kaynaklı** bir devrede kaynak ile ölçü aleti **yer değiştirirse** ölçülen değer değişmez.

- Bir **gerilim kaynağı** A kolundayken B kolunda I akımı akıyorsa, aynı kaynak B koluna taşındığında A kolunda da aynı I akımı akar.
- Eşi: bir **akım kaynağı** A uçlarına bağlıyken B uçlarında U gerilimi oluşuyorsa, aynı kaynak B uçlarına taşındığında A uçlarında da aynı U gerilimi oluşur.

Program devreyi gerçekten **iki kez çözer** ve iki değerin eşit çıktığını gösterir.

## Nasıl kullanılır?

1. Yöntem listesinden **Karşıtlık**'ı seçin.
2. Altında beliren **Ölçülen eleman** kutusundan ikinci kolu seçin (bir direnç, bobin ya da kondansatör). Kaynak bu elemanın koluna taşınır; gerilim kaynağında bu elemanın **akımı**, akım kaynağında **uçlarındaki gerilim** ölçülür. Varsayılan seçim devredeki son R, L ya da C elemanıdır.
3. **Çöz**'e basın.

Seçiminiz `.devre` dosyasına kaydedilir. Çözdükten sonra ölçülen elemanı değiştirirseniz **Çöz**'e yeniden basın.

## Ne zaman kullanılır?

- Devrede **tek bağımsız kaynak** olmalı (DC ya da tek frekanslı AC; gerilim ya da akım kaynağı).
- **Bağımlı kaynak** olmamalı.
- Diğer elemanlar yalnızca doğrusal **R, L, C** olmalı (anahtar, transformatör, kuplajlı bobin, üç faz olmaz).

DC ve AC (fazör) devrelerde çalışır. AC'de değerler, seçtiğiniz [etkin ya da tepe](Etkin-ve-Tepe-Değer) gösterimle yazılır.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**
2. **Karşıtlık Teoremi:** Teoremin kısa tanımı ve bu devrede koşulların tuttuğu (✓ tek bağımsız kaynak, ✓ bağımlı kaynak yok, ✓ yalnızca R, L, C).
3. **1. Durum: Kaynak Kendi Yerinde:** Seçilen elemandan geçen akım I₁ (akım kaynağında elemanın uçlarındaki gerilim U₁), yönüyle birlikte.
4. **2. Durum: Kaynak … Koluna Taşındı:** Kaynak eski yerinden çıkarılır; gerilim kaynağının yerinde **kısa devre (tel)**, akım kaynağının yerinde **açık devre** kalır. Aynı kaynak seçilen elemanla seri (akım kaynağı ise ona paralel) bağlanır. Eski kaynak kolundaki akım I₂ (ya da gerilim U₂) bulunur.
5. **Sonuç: Karşıtlık Kontrolü:** I₁ = I₂ ✓ (ya da U₁ = U₂ ✓) ve **aktarım direnci** R_t = E / I (AC'de **aktarım empedansı** Z_t). Bu oran iki durumda da aynıdır.
6. **Güç Hesabı**, **Kontrol: Düğümlerde Akım Dengesi**, **Sonuç**

Akım kaynağında gerilimlere V yerine **U** denir; düğüm gerilimleriyle (V₁, V₂ …) karışmasın diye.

Devre üzerindeki etiketler ve **Sonuçlar** sekmesi, kaynağın **kendi yerinde** olduğu asıl devreyi gösterir (Düğüm Gerilimleri ile aynı sonuçlar).

## Örnek

10 V kaynak, R1 = 2 Ω, R2 = 3 Ω, R3 = 4 Ω, R4 = 6 Ω (merdiven devre), ölçülen eleman R4:

- 1. Durum: R4'ten geçen akım I₁ = 535,7 mA
- 2. Durum: kaynak R4'ün koluna taşınınca eski kaynak kolundaki akım I₂ = 535,7 mA
- Aktarım direnci R_t = 10 V / 535,7 mA = 18,67 Ω

## Uygulanamadığında

Devrede iki bağımsız kaynak, bağımlı kaynak, anahtar ya da R/L/C dışında bir eleman varsa program sebebini söyler ve çözümü [Düğüm Gerilimleri](Düğüm-Gerilimleri) adımlarıyla anlatır. Üç fazlı ve transformatörlü devrelerde de kendi yöntemleriyle anlatılır.

## İlgili sayfalar

- [Thevenin ve Norton](Thevenin-ve-Norton)
- [Süperpozisyon](Süperpozisyon)
- [Düğüm Gerilimleri](Düğüm-Gerilimleri)
