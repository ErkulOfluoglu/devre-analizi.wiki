## Kurulum

1. [Releases](https://github.com/ErkulOfluoglu/devre-analizi/releases/latest) sayfasından `DevreAnalizi-Kurulum-x.y.z.exe` dosyasını indirin.
2. Dosyaya çift tıklayın. Kurulum **yönetici izni istemez** ve "yalnızca ben mi, tüm kullanıcılar mı" diye sormaz; yalnızca sizin kullanıcı hesabınıza kurulur. Bu yüzden okul bilgisayarlarında da çalışır.
3. Kullanım koşullarını okuyup kabul edin. İsterseniz iki ek seçeneği işaretleyin: **Masaüstüne kısayol oluştur** ve **.devre dosyalarını Devre Analizi ile aç**. Sonra **Kur**'a basın.

Python ya da başka bir program kurmanız gerekmez; her şey kurulum dosyasının içindedir. Önceki bir sürüm kuruluysa üzerine kurulur; kaydettiğiniz devreler ve ayarlarınız korunur.

> **"Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa:** Program ücretsiz olduğu için pahalı bir dijital imza sertifikasıyla imzalanmamıştır; Windows bu yüzden uyarır. **Ek bilgi → Yine de çalıştır**'a basabilirsiniz. Dosyanın değiştirilmediğinden emin olmak isterseniz sürüm notlarındaki SHA-256 koduyla karşılaştırabilirsiniz (bkz. [SSS](Sıkça-Sorulan-Sorular)).

**Sistem gereksinimleri:** Windows 10 veya 11 (64 bit), yaklaşık 270 MB boş disk alanı. İnternet gerekmez.

## Pencere nasıl düzenlenmiş?

![Program penceresi: solda eleman şeridi, ortada çizim alanı, sağda çözüm paneli](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/01-cozum.png)

| Bölüm | Ne var? |
|---|---|
| **Üst çubuk** | Solda programın ve açık dosyanın adı. Sağda **Dosya** menüsü, **Örnekler**, **Yeni soru**, **?** (yardım) ve tema seçici (açık, koyu, Windows'un ayarına uy). |
| **Sol şerit** | Beş eleman kategorisi: **Pasif**, **Kaynak**, **Bağımlı**, **Anahtar**, **Ölçüm**. Birine tıklayınca çizim alanının sol üstünde o kategorinin eleman listesi açılır. |
| **Orta alan** | Devreyi çizdiğiniz ızgaralı alan. Altında yüzen araç çubuğu: **Tel çiz**, geri al, yinele, uzaklaştır, yakınlaştırma oranı (tıklayınca %100), yakınlaştır, **Sığdır**. |
| **Sağ panel** | Yöntem listesi ve **▶ Çöz** düğmesi (F5). Altında devrenin DC mi AC mi olduğu ve çözücünün durumu; gerektiğinde **+ terminal** / **− terminal**, **Frekans**, **Hedef cos φ**, AC devrelerde **Sonuçlar: Etkin / Tepe**; en altta **Alıştırma modu**. Çözümden sonra **Anlatım** ve **Sonuçlar** sekmeleri, en sonda **Yapay zekâya sor**. Panelin genişliğini aradaki çizgiyi sürükleyerek değiştirebilirsiniz. |
| **Alt satır** | Durum satırı: son işlemin sonucu ("Çözüldü — 4 düğüm, 8 adım" gibi). |

Program kapanırken pencerenin boyutunu ve yerini hatırlar; bir sonraki açılışta aynı yerde açılır.

İlk açılışta kısa bir tanıtım çıkar. **?** düğmesinden **Tanıtımı göster**, **Uygulamayı gezdir** (pencerenin bölümlerini tek tek gösteren tur), **Kısayollar** ve **Hakkında**'yı istediğiniz zaman açabilirsiniz.

## İlk devreyi çözelim

Örnek olarak 12 V'luk bir kaynak ile 1 kΩ ve 2 kΩ'luk iki dirençten oluşan bir gerilim bölücü kuralım.

1. **Elemanları yerleştirin.** Soldaki şeritte **Kaynak**'a tıklayın, açılan listeden **DC gerilim kaynağı**'nı seçin. Eleman farenin ucuna yapışır; çizim alanında istediğiniz yere tıklayıp bırakın. Aynı şekilde **Pasif** listesinden iki **Direnç** yerleştirin. Bırakmadan önce **R** tuşuyla döndürebilir, **Esc** ile (ya da sağ tıklayarak) vazgeçebilirsiniz.
2. **Değerleri girin.** Elemana çift tıklayın, açılan pencereye değeri yazın: kaynağa `12`, dirençlere `1k` ve `2k`. Değer yazımının ayrıntıları için [Elemanlar ve Çizim](Elemanlar-ve-Çizim) sayfasına bakın.
3. **Telleri çizin.** Bir elemanın **ucuna** tıklayın, sonra bağlanacak uca tıklayın. Yolda boş bir yere tıklarsanız tel orada köşe yapar. **Esc** tel çizimini iptal eder.
4. **Toprak (GND) ekleyin.** **Kaynak** listesindeki **Toprak (GND)**'u devrenin alttaki ortak teline bağlayın. Gerilimler toprağa göre ölçülür; toprak yoksa çözümde sağ panelde uyarı çıkar.
5. **Yöntemi seçip çözün.** Sağ paneldeki yöntem listesinden **Düğüm Gerilimleri**'ni seçin ve **▶ Çöz**'e ya da **F5**'e basın.
6. **Anlatımı okuyun.** **Anlatım** sekmesinde çözüm, adım adım ilerleyen bir zincir olarak yazılır. Bir adımın başlığına tıklayınca adım açılır; **Tümünü aç** hepsini açar; panelin altındaki **Önceki** / **Sonraki** ile adım adım ilerlersiniz. Düğüm gerilimleri ve eleman akımları devrenin üzerinde de görünür. **Sonuçlar** sekmesinde bütün değerler tablo hâlindedir.

Çözdükten sonra devreyi değiştirirseniz panelde "Devre değişti" uyarısı çıkar; sonuçları güncellemek için yeniden **▶ Çöz**'e basın.

Yöntem listesinde şunlar vardır: Düğüm Gerilimleri, Thevenin Eşdeğeri, Norton Eşdeğeri, Çevre Akımları, Süperpozisyon, Millman, Karşıtlık, Kaynak Dönüşümü, Geçici Durum (Anahtar), Güç ve Güç Katsayısı, Rezonans, Transformatör, Üç Faz. Her birinin kendi sayfası [ana sayfada](Home) listelenmiştir.

## Örnekler

Kendiniz çizmeden denemek için üst çubuktaki **Örnekler** düğmesine basın. Çizim alanı boşken ortada görünen **Örnek devre aç** düğmesi de aynı listeyi açar. Hazır devreler şunlardır:

| Örnek (menüdeki adı) | Açılınca seçilen yöntem |
|---|---|
| DC Gerilim Bölücü | Düğüm Gerilimleri |
| DC Merdiven Devre (Thevenin) | Thevenin Eşdeğeri |
| AC RC Alçak Geçiren Filtre | Düğüm Gerilimleri (AC) |
| AC RL Seri Devre (Güç) | Düğüm Gerilimleri (AC); güç üçgeni için **Güç ve Güç Katsayısı**'nı seçin |
| Akım Kaynaklı İki Gözlü Devre (Çevre Akımları) | Çevre Akımları |
| İki Kaynaklı Devre (Süperpozisyon) | Süperpozisyon |
| Wheatstone Köprüsü (Thevenin, Δ-Y) | Thevenin Eşdeğeri |
| Millman: Üç Paralel Kaynak | Millman |
| Merdiven Devre (Kaynak Dönüşümü) | Kaynak Dönüşümü |

Örnek açılınca bu yöntem kendiliğinden seçilir; başka bir yöntem seçip aynı devreyi onunla da çözebilirsiniz.

## Yeni soru

Üst çubuktaki **Yeni soru** düğmesi bir menü açar:

- **Yeni soru üret:** altında soru türleri: Rastgele (her tür), Düğüm gerilimleri (DC), Çevre akımları (DC), Thevenin eşdeğeri, Norton eşdeğeri, Süperpozisyon, AC devre (fazör).
- **Soru koduyla aç…**: öğretmeninizin verdiği 4 haneli kodu yazarsınız.

Üretilen her sorunun 4 haneli bir **soru kodu** vardır; aynı kod her bilgisayarda aynı devreyi ve aynı değerleri açar. Soru açılınca **Alıştırma modu** kendiliğinden açılır ve sonuçlar gizli kalır. Ayrıntılar: [Alıştırma Modu](Alıştırma-Modu).

## Dosya menüsü: kaydetme, açma, yazdırma

Üst çubuktaki **Dosya** menüsünde şunlar vardır: **Yeni**, **Aç…**, **Kaydet**, **Farklı kaydet…**, **Yazdır / PDF**, son açtığınız dosyalar (**Son açılanlar**), **Netlist oluştur** ve **Temizle**.

| İşlem | Nasıl? |
|---|---|
| Yeni (boş) devre | **Ctrl+N** ya da **Dosya → Yeni** |
| Aç | **Ctrl+O** ya da **Dosya → Aç…**. Kurulumda ilişkilendirmeyi seçtiyseniz `.devre` dosyasına çift tıklamak da yeterlidir. Program zaten açıksa dosya açık pencerede açılır; ikinci bir pencere açılmaz. |
| Son açılanlar | Daha önce dosya açtıysanız **Dosya** menüsünde **Son açılanlar** başlığının altında son açtığınız en çok 8 dosya listelenir; birine tıklayınca açılır. |
| Kaydet | **Ctrl+S** ya da **Dosya → Kaydet**. Devre `.devre` dosyası olarak saklanır (seçtiğiniz yöntem ve uçlar da kaydedilir). |
| Farklı kaydet | **Ctrl+Shift+S** ya da **Dosya → Farklı kaydet…** |
| Yazdır / PDF | **Ctrl+P** ya da **Dosya → Yazdır / PDF** (önce devreyi çözün). Çizim ve adım adım çözüm yazdırılır; zaman grafiği, rezonans eğrisi ve güç üçgeni varsa onlar da baskıya girer. Windows'un "Microsoft Print to PDF" yazıcısını seçerek PDF olarak kaydedebilirsiniz. Alıştırma modundayken cevapsız bir **alıştırma yaprağı** çıkar. |

Kaydedilmemiş bir değişiklik varken başka bir devre açarsanız ya da programı kapatırsanız program önce kaydetmek isteyip istemediğinizi sorar.

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
- [Klavye Kısayolları](Klavye-Kısayolları)
- [Alıştırma Modu](Alıştırma-Modu)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
