## Kurulum

1. [Releases](https://github.com/ErkulOfluoglu/devre-analizi/releases/latest) sayfasından `DevreAnalizi-Kurulum-x.y.z.exe` dosyasını indirin.
2. Dosyaya çift tıklayın. Kurulum **yönetici izni istemez**; yalnızca sizin kullanıcı hesabınıza kurulur. Bu yüzden okul bilgisayarlarında da çalışır.
3. Kullanım koşullarını okuyup kabul edin. İsterseniz iki ek seçeneği işaretleyin: **masaüstüne kısayol** ve **.devre dosyalarını Devre Analizi ile aç**. Sonra **Kur**'a basın.

Python ya da başka bir program kurmanız gerekmez; her şey kurulum dosyasının içindedir. Önceki bir sürüm kuruluysa üzerine kurulur; kaydettiğiniz devreler ve ayarlarınız korunur.

> **"Windows kişisel bilgisayarınızı korudu" uyarısı çıkarsa:** Program ücretsiz olduğu için pahalı bir dijital imza sertifikasıyla imzalanmamıştır; Windows bu yüzden uyarır. **Ek bilgi → Yine de çalıştır**'a basabilirsiniz. Dosyanın değiştirilmediğinden emin olmak isterseniz sürüm notlarındaki SHA-256 koduyla karşılaştırabilirsiniz (bkz. [SSS](Sıkça-Sorulan-Sorular)).

**Sistem gereksinimleri:** Windows 10 veya 11 (64 bit), yaklaşık 250 MB boş disk alanı. İnternet gerekmez.

## Pencere nasıl düzenlenmiş?

![Program penceresi: solda araç kutusu, ortada çizim alanı, sağda analiz paneli](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/01-cozum.png)

| Bölüm | Ne var? |
|---|---|
| **Sol panel** | Elemanlar (pasif elemanlar, kaynaklar, bağımlı kaynaklar, anahtarlar) ve araçlar (Aç, Kaydet, Yazdır / PDF, Tel çiz, Ölçüm probu, Netlist oluştur, Temizle). En altta **Örnek devreler** ve **Yeni soru** düğmeleri. Üstte **?** (tanıtım ve tur) ve tema düğmesi. |
| **Orta alan** | Devreyi çizdiğiniz ızgaralı alan. Üstte geri al / yinele ve yakınlaştırma düğmeleri. |
| **Sağ panel** | Yöntem seçimi, AC devrelerde Frekans ve **Sonuçlar: Etkin / Tepe**, **Alıştırma modu** anahtarı, **Çöz** düğmesi; altında sonuç, yapay zekâ kutusu, **Anlatım** ve **Sonuçlar** sekmeleri. Panelin genişliğini aradaki çizgiyi sürükleyerek değiştirebilirsiniz. |
| **Alt satır** | Durum çubuğu: son işlemin sonucu ("Çözüldü — 4 düğüm, 7 çözüm adımı" gibi). |

İlk açılışta kısa bir tanıtım ve uygulama turu çıkar. İstediğiniz zaman **?** düğmesinden yeniden açabilirsiniz.

## İlk devreyi çözelim

Örnek olarak 12 V'luk bir kaynak ile 1 kΩ ve 2 kΩ'luk iki dirençten oluşan bir gerilim bölücü kuralım.

1. **Elemanları yerleştirin.** Soldan **DC gerilim kaynağı**'na tıklayın; eleman farenin ucuna yapışır. Çizim alanında istediğiniz yere tıklayıp bırakın. Aynı şekilde iki **Direnç** yerleştirin. Yerleştirmeden önce **R** tuşuyla döndürebilir, **Esc** ile vazgeçebilirsiniz.
2. **Değerleri girin.** Elemana çift tıklayın, açılan pencereye değeri yazın: kaynağa `12`, dirençlere `1k` ve `2k`. Değer yazımının ayrıntıları için [Elemanlar ve Çizim](Elemanlar-ve-Çizim) sayfasına bakın.
3. **Telleri çizin.** Bir elemanın **ucuna** tıklayın, sonra bağlanacak uca tıklayın. Yolda boş bir yere tıklarsanız tel orada köşe yapar.
4. **Toprak (GND) ekleyin.** Gerilimler toprağa göre ölçülür; toprak eklenmezse program uyarır.
5. **Yöntemi seçip çözün.** Sağ panelden yöntemi seçin (ör. **Düğüm Gerilimleri**) ve **Çöz**'e ya da **F5**'e basın.
6. **Anlatımı okuyun.** **Anlatım** sekmesinde çözüm adım adım yazılır. Düğüm gerilimleri ve eleman akımları devrenin üzerinde de görünür. **Sonuçlar** sekmesinde bütün değerler tablo hâlindedir.

## Örnek devreler

Kendiniz çizmeden denemek için sol alttaki **Örnek devreler** düğmesine basın. Hazır devreler şunlardır:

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
| Aç | **Ctrl+O** ya da soldaki **Aç…**. Kurulumda ilişkilendirmeyi seçtiyseniz `.devre` dosyasına çift tıklamak da yeterlidir. |
| Yeni (boş) devre | **Ctrl+N** |
| Yazdır / PDF | **Ctrl+P** ya da soldaki **Yazdır / PDF**. Çizim ve çözüm yazdırılır; Windows'un "Microsoft Print to PDF" yazıcısını seçerek PDF olarak kaydedebilirsiniz. Alıştırma modundayken cevapsız bir **alıştırma yaprağı** çıkar. |

## İlgili sayfalar

- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
- [Klavye Kısayolları](Klavye-Kısayolları)
- [Alıştırma Modu](Alıştırma-Modu)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
