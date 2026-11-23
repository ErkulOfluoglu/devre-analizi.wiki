İki sargılı bir transformatör bulunan AC devrede primer ve sekonder gerilimlerini (V₁, V₂), akımlarını (I₁, I₂) ve gücü bulur. Transformatör **ideal** (yalnızca dönüştürme oranıyla) ya da **kuplajlı** (iki bobin ve aralarındaki ortak endüktansla) olabilir.

## Devreyi nasıl kurarım?

1. Soldaki şeritte **Pasif** kategorisinden **Transformatör**'ü seçip çizim alanına yerleştirin. Simgenin dört ucu vardır: solda **primer** (üstte **p+**, altta **p−**), sağda **sekonder** (üstte **s+**, altta **s−**). Noktalar p+ ve s+ uçlarındadır.
2. Primer tarafa AC kaynağı ve varsa kaynağın seri elemanlarını, sekonder tarafa yükü bağlayın.
3. **Toprak (GND)**'u primerin alt ucuna (p−) bağlayın. Sekondere ayrıca toprak koymanız gerekmez; sekonder toprağa bağlı değilse program sekonder gerilimlerini s− ucuna göre verir ve bunu bir notla belirtir.
4. Transformatöre çift tıklayıp türünü ve değerlerini girin (aşağıda).
5. Sağ panelden **Transformatör** yöntemini seçip **▶ Çöz**'e basın.

## Değer penceresi

**Mod** satırından **İdeal** ya da **Kuplajlı** seçilir. Pencerenin altında "Nokta işaretli uçlar aynı anda pozitiftir." hatırlatması bulunur.

| Mod | Girilenler |
|---|---|
| **İdeal** | **Giriş türü: Oran** seçiliyse **Oran a = N₂/N₁**; **Sarım sayısı** seçiliyse **Primer sarım sayısı (N₁)** ve **Sekonder sarım sayısı (N₂)**. Simgenin altında oran "1 : 2" ya da "100 : 200" gibi yazar. |
| **Kuplajlı** | **L₁ (mH)** ve **L₂ (mH)**, sonra **Kuplaj parametresi** olarak ya **k** (**Kuplaj katsayısı k**, 0 < k ≤ 1) ya da **M** (**Ortak endüktans M (mH)**). M, √(L₁·L₂) değerini aşamaz. Simgenin altında "k = 0,5" gibi yazar. |

> **Oranın yönüne dikkat:** Program dönüştürme oranını **a = N₂/N₁** (sekonder / primer) olarak kullanır. Böylece **a > 1** yükseltici, **a < 1** alçaltıcı transformatördür. Bazı kaynaklar oranı ters (N₁/N₂) tanımlar; sorudaki tanıma göre değeri çevirmeniz gerekebilir.

## Program hangi adımları anlatır?

### İdeal transformatör

1. **Devreyi Tanıyalım:** Kaynak, elemanlar, transformatörün uçları ve oranı; değerlerin etkin mi tepe mi olduğu.
2. **Empedanslar ve Fazörler** (devrede kondansatör, bobin ya da empedans varsa).
3. **Dönüştürme Oranı:** a = N₂/N₁, V₂ = a·V₁, I₁ = a·I₂. Transformatörün yükseltici mi alçaltıcı mı olduğu; gücün korunduğu.
4. **Yansıyan Empedans:** Sekonderdeki yük tek bir empedansa (Z₂) indirgenir ve primere yansıtılır: **Z₁ = Z₂ / a²**.
5. **Primere İndirgenmiş Devre:** Transformatör devreden çıkar; kaynak, primerdeki elemanlar ve Z₁ kalır. Kaynak akımı I₁ bulunur. Kaynağın seri direnci ve yük direnç ise en büyük güç aktarımı için gereken oran da bir notla verilir.
6. **Primer Gerilimi** ve **Sekonder Değerleri:** V₁, sonra V₂ = a·V₁ ve I₂.
7. **Güç:** Kaynağın verdiği güç; ideal transformatör güç harcamadığı için P₁ = P₂.
8. **Kontrol:** Elle bulunan değerler çözücünün sonuçlarıyla karşılaştırılır ve ✓ ile gösterilir.
9. **Sonuç**

### Kuplajlı transformatör

1. **Devreyi Tanıyalım**
2. **Empedanslar ve Fazörler:** Bobinlerin ve öteki elemanların empedansları.
3. **Ortak Endüktans:** M = k·√(L₁·L₂) ve jωM.
4. **Nokta Kuralı:** Akımların nokta uçlarına göre yönü ve karşılıklı gerilimin işareti.
5. **Çevre Denklemleri:** Primer ve sekonder için birer KVL denklemi.
6. **Çözüm:** İki bilinmeyenli denklem takımı Cramer kuralıyla çözülür.
7. **Eleman Gerilim ve Akımları**
8. **Güç:** Sargılar kayıpsız olduğundan primerden giren aktif güç sekondere geçer.
9. **Kontrol** ve **Sonuç**

**Sonuçlar** sekmesinde düğüm gerilimleri ve eleman akımları tablo hâlindedir.

## Örnek (uydurma sayılarla)

10 V etkin kaynak, 25 Ω seri direnç; ideal transformatör a = 2 (1 : 2); sekonderde 100 Ω yük:

- Z₁ = 100 / 2² = 25 Ω; Z_top = 25 + 25 = 50 Ω; I₁ = 10 / 50 = 0,2 A
- V₁ = 0,2 · 25 = 5 V; V₂ = 2 · 5 = 10 V; I₂ = 0,2 / 2 = 0,1 A
- Yükün gücü 10 · 0,1 = 1 W. Burada Z₁ kaynağın seri direncine eşit olduğu için yüke en büyük güç aktarılır.

## İpuçları

- Transformatörlü bir devrede başka bir yöntem seçseniz de çözüm Transformatör yöntemiyle anlatılır ve bu bir notla belirtilir.
- **Thevenin Eşdeğeri** ya da **Norton Eşdeğeri** seçip **+ terminal** / **− terminal** uçlarını verirseniz anlatımın sonuna o uçlardan bakılan eşdeğer de eklenir; transformatör devrenin bir parçası olarak hesaba katılır.
- Kuplajlı modda k = 1 en sıkı bağlantıdır; k küçüldükçe bir bobinin akısının daha azı öbürüne ulaşır.

## Uygulanamadığında

- **DC devrede ya da AC kaynak yoksa:** Transformatör DC'de gerilim aktarmaz. Program bunu bir notla söyler, sargıları açık devre sayar ve kalan devreyi çözer.
- **Adım adım anlatım verilemeyen devreler:** Program sebebini yazar ve çözücünün bulduğu V₁, V₂, I₁, I₂ değerlerini ve gücü gösterir. Ayrıntılı anlatım şu durumlarda verilmez:
  - devrede birden fazla transformatör, bağımlı kaynak ya da akım kaynağı varsa,
  - tek bir AC gerilim kaynağı yoksa (birden çok kaynak ya da ek bir DC kaynak varsa),
  - kaynak sekonder taraftaysa,
  - primer ya da sekonder taraf seri/paralel birleştirmelerle tek bir empedansa indirgenemiyorsa,
  - primer sargıya paralel bir kol varsa,
  - primer ve sekonder taraf transformatörün dışında da (toprak dışında bir yoldan) birbirine bağlıysa.
- Transformatörlü devrelerde **Geçici Durum** yöntemi uygulanmaz.

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
- [Thevenin ve Norton](Thevenin-ve-Norton)
- [Güç ve Güç Katsayısı](Güç-ve-Güç-Katsayısı)
- [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer)
