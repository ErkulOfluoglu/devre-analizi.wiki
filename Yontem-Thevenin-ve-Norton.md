İki uç arasından bakıldığında devrenin tamamını tek bir kaynak ve tek bir dirence (empedansa) indirir.

- **Thevenin:** gerilim kaynağı **Vth** + seri **Rth**
- **Norton:** akım kaynağı **In** + paralel **Rn** (Rn = Rth, In = Vth/Rth)

![Wheatstone köprüsünün Thevenin eşdeğeri](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/07-delta-y.png)

## Nasıl seçilir?

1. Sağ panelden **Thevenin Eşdeğeri** ya da **Norton Eşdeğeri**'ni seçin.
2. Altta beliren **+ terminal** ve **− terminal** listelerinden eşdeğerini istediğiniz iki düğümü seçin (ör. 3 ve 0).
3. **Çöz**'e basın.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım** ve amaç: hangi iki uç arasındaki eşdeğerin arandığı.
2. Devrenin düğüm gerilimleri çözülür (**Bilinen Düğüm Gerilimleri**, **Düğüm Denklemleri**, **Denklemlerin Çözümü**, **Eleman Akımları**); bkz. [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri).
3. **1. Adım — Vth (Açık Devre Gerilimi)**, Norton'da **1. Adım — In (Kısa Devre Akımı)**.
4. **2. Adım — Rth (Eşdeğer Direnç)**, Norton'da **Rn**:
   - Bağımsız kaynaklar sıfırlanır (gerilim kaynağı → kısa devre, akım kaynağı → açık devre) ve uçlardan bakan direnç **seri/paralel** adımlarıyla bulunur.
   - Seri/paralele inmeyen köprülerde program **Δ–Y dönüşümü** kullanır; bkz. [Δ–Y Dönüşümü](Delta-Yildiz-Donusumu).
   - Devrede **bağımlı kaynak** varsa bağımlı kaynak sıfırlanmaz; Rth = Vth / In ile bulunur. Bağımsız kaynak yoksa (Vth = In = 0) uçlara 1 V'luk **test kaynağı** bağlanır ve Rth = V_test / I_test olur.
5. **Thevenin (Norton) Eşdeğer Devresi**
6. **Maksimum Güç Transferi** (Thevenin'de): Yük direnci RL = Rth seçilirse yüke aktarılan güç en büyük olur: Pmax = Vth² / (4·Rth). AC'de yük, Zth'nin eşleniği seçilir (ZL = Zth*).
7. **Güç Hesabı**, **Kontrol** ve **Sonuç**

## İpuçları

- Terminal seçmeyi unutmayın; seçilen iki düğüm arasındaki eşdeğer hesaplanır.
- Eşdeğer devreyi aynı sonucu veren [Kaynak Dönüşümü](Yontem-Kaynak-Donusumu) yöntemiyle de bulabilirsiniz.

## İlgili sayfalar

- [Δ–Y Dönüşümü](Delta-Yildiz-Donusumu)
- [Kaynak Dönüşümü](Yontem-Kaynak-Donusumu)
- [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri)
