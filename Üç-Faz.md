Üç fazlı devrenin hat ve faz büyüklüklerini, nötr akımını ve gücünü bulur; dengeli ve dengesiz yük, yıldız ve üçgen bağlantıları destekler.

## Nasıl kullanılır?

Yöntem listesinde **Üç Faz** seçilir; terminal seçilmez. Soldaki şeritte **Kaynak** kategorisinde **Üç fazlı kaynak**, **Pasif** kategorisinde **Üç fazlı yük**, **Ölçüm** kategorisinde **Wattmetre** yer alır. Devre AC modda çözülür; devrede toprak yoksa program bir düğümü referans alır ve not düşer, akım ve güçler değişmez.

## Elemanlar

| Eleman | Uçlar | Değer penceresi ve özellikler |
|---|---|---|
| **Üç fazlı kaynak** | R, S, T, N | Bağlantı (Yıldız/Üçgen), Değer (Hat/Faz), Değer türü (Etkin/Tepe), Değer (V), Frekans (Hz), Faz (°), Sıra (RST/RTS). Varsayılan 380 V hat, 50 Hz, etkin. Üçgen kaynak içeride eşdeğer yıldıza çevrilir, N ucu kullanılmaz. |
| **Üç fazlı yük** | R, S, T, N | Bağlantı, Dengeli kutusu; dengeliyse tek Z, değilse üç Z (yıldızda Z_R, Z_S, Z_T; üçgende Z_RS, Z_ST, Z_TR). Yıldız yükte N ucu bağlı değilse üç iletkenli çalışır. Üçgen yükte N kullanılmaz. Negatif direnç ve sıfır empedans kabul edilmez. |
| **Wattmetre** | I+, I− ve V+, V− | I+, I− (akım bobini, hatta seri, kısa devre gibi) ve V+, V− (gerilim bobini, ölçülecek iki nokta, açık devre gibi). Okuma P = Re(V·I*); V = V(V+) − V(V−), I akım bobininde I+ → I−. Tek fazlı AC devrelerde de kullanılır; o zaman anlatımın sonuna "Wattmetre Okumaları" eklenir. |

## Formüller

```
U_h = √3 · U_f
Yıldız yük: I_h = I_f = U_f / Z
Üçgen yük: U_f = U_h, I_f = U_h / Z, I_h = √3 · I_f
P = √3 · U_h · I_h · cos φ = 3 · U_f · I_f · cos φ
Q = √3 · U_h · I_h · sin φ
S = √3 · U_h · I_h
Dört iletkenli yıldız: I_N = I_R + I_S + I_T
Üç iletkenli yıldız, nötr kayması (Millman): V_N'N = Σ(V/Z) / Σ(1/Z)
Üçgen, hat akımı: I_R = I_RS − I_TR
Aron: P = P_A + P_B, P_A = Re(V_RS·I_R*), P_B = Re(V_TS·I_T*)
Kompanzasyon: Q_C = P·(tan φ₁ − tan φ₂), C_Y = Q_C / (ω·U_h²), C_Δ = C_Y / 3
```

> **Not:** Fazlar V_RN = U_f∠θ, V_SN = U_f∠(θ−120°), V_TN = U_f∠(θ+120°); RTS sırasında S ve T yer değiştirir. Program sembolde V kullanır; kitaplardaki U ile aynıdır.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım**
2. **Faz ve Hat Büyüklükleri**
3. **Tek Faz Eşdeğeri (Dengeli Yük)** ya da **Kol Kol Çözüm (Dengesiz Yük)**
4. **Güç**
5. **Aron (İki Wattmetre) Yöntemi:** Yalnız üç iletkenli devrede.
6. **Kompanzasyon:** Hedef cos φ girildiyse.
7. **Wattmetre Okumaları:** Devrede wattmetre varsa.
8. **Kontrol:** Elle türetilenler çözücüyle karşılaştırılır.
9. **Sonuç**

## Sonuçları nerede görürüm?

Çizimde yükün arkasında I_R, I_S, I_T (bağlıysa I_N), wattmetre yanında P görünür. **Sonuçlar** sekmesinde Hat akımları, Üçgen yükün faz akımları, Wattmetre okumaları yer alır. Güç Üçgeni kartı aynı görünümdedir.

## Kompanzasyon

Sağ panelde **Hedef cos φ** kutusu bulunur. Yalnız dengeli ve geri (endüktif) yükte uygulanır; yük ileri ya da dengesizse program sebebini yazar ve kondansatör hesaplamaz. Kondansatörler devreye eklenip yeniden çözülerek doğrulanır.

## Adım adım anlatım verilemeyen devreler

Hat direnci olan, birden çok yük içeren ya da aynı devrede transformatör bulunan devrelerde kısa anlatım çıkar ("Çözücü Sonuçları"); sayılar yine doğrudur. Dirençleri ve bobinleri tek tek çizilmiş üç fazlı yükler normal AC devresi olarak çözülür. Üç fazlı devrede başka yöntem seçilirse çözüm Üç Faz yöntemiyle anlatılır ve başa not düşülür. DC modda üç fazlı eleman çalışmaz, program uyarır.

## Örnek (uydurma sayılarla)

380 V hat, yıldız/yıldız, Z = 8 + j6 Ω, üç iletkenli:
U_f = 219,4 V; I = 219,4 / 10 = 21,94 A; cos φ = 0,8 geri; P = 11,55 kW; Q = 8,664 kVAR; S = 14,44 kVA; P_A = 3,275 kW; P_B = 8,277 kW; hedef cos φ = 0,95 için Q_C = 4,867 kVAR, C_Y = 107,3 µF, C_Δ = 35,76 µF.

Aynı gerilimde üçgen yük, Z = 10 Ω: I_f = 38 A, I_h = 65,8 A, P = 43,32 kW.

## İlgili sayfalar

- [Transformatör](Transformatör)
- [Güç ve Güç Katsayısı](Güç-ve-Güç-Katsayısı)
- [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer)
- [Millman](Millman)
