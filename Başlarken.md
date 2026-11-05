## Kurulum

1. [Releases](https://github.com/ErkulOfluoglu/devre-analizi/releases/latest) sayfasından `DevreAnalizi-Kurulum-x.y.z.exe` dosyasını indirin.
2. Dosyaya çift tıklayın. Kurulum **yönetici izni istemez**; yalnızca sizin kullanıcı hesabınıza kurulur. Bu yüzden okul bilgisayarlarında da çalışır.
3. Kullanım koşullarını okuyup kabul edin. İsterseniz iki ek seçeneği işaretleyin: **masaüstüne kısayol** ve **.devre dosyalarını Devre Analizi ile aç**. Sonra **Kur**'a basın.

Python ya da başka bir program kurmanız gerekmez; her şey kurulum dosyasının içindedir. Önceki bir sürüm kuruluysa üzerine kurulur; kaydettiğiniz devreler ve ayarlarınız korunur.

> **"Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa:** Program ücretsiz olduğu için pahalı bir dijital imza sertifikasıyla imzalanmamıştır; Windows bu yüzden uyarır. **Ek bilgi → Yine de çalıştır**'a basabilirsiniz. Dosyanın değiştirilmediğinden emin olmak isterseniz sürüm notlarındaki SHA-256 koduyla karşılaştırabilirsiniz (bkz. [SSS](Sıkça-Sorulan-Sorular)).

**Sistem gereksinimleri:** Windows 10 veya 11 (64 bit), yaklaşık 250 MB boş disk alanı. İnternet gerekmez.

## Pencere nasıl düzenlenmiş?

![Program penceresi: solda eleman şeridi, ortada çizim alanı, sağda çözüm kâğıdı](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/01-cozum.png)

| Bölüm | Ne var? |
|---|---|
| **Üst çubuk** | **Dosya** menüsü (Aç, Son açılanlar, Kaydet, Yazdır / PDF, Netlist oluştur, Temizle), **Örnekler**, **Yeni soru**, **?** (tanıtım ve tur) ve tema seçici: ☀ açık, ☾ koyu, 🖥 Windows'a uy. |
| **Sol şerit** | Beş eleman kategorisi: **Pasif**, **Kaynak**, **Bağımlı**, **Anahtar**, **Ölçüm**. Birine tıklayınca elemanları çizim alanının üstünde açılır; elemanı seçince liste kapanır. |
| **Orta alan** | Devreyi çizdiğiniz noktalı alan. Altta **Tel çiz**, geri al / yinele ve yakınlaştırma düğmeleri. |
| **Sağ panel** | Tek bir kâğıt: en üstte yöntem kutusu ve **Çöz** düğmesi, AC devrelerde Frekans ve **Sonuçlar: Etkin / Tepe**, **Alıştırma modu** anahtarı; altında **Anlatım** ve **Sonuçlar**, en sonda yapay zekâ kutusu. Panelin genişliğini aradaki çizgiyi sürükleyerek değiştirebilirsiniz. |
| **Alt satır** | Durum çubuğu: son işlemin sonucu ("Çözüldü — 4 düğüm, 8 adım" gibi). |

İlk açılışta kısa bir tanıtım ve uygulama turu çıkar. İstediğiniz zaman **?** düğmesinden yeniden açabilirsiniz.

## İlk devreyi çözelim

Örnek olarak 12 V'luk bir kaynak ile 1 kΩ ve 2 kΩ'luk iki dirençten oluşan bir gerilim bölücü kuralım.

1. **Elemanları yerleştirin.** Soldaki şeritte **Kaynak**'a, açılan listede **DC gerilim kaynağı**'na tıklayın; eleman farenin ucuna yapışır. Çizim alanında istediğiniz yere tıklayıp bırakın. Aynı şekilde iki **Direnç** yerleştirin. Yerleştirmeden önce **R** tuşuyla döndürebilir, **Esc** ile vazgeçebilirsiniz.
2. **Değerleri girin.** Elemana çift tıklayın, açılan pencereye değeri yazın: kaynağa `12`, dirençlere `1k` ve `2k`. Değer yazımının ayrıntıları için [Elemanlar ve Çizim](Elemanlar-ve-Çizim) sayfasına bakın.
3. **Telleri çizin.** Bir elemanın **ucuna** tıklayın, sonra bağlanacak uca tıklayın. Yolda boş bir yere tıklarsanız tel orada köşe yapar.
4. **Toprak (GND) ekleyin.** Gerilimler toprağa göre ölçülür; toprak eklenmezse program uyarır.
5. **Yöntemi seçip çözün.** Sağ panelden yöntemi seçin (ör. **Düğüm Gerilimleri**) ve **Çöz**'e ya da **F5**'e basın.
6. **Anlatımı okuyun.** **Anlatım** sekmesinde çözüm numaralı adımlardan oluşan bir zincirdir. Kapalı adımda başlık ve kısa bir özet (ör. "V₂ = 8 V") görünür; başlığa tıklayınca adım açılır. Alttaki **Önceki / Sonraki** adımlar arasında gezdirir, **Tümünü aç** bütün adımları birden açar. Düğüm gerilimleri ve eleman akımları devrenin üzerinde de görünür. **Sonuçlar** sekmesinde bütün değerler tablo hâlindedir.
7. **Akımı izleyin.** Çözümden sonra tellerde akımın gerçek yönünde soluk bir ışık akar. Bir elemana tıklayınca onun kolu parlar ve yanında akımını, yönünü, uçlarındaki gerilimi, gücünü ve (DC'de) düğümdeki akım dengesini gösteren bir kart açılır. AC devrelerde ışık yavaşlatılmış olarak gidip gelir. Alıştırma modunda sonuçlar gizli olduğu için ışık ve kart görünmez.

## Örnek devreler

Kendiniz çizmeden denemek için üst çubuktaki **Örnekler** düğmesine basın. Hazır devreler şunlardır:

| Örnek | Önerilen yöntem |
|---|---|
| DC Gerilim Bölücü | Düğüm gerilimleri |
| DC Merdiven Devre | Thevenin |
| AC RC Alçak Geçiren Filtre | AC fazör |
| AC RL Seri Devre | AC fazör ve güç |
| Akım Kaynaklı İki Gözlü Devre | Çevre akımları |
| İki Kaynaklı Devre | Süperpozisyon |
| Wheatstone Köprüsü | Thevenin, Δ–Y |
| Üç Paralel Kaynak | Millman |
| Merdiven Devre | Kaynak dönüşümü |

Örnek açılınca önerilen yöntem kendiliğinden seçilir; başka bir yöntem seçip aynı devreyi onunla da çözebilirsiniz.

## Kaydetme, açma, yazdırma

| İşlem | Nasıl? |
|---|---|
| Kaydet | **Ctrl+S** ya da soldaki **Kaydet**. Devre `.devre` dosyası olarak saklanır (seçtiğiniz yöntem ve uçlar da kaydedilir). |
| Farklı kaydet | **Ctrl+Shift+S** |
| Aç | **Ctrl+O** ya da **Dosya → Aç…**. Kurulumda ilişkilendirmeyi seçtiyseniz `.devre` dosyasına çift tıklamak da yeterlidir. |
| Yeni (boş) devre | **Ctrl+N** |
| Yazdır / PDF | **Ctrl+P** ya da soldaki **Yazdır / PDF**. Çizim ve çözüm yazdırılır; Windows'un "Microsoft Print to PDF" yazıcısını seçerek PDF olarak kaydedebilirsiniz. Alıştırma modundayken cevapsız bir **alıştırma yaprağı** çıkar. |

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
- [Klavye Kısayolları](Klavye-Kısayolları)
- [Alıştırma Modu](Alıştırma-Modu)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
