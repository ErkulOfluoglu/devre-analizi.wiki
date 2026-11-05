## Elemanlar

Soldaki şeritten kategoriyi (**Pasif**, **Kaynak**, **Bağımlı**, **Anahtar**, **Ölçüm**) açın, elemana tıklayın, çizim alanında yerine tıklayıp bırakın. Değerini değiştirmek için elemana **çift tıklayın**; yanlış bir değer yazarsanız uyarı aynı pencerede, **Uygula** düğmesinin üstünde çıkar.

| Eleman | Ne işe yarar? | Değer penceresinde |
|---|---|---|
| **Direnç** | Akıma karşı koyar, enerji harcar. | Direnç (Ω) |
| **Kondansatör** | Elektrik alanında enerji depolar. DC'de kararlı hâlde açık devre gibidir. | Kapasitans (**µF** cinsinden) |
| **Bobin** | Manyetik alanda enerji depolar. DC'de kararlı hâlde kısa devre gibidir. | İndüktans (**mH** cinsinden) |
| **Empedans** | AC devrede doğrudan karmaşık empedans (Z) girmek için. | `50+j30`, `10∠30` gibi |
| **Transformatör** | İki sargılı trafo; dört uçlu. Bkz. [Transformatör](Transformatör). | İdeal ya da Kuplajlı mod |
| **Üç fazlı yük** | R, S, T, N uçlu yıldız ya da üçgen yük. Bkz. [Üç Faz](Üç-Faz). | Bağlantı, Dengeli, empedanslar |
| **DC gerilim kaynağı** | Sabit gerilim. (+) ucu simgede işaretlidir. | Gerilim (V) |
| **AC gerilim kaynağı** | Sinüs biçimli gerilim. | İki giriş modu (aşağıda) |
| **Akım kaynağı** | Sabit akım; ok akımın yönünü gösterir. Negatif değer girilebilir. | Akım (A) |
| **AC akım kaynağı** | Sinüs biçimli akım. | İki giriş modu (aşağıda) |
| **Üç fazlı kaynak** | R, S, T, N uçlu yıldız ya da üçgen kaynak. Bkz. [Üç Faz](Üç-Faz). | Bağlantı, hat/faz değeri, frekans, faz, sıra |
| **Toprak (GND)** | 0 V referans noktası. Her devrede bulunmalıdır. | Parametresi yok |
| **GKGK, GKAK, AKGK, AKAK** | Bağımlı (kontrollü) kaynaklar. | Kazanç ve kontrol eden eleman |
| **Anahtar** | t = 0 anında kapanır (NO) ya da açılır (NC). | NO / NC seçimi |
| **İki konumlu anahtar** | t = 0 anında 1. konumdan 2. konuma geçer. | Yalnız isim |
| **Ölçüm probu** | Bir düğümün gerilimini ya da bir elemanın akımını gösterir; devreyi etkilemez. | Gerilim ya da akım; akımda hedef eleman |
| **Wattmetre** | Akım ve gerilim bobiniyle etkin güç okur. Bkz. [Üç Faz](Üç-Faz). | Yalnız isim |

### AC kaynaklarda iki giriş modu

- **Fiziksel (Genlik, Frekans, Faz):** Değer, frekans ve faz ayrı kutulara yazılır.
- **Fazör (V∠θ°):** Doğrudan fazör yazılır, ör. `10∠30` ya da `8+j6`; frekans altındaki kutudan girilir. Sağ paneldeki Frekans kutusu doluysa o kullanılır.

Her iki modda **Değer türü** satırından sayının **etkin** mi **tepe** mi olduğunu seçersiniz; yeni kaynaklar etkin başlar. Ayrıntılar: [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer).

## Değer nasıl yazılır?

| Yazım | Anlamı |
|---|---|
| `4,7k` ya da `4.7k` | 4,7 kΩ. Ondalık için **virgül de nokta da** kabul edilir. |
| `2,2 kΩ`, `12 V`, `50 mA` | Birim yazmak serbesttir. |
| `1e-3` | Üslü yazım (0,001). |
| `p n u (µ) m k M G` | piko, nano, mikro, mili, kilo, **mega**, giga |
| `1meg` | Mega için SPICE yazımı da olur. |

> **Dikkat:** Küçük **m** mili, büyük **M** megadır. `1m` = 0,001; `1M` = 1 000 000.

**Kondansatör ve bobin:** Değer kutusunun birimi kondansatörde µF, bobinde mH'dir. Yalnız sayı yazarsanız bu birimde okunur (`2,2` → 2,2 µF). Önek yazarsanız program kendisi çevirir: `100n` → 0,1 µF, `47m` → 47 mH.

Binlik ayırıcı kullanmayın: `1.000` ya da `1,000,5` gibi yazımlar reddedilir. Bin için `1k` yazın.

## Bağımlı kaynaklar

Çıkışı, devredeki başka bir elemanın gerilimine ya da akımına bağlı olan kaynaklardır. Simgeleri eşkenar dörtgendir. Adlar ders kitaplarındaki gibidir:

| Ad | Açılımı | Çıkış | Kontrol | Kazanç birimi |
|---|---|---|---|---|
| **GKGK** | Gerilim Kontrollü Gerilim Kaynağı | Gerilim | Bir elemanın gerilimi | V/V |
| **GKAK** | Gerilim Kontrollü Akım Kaynağı | Akım | Bir elemanın gerilimi | A/V (S) |
| **AKGK** | Akım Kontrollü Gerilim Kaynağı | Gerilim | Bir elemanın akımı | V/A (Ω) |
| **AKAK** | Akım Kontrollü Akım Kaynağı | Akım | Bir elemanın akımı | A/A |

Bağımlı kaynağa çift tıklayınca:
- **Kazanç** girilir. Negatif olabilir, sıfır olamaz.
- **Kontrol eden eleman** listeden seçilir (ör. `R2`). Listede kaynağın kendisi, toprak, prob ve bağlantı noktaları yoktur.
- Kontrol gerilimi, o elemanın 1. ucu (+) ile 2. ucu (−) arasındaki gerilimdir. Kontrol akımı, elemanın içinden 1. uçtan 2. uca akan akımdır. Sorudaki yön tersse **Yönü ters çevir** kutusunu işaretleyin.

Bağımlı kaynaklar Düğüm Gerilimleri, Çevre Akımları, Thevenin/Norton ve Süperpozisyon yöntemlerinde kullanılabilir. Süperpozisyonda bağımlı kaynaklar hiçbir adımda sıfırlanmaz.

## Anahtarlar

Anahtarlar [Geçici Durum](Geçici-Durum) yöntemi içindir. Her anahtarın yanında "t = 0" yazar.

- **Anahtar (NO, normalde açık):** t < 0 açık, t ≥ 0 kapalı.
- **Anahtar (NC, normalde kapalı):** t < 0 kapalı, t ≥ 0 açık. Türünü çift tıklayıp seçersiniz.
- **İki konumlu anahtar:** Üç ucu vardır. Ortak uç (c), t < 0 anında 1. uca (a), t ≥ 0 anında 2. uca (b) bağlıdır. Önce şarj, sonra deşarj gibi devreler için kullanılır.

Anahtarlı bir devreyi başka bir yöntemle çözerseniz program, anahtarların **t > 0 konumunu** kullanır ve bunu bir notla belirtir.

## Çizim ve düzenleme

### Tel çizmek
1. Bir elemanın **ucuna** tıklayın.
2. Gerekirse yolda boş yerlere tıklayarak köşe ekleyin. **Backspace** son köşeyi geri alır; **R** köşenin yönünü çevirir (önce yatay ya da önce dikey).
3. Bağlanacak **uca** tıklayın. **Esc** tel çizimini iptal eder.

Program teli kendiliğinden **dıştan** döndürür: tel, ucun baktığı yönden çıkar ve karşı uca dışarıdan girer. Başka yönden gitmesini isterseniz çizerken **R**'ye basın.

Bir telin ortasından yeni bir tel başlatabilirsiniz; orada bir bağlantı noktası oluşur. Çizim alanının altındaki araç çubuğunda bulunan **Tel çiz** düğmesi de aynı işi yapar.

### Seçmek, taşımak, döndürmek
- **Seçmek:** Elemana tıklayın. Birden fazlası için **Ctrl** ile tıklayın ya da boş alanda fareyle sürükleyerek çerçeve çizin. **Ctrl+A** hepsini seçer.
- **Taşımak:** Seçili elemanları sürükleyin; bağlı teller onlarla birlikte gelir.
- **Döndürmek:** **R** seçili elemanları 90° döndürür. Döndürülen elemanların yazıları hep düz okunur.
- **Kopyala / kes / yapıştır / çoğalt:** Ctrl+C, Ctrl+X, Ctrl+V, Ctrl+D.
- **Silmek:** **Delete**.
- **Geri al / yinele:** Ctrl+Z, Ctrl+Y.

### Görünüm
- **Yakınlaştırma:** fare tekerleği (farenin olduğu yere doğru), Ctrl++ / Ctrl+−, Ctrl+0 (%100). Çizim alanının altındaki düğmeler de aynı işi yapar.
- **Kaydırma:** **Shift** + tekerlek sağa sola, **Ctrl** + tekerlek yukarı aşağı kaydırır. **Sağ tuşa** basılı tutup sürükleyerek de olur. Fare tekerleğine basılı tutarak ya da **Boşluk** ile sol tuşla sürükleyerek de olur. Sürüklemeden sağ tıklarsanız menü açılır.

Bütün kısayolların listesi: [Klavye Kısayolları](Klavye-Kısayolları).

## Toprak (GND) neden gerekli?

Gerilim iki nokta arasındaki farktır; programın her düğüme bir gerilim yazabilmesi için 0 V kabul edilen bir referans gerekir. Toprağın bağlı olduğu düğüm **Düğüm 0** olur. Toprak eklemeden **Çöz**'e basarsanız program sizi uyarır ve devam edip etmeyeceğinizi sorar. Doğru sonuç için toprak ekleyin.

## İlgili sayfalar

- [Başlarken](Başlarken)
- [Klavye Kısayolları](Klavye-Kısayolları)
- [Geçici Durum](Geçici-Durum)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
