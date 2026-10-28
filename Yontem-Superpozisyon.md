Doğrusal bir devrede birden fazla bağımsız kaynağın oluşturduğu gerilim ve akımlar, her kaynağın **tek başına** oluşturduklarının toplamıdır.

![Koyu temada süperpozisyonla çözülmüş iki kaynaklı devre](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/03-koyu-tema.png)

## Ne zaman kullanılır?

- Devrede **en az iki bağımsız kaynak** varsa. Tek kaynakta sonuç tam çözümle aynı olduğu için program bunu belirtir.
- Kaynaklar **farklı frekanslarda** ise (ör. bir DC ve bir AC kaynak, ya da 50 Hz ve 1 kHz). Fazör analizi tek bir frekansta geçerli olduğu için bu devreler ancak süperpozisyonla çözülür.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**
2. **Süperpozisyon İlkesi:** Her adımda yalnız bir kaynak bırakılır, diğerleri sıfırlanır: gerilim kaynağı → kısa devre, akım kaynağı → açık devre. Katkılar ′, ″, ‴ işaretleriyle gösterilir (ör. V₂′, V₂″).
3. **1. Adım — Yalnız V1 Aktif**, **2. Adım — Yalnız V2 Aktif**, …: Her adımda sıfırlanan kaynaklar listelenir ve o alt devre çözülür.
4. **Toplam: Katkıların Toplanması:** Her düğüm geriliminin ve eleman akımının katkıları toplanır.
   - Aynı frekanstaki katkılar fazör olarak toplanır.
   - Farklı frekanstaki katkılar fazör olarak **toplanamaz**; her biri zamana bağlı ifadeye çevrilip zaman domeninde toplanır.

## İpuçları

- **Bağımlı kaynaklar hiçbir adımda sıfırlanmaz**; yalnız bağımsız kaynaklar tek tek devre dışı bırakılır.
- Güç, katkılar üzerinden toplanamaz (P = I²R doğrusal değildir). Gücü toplam akım ya da gerilimden hesaplayın.

## İlgili sayfalar

- [Düğüm Gerilimleri](Yontem-Dugum-Gerilimleri)
- [Millman](Yontem-Millman)
- [Alıştırma Modu](Alistirma-Modu)
