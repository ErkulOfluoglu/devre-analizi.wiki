Üç fazlı bir kaynak ve üç fazlı bir yükten oluşan devrede faz ve hat gerilimlerini, hat ve faz akımlarını, nötr akımını ve gücü (P, Q, S, cos φ) bulur. Yük dengeli de dengesiz de olabilir; kaynak ve yük yıldız (Y) ya da üçgen (Δ) bağlanabilir. İsterseniz güç katsayısını yükseltmek için gereken **kompanzasyon kondansatörlerini** de hesaplar.

## Devreyi nasıl kurarım?

1. Soldaki şeritte **Kaynak** kategorisinden **Üç fazlı kaynak**'ı, **Pasif** kategorisinden **Üç fazlı yük**'ü yerleştirin. Kaynağın uçları sağ yanındadır, yükün uçları sol yanındadır; ikisinde de yukarıdan aşağı **R**, **S**, **T** ve **N** sırasıyla dizilidir.
2. Kaynağın R, S, T uçlarını yükün R, S, T uçlarına tellerle bağlayın.
3. **Nötr iletkeni istiyorsanız** (4 iletkenli devre) kaynağın **N** ucunu yükün **N** ucuna bağlayın. Bunun için ikisinin de yıldız bağlı olması gerekir. N ucu boş kalırsa devre **3 iletkenli** çalışır.
4. **Toprak (GND)**'u yıldız kaynağın N ucuna bağlamanızı öneririz. Toprak koymazsanız program kendisi bir referans noktası seçer ve bunu bir notla söyler; akımlar ve güçler bundan etkilenmez.
5. Kaynağa ve yüke çift tıklayıp değerlerini girin (aşağıda).
6. Sağ panelden **Üç Faz** yöntemini seçin. Kompanzasyon isterseniz **Hedef cos φ** kutusuna hedefi yazın (ör. `0,95`); boş bırakabilirsiniz. Sonra **▶ Çöz**'e basın.

Gücü bir ölçü aleti gibi okumak isterseniz **Ölçüm** kategorisindeki **Wattmetre**'yi de kullanabilirsiniz: akım bobini (**I+** → **I−**) hatta seri, gerilim bobini (**V+**, **V−**) iki nokta arasına bağlanır.

## Değer pencereleri

| Eleman | Girilenler |
|---|---|
| **Üç fazlı kaynak** | **Bağlantı:** Yıldız (Y) / Üçgen (Δ). **Değer:** Hat gerilimi / Faz gerilimi. **Değer türü:** Etkin / Tepe. **Değer (V)**, **Frekans (Hz)**, **Faz (°)** (R fazının açısı) ve **Sıra:** RST / RTS. |
| **Üç fazlı yük** | **Bağlantı:** Yıldız (Y) / Üçgen (Δ). **Dengeli** kutusu işaretliyse tek bir **Empedans Z** girilir; işaretli değilse her kol ayrı: yıldızda **Z_R**, **Z_S**, **Z_T**, üçgende **Z_RS**, **Z_ST**, **Z_TR**. Empedanslar `30+j40` ya da `50∠53` gibi yazılır. |

- **Üçgen kaynakta** her sargının gerilimi hat gerilimine eşittir; girdiğiniz değer hat gerilimi olarak kullanılır.
- **Üçgen bağlı** kaynakta ya da yükte **N** ucu kullanılmaz.
- Hat ve faz gerilimi arasındaki bağ: **U_h = √3 · U_f**.
- **Değer türü** girdiğiniz sayının etkin mi tepe mi olduğunu söyler; ayrıntılar [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer) sayfasındadır.

## Program hangi adımları anlatır?

1. **Devreyi Tanıyalım:** Kaynak ve yükün bağlantısı, girilen gerilim, frekans, faz sırası, iletken sayısı (4: R, S, T ve nötr; 3: nötr yok) ve U_h = √3·U_f.
2. **Faz ve Hat Büyüklükleri:** V_RN, V_SN, V_TN faz gerilimleri 120° aralıklıdır. Hat gerilimleri iki faz geriliminin farkıdır (V_RS = V_RN − V_SN …); büyüklükleri faz geriliminin √3 katıdır ve faz sırasına göre 30° öndedir ya da geridedir.
3. Yük **dengeliyse** **Tek Faz Eşdeğeri (Dengeli Yük):** Bir faz çözülür, öteki fazlar ∓120° kaydırılarak yazılır.
   - Yıldız yükte hat akımı faz akımına eşittir: I_h = I_f. Nötr iletkeni varsa I_N = 0'dır.
   - Üçgen yükte her kol hat gerilimini görür; hat akımı kol akımının √3 katıdır: I_h = √3·I_f.
4. Yük **dengesizse** **Kol Kol Çözüm (Dengesiz Yük):** Her kol ayrı çözülür.
   - Nötrlü yıldız: her kol kendi faz gerilimini görür; nötr akımı I_N = I_R + I_S + I_T.
   - Nötrsüz yıldız: yükün yıldız noktası kayar. Kayma gerilimi **V_N′N**, [Millman](Millman) teoremiyle bulunur; kol gerilimleri ve akımları buradan hesaplanır.
   - Üçgen: önce kol akımları (I_RS, I_ST, I_TR), sonra KCL ile hat akımları.
5. **Güç:** Dengeli yükte P = √3·U_h·I_h·cos φ = 3·U_f·I_f·cos φ, Q ve S de aynı biçimde; dengesiz yükte kolların güçleri toplanır. cos φ = P / S; Q > 0 ise **geri** (endüktif), Q < 0 ise **ileri** (kapasitif).
6. **Aron (İki Wattmetre) Yöntemi** (yalnızca **3 iletkenli** devrelerde): Birinci wattmetrenin akım bobini R hattında, ikincisininki T hattında, gerilim bobinleri S hattına bağlıdır. P = P_A + P_B. Dengeli yükte cos φ = 0,5 iken wattmetrelerden biri 0 okur; φ 60°'yi geçerse biri ters (negatif) sapar. Bu bölüm için wattmetre çizmeniz gerekmez.
7. **Kompanzasyon** (Hedef cos φ verildiyse):
   - Q_C = P·(tan φ₁ − tan φ₂); her kola Q_C/3 düşer.
   - Yıldız bağlı kondansatörler: C_Y = Q_C / (ω·U_h²); üçgen bağlı: C_Δ = C_Y / 3.
   - Yeni hat akımı: I_h′ = P / (√3·U_h·cos φ₂).
   - Bulunan kondansatörler devreye eklenip devre **yeniden çözülür**; yeni cos φ ve hat akımı doğrulanır.
8. **Wattmetre Okumaları** (devrede wattmetre varsa): Her wattmetrenin gördüğü gerilim, akım ve okuduğu güç.
9. **Kontrol:** Elle bulunan akımlar çözücünün sonuçlarıyla, toplam güç kaynağın verdiği güçle karşılaştırılır.
10. **Sonuç:** Hat akımları, üçgen yükte kol akımları, nötr akımı ve güç.

Kitaplarda gerilim **U** ile de gösterilir (U_h hat, U_f faz gerilimi); program **V** kullanır ve anlatımda bunu hatırlatır.

## Sonuçlar

**Sonuçlar** sekmesinde değerler anlatımdaki adlarıyla bölüm bölüm sıralanır: kaynağın faz gerilimleri (V_RN …), hat gerilimleri (V_RS …), hat akımları (I_R, I_S, I_T ve varsa I_N), yükün kol gerilimleri (yıldızda V_N′N ile birlikte), üçgen yükte faz akımları ve varsa wattmetre okumaları. Sonuç panelinde ayrıca **Güç Üçgeni** kartı çıkar.

## Örnek (uydurma sayılarla)

400 V etkin hat gerilimli, 50 Hz yıldız kaynak; dengeli yıldız yük, her kol Z = 30 + j40 Ω; nötr bağlı:

- U_f = 400 / √3 = 230,9 V; |Z| = 50 Ω; I_h = I_f = 230,9 / 50 = 4,619 A; I_N = 0
- cos φ = 30 / 50 = 0,6 geri; P = √3 · 400 · 4,619 · 0,6 = 1920 W; Q = 2560 VAR; S = 3200 VA

## İpuçları

- Üç fazlı kaynaklı bir devrede başka bir yöntem seçseniz de çözüm Üç Faz yöntemiyle anlatılır ve bu bir notla belirtilir.
- Kaynağın N ucunu ve yükün N ucunu ayrı ayrı toprağa bağlarsanız ikisi aynı noktaya bağlanmış olur; devre nötrlü (4 iletkenli) sayılır.
- **Sıra** (RST / RTS) açıların işaretini değiştirir: RST'de V_RS, V_RN'den 30° öndedir; RTS'de 30° geridedir.
- **Faz (°)** R fazının başlangıç açısıdır; sıfırdan farklıysa bütün açılar o kadar kayar.

## Adım adım anlatılmayan devreler

Program aşağıdaki durumlarda sebebi yazar ve çözücünün bulduğu akımları ve gücü (P, Q, S, cos φ) gösterir:

- devrede birden fazla üç fazlı kaynak, birden fazla üç fazlı yük ya da hiç üç fazlı yük yoksa,
- kaynak ve yükün dışında başka elemanlar da varsa (ör. hat empedansı),
- devrede transformatör de varsa.

Kompanzasyon yalnızca **dengeli** yükte ve adım adım anlatılabilen devrede hesaplanır. Yük ileri (kapasitif) güç katsayılıysa ya da cos φ zaten hedefe eşit veya ondan büyükse program kompanzasyon yapmaz ve sebebini söyler.

## İlgili sayfalar

- [Güç ve Güç Katsayısı](Güç-ve-Güç-Katsayısı)
- [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer)
- [Millman](Millman)
- [Δ–Y Dönüşümü](Üçgen-Yıldız-Dönüşümü)
- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
