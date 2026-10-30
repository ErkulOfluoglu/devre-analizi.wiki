## Kurulum ve kullanım

### "Windows kişisel bilgisayarınızı korudu" uyarısı çıktı. Ne yapmalıyım?
Program ücretsiz olduğu için pahalı bir dijital imza sertifikasıyla imzalanmamıştır; Windows imzasız programlarda bu uyarıyı verir. **Ek bilgi**'ye tıklayıp **Yine de çalıştır**'a basın. Kaynak kodun tamamı GitHub'da açıktır.

### İndirdiğim dosyanın değiştirilmediğinden nasıl emin olurum?
Her sürümün notlarında kurulum dosyasının **SHA-256** kodu yazar. Dosyanın bulunduğu klasörde PowerShell açıp şunu çalıştırın ve çıkan kodu sürüm notlarındakiyle karşılaştırın:

```
Get-FileHash .\DevreAnalizi-Kurulum-1.3.1.exe
```

### İnternet gerekir mi?
Hayır. Çizim, çözüm, anlatım ve alıştırma tamamen internetsiz çalışır. İnternet yalnızca yeni sürümü indirirken ve isterseniz [yapay zekâ yardımcısını](Yapay-Zekâ-Yardımcısı) kurarken gerekir.

### Okul bilgisayarına kurabilir miyim?
Evet. Kurulum **yönetici izni istemez**; yalnızca sizin kullanıcı hesabınıza kurulur.

### Yeni sürümü nasıl kurarım?
Yeni kurulum dosyasını indirip çalıştırın; eski sürümün üzerine kurulur. Kaydettiğiniz devreler ve ayarlarınız korunur.

### Devrelerim ve ayarlarım nerede saklanır?
- Devreler, kaydederken seçtiğiniz klasörde `.devre` dosyası olarak durur.
- Ayarlar (tema, panel genişliği vb.): `%AppData%\CircuitAnalyzer\settings.json`

## Çözüm ve sonuçlar

### Çöz'e basınca "Toprak (GND) referans noktası yok" uyarısı çıkıyor.
Gerilim iki nokta arasındaki farktır; programın her düğüme gerilim yazabilmesi için 0 V kabul edilen bir referans gerekir. Soldan **Toprak (GND)** ekleyip devrenin bir düğümüne (genellikle en alttaki ortak tele) bağlayın.

### Bir akım negatif çıktı. Hata mı?
Hayır. Akımın yanında okuduğu yön yazar, ör. "2 mA (1→2)": akım düğüm 1'den düğüm 2'ye akıyor demektir. Negatif bir değer, akımın gerçekte yazılan yönün tersine aktığını gösterir: "−2 mA (1→2)" ile "2 mA (2→1)" aynı şeydir. Negatif düğüm gerilimi ise o düğümün topraktan daha düşük potansiyelde olduğunu gösterir.

### Virgül mü kullanmalıyım, nokta mı?
İkisi de olur: `4,7k` ile `4.7k` aynıdır. Program sonuçları Türkçe yazımla, ondalık virgülle gösterir (12,5 V). Binlik ayırıcı kullanmayın; bin için `1k` yazın.

### "1M" yazdım, ne anlaşılır?
Büyük **M** mega (1 000 000), küçük **m** mili (0,001) demektir. 1 MΩ için `1M` ya da `1meg`, 1 mA için `1m` yazın.

### Kondansatöre "100" yazdım, 100 F mı oldu?
Hayır. Kondansatörün değer kutusu **µF** cinsindendir; `100` = 100 µF. Bobinin kutusu **mH** cinsindendir. Önek yazarsanız (`100n`, `47m`) program kendisi çevirir. Bkz. [Elemanlar ve Çizim](Elemanlar-ve-Çizim#değer-nasıl-yazılır).

### Kitapta gerilim "U" ile yazılıyor, programda "V".
İkisi aynı büyüklüktür (U = V). Program V kullanır; geçici durum anlatımında kitaplardaki U gösterimi de hatırlatılır.

### AC'de değerler tepe değer mi, etkin değer mi?
İkisi de olur. Kaynağa girerken **Değer türü**'nden, sonuçlar için sağ paneldeki **Sonuçlar: Etkin / Tepe** düğmesinden seçersiniz; varsayılan etkindir. Eski sürümlerde kaydedilen dosyalar tepe olarak açılır. Ayrıntılar: [Etkin ve Tepe Değer](Etkin-ve-Tepe-Değer).

### Fazör modunda "frekans yok" uyarısı alıyorum.
Artık fazör modundaki kaynak penceresinde de **Frekans** kutusu vardır (varsayılan 50 Hz). İki fazör kaynağa farklı frekans verirseniz sağ paneldeki Frekans kutusuna ortak frekansı yazın ya da kaynakları Fiziksel moda alıp Süperpozisyon seçin.

### Seçtiğim yöntem uygulanamadı diyor.
Bazı yöntemler her devreye uymaz. Örneğin Millman tam iki ana düğüm ister, Geçici Durum tek bir kondansatör ya da bobin ister, Rezonans yalnızca seri, paralel ve seri R + paralel LC devreleri içindir. Program bu durumda sebebini yazar ve aynı sonuçları başka bir yoldan (genellikle Düğüm Gerilimleri) anlatır. Her yöntemin sayfasında "Uygulanamadığında" bölümü vardır.

### Ders kitabımdaki bir soruyu çözdürebilir miyim?
Evet: devreyi çizip istediğiniz yöntemle çözdürebilirsiniz. Programın içinde hiçbir ders kitabının sorusu, metni ya da şekli yoktur; yalnızca sizin çizdiğiniz devreyi çözer.

## Proje

### Program ücretsiz mi?
Evet, tamamen ücretsizdir ve [MIT Lisansı](https://github.com/ErkulOfluoglu/devre-analizi/blob/main/LICENSE) ile dağıtılır: kullanabilir, kopyalayabilir, okul bilgisayarlarına kurabilir, kaynak kodunu inceleyip değiştirebilirsiniz.

### Kişisel veri topluyor mu?
Hayır. Program internete bağlanmaz; reklam, hesap ve takip yoktur.

### Hata buldum ya da bir önerim var.
[Issues](https://github.com/ErkulOfluoglu/devre-analizi/issues) sayfasından yeni bir kayıt açın. Devreyi `.devre` dosyası olarak eklerseniz sorunu bulmak çok kolaylaşır.

## İlgili sayfalar

- [Başlarken](Başlarken)
- [Elemanlar ve Çizim](Elemanlar-ve-Çizim)
- [Alıştırma Modu](Alıştırma-Modu)
