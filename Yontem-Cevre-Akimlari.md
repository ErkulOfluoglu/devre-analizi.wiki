Her bağımsız göze (çevreye) bir çevre akımı atayıp Kirchhoff Gerilim Yasası (KVL) ile denklem kuran yöntemdir.

![Çevre akımları yöntemiyle çözülmüş iki gözlü devre](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/01-cozum.png)

## Ne zaman kullanılır?

- Devre düzlemselse (kâğıda tel çaprazlamadan çizilebiliyorsa) ve göz sayısı düğüm sayısından azsa.
- Devrede gerilim kaynakları çoksa.
- Belirli kollardaki akımları doğrudan bulmak istediğinizde.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım:** Kaynaklar, elemanlar, düğümler.
2. **Çevreler (Gözler):** Bağımsız çevre sayısı = eleman sayısı − düğüm sayısı + 1. Her çevrenin dolaştığı düğümler ve elemanları listelenir. Bütün çevre akımları **saat yönünde** seçilir; iki çevrenin ortak elemanından iki akım ters yönde geçer.
   - Bir akım kaynağı yalnız bir çevrede ise o çevrenin akımı doğrudan kaynağın akımıdır.
   - Akım kaynağı iki çevrenin ortak kolundaysa iki çevrenin KVL'si toplanır (**süperçevre**) ve kaynağın kısıt denklemi yazılır.
3. **Çevre Denklemleri (KVL):** Her çevrede gerilim düşümlerinin toplamı kaynak gerilimlerine eşitlenir. Ortak elemandaki düşüm Z·(I₁ − I₂) biçimindedir.
4. **Denklemlerin Çözümü:** 2 bilinmeyende Cramer, 3 bilinmeyende Cramer (Sarrus), daha büyükte Gauss. Kesirli katsayılar gerekirse önce tam sayıya çevrilir.
5. **Eleman Akımları (Çevre Akımlarından):** Tek çevrenin elemanında akım o çevrenin akımıdır; ortak elemanda iki çevre akımının farkıdır.
6. **Güç Hesabı**
7. **Kontrol: Düğümlerde Akım Dengesi**
8. **Sonuç**

## Uygulanamadığında

Bazı devrelerde (ör. kapalı çevre yoksa ya da bağımlı kaynak kısıtları çevre sistemine uymuyorsa) program şu notu yazar ve çözümü [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri) adımlarıyla anlatır:

> Bu devrede çevre akımları yöntemi uygulanamadı: (sebep) Aynı sonuçları veren düğüm gerilimi yöntemiyle anlatıyoruz.

Sonuçlar aynıdır; yalnızca anlatım yolu değişir.

## İlgili sayfalar

- [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri)
- [Süperpozisyon](Yontem-Superpozisyon)
- [Alıştırma Modu](Alistirma-Modu)
