## Kurulum ve kullanım

### "Windows kişisel bilgisayarınızı korudu" uyarısı çıktı. Ne yapmalıyım?
Program ücretsiz olduğu için pahalı bir dijital imza sertifikasıyla imzalanmamıştır; Windows imzasız programlarda bu uyarıyı verir. **Ek bilgi**'ye tıklayıp **Yine de çalıştır**'a basın. Kaynak kodun tamamı GitHub'da açıktır.

### İndirdiğim dosyanın değiştirilmediğinden nasıl emin olurum?
Her sürümün notlarında kurulum dosyasının **SHA-256** kodu yazar. Dosyanın bulunduğu klasörde PowerShell açıp şunu çalıştırın ve çıkan kodu sürüm notlarındakiyle karşılaştırın:

```
Get-FileHash .\DevreAnalizi-Kurulum-2.1.0.exe
```

Dosya adındaki sürüm numarasını indirdiğiniz sürüme göre değiştirin.

### İnternet gerekir mi?
Hayır. Çizim, çözüm, anlatım ve alıştırma tamamen internetsiz çalışır. İnternet yalnızca yeni sürümü indirirken ve isterseniz [yapay zekâ yardımcısını](Yapay-Zekâ-Yardımcısı) kurarken gerekir.

### Okul bilgisayarına kurabilir miyim?
Evet. Kurulum **yönetici izni istemez** ve "yalnızca ben mi, tüm kullanıcılar mı" diye sormaz; yalnızca sizin kullanıcı hesabınıza kurulur.

### Yeni sürümü nasıl kurarım?
Yeni kurulum dosyasını indirip çalıştırın; eski sürümün üzerine kurulur. Kaydettiğiniz devreler ve ayarlarınız korunur.

### Devrelerim ve ayarlarım nerede saklanır?
- Devreler, kaydederken seçtiğiniz klasörde `.devre` dosyası olarak durur.
- Ayarlar (tema, panel genişliği, pencerenin boyutu ve yeri, son açılan dosyalar vb.): `%AppData%\CircuitAnalyzer\settings.json`

### Programı kaldırınca her şey silinir mi?
Program **Ayarlar → Uygulamalar** (ya da Denetim Masası) üzerinden kaldırılır. Kaydettiğiniz `.devre` dosyalarına dokunulmaz. Ayar dosyası da yerinde kalır; böylece programı yeniden kurarsanız ayarlarınız geri gelir. Ayarları da silmek isterseniz Dosya Gezgini'nin adres çubuğuna `%AppData%` yazıp Enter'a basın ve açılan klasördeki **CircuitAnalyzer** klasörünü silin.

### Bir `.devre` dosyasına çift tıkladım ama yeni pencere açılmadı.
Program zaten açıksa dosya **açık olan pencerede** açılır; aynı anda iki Devre Analizi penceresi çalışmaz. Açık devrede kaydedilmemiş bir değişiklik varsa program önce kaydetmek isteyip istemediğinizi sorar.
## Çözüm ve sonuçlar

### Çöz'e basınca toprak (GND) olmadığı uyarısı çıkıyor.
Gerilim iki nokta arasındaki farktır; programın her düğüme gerilim yazabilmesi için 0 V kabul edilen bir referans gerekir. Soldaki şeritte **Kaynak** listesinden **Toprak (GND)** ekleyip devrenin bir düğümüne (genellikle en alttaki ortak tele) bağlayın.

### "Bu devrenin tek bir çözümü yok" yazıyor. Ne yapmalıyım?
Program, çözemediği devrede sorunlu elemanları **adlarıyla** söyler ve altına **"Ne yapabilirsiniz"** önerileri yazar. En sık üç neden:
- **Kısa devre edilmiş gerilim kaynağı:** kaynağın iki ucu aynı düğüme bağlıdır. Uçlarından birini doğru düğüme bağlayın; tel olacaksa kaynağı kaldırın.
- **Gerilim kaynakları paralel ya da halkada:** iki kaynak doğrudan paralel bağlıdır ya da kaynaklar (DC'de bobinler de) arada direnç olmadan kapalı bir halka kurar. Kaynaklardan birini çıkarın ya da araya küçük bir direnç koyun.
- **Toprağa (GND) yolu olmayan bölüm:** örneğin seri bağlı iki akım kaynağının ortasındaki düğüm. Akım kaynağı gerilim belirlemez; bölümü bir elemanla toprağa bağlayın ya da akım kaynağına paralel bir direnç ekleyin.

Bir elemanın **bir ucu hiçbir yere bağlı değilse** devre yine çözülür, ama durum satırında ⚠ uyarısı çıkar: o eleman akım taşımaz ve büyük olasılıkla bir tel eksiktir.

### Panelde "Çözücü kapandı" ya da "Çözüm zamanında bitmedi" yazıyor.
Devreleri çözen program parçası beklenmedik biçimde kapanmış ya da zamanında cevap verememiş demektir. Sağ paneldeki hata kartında bulunan **Yeniden dene** düğmesine basın; çözücü yeniden başlar. Çizdiğiniz devre yerinde kalır, sonra yeniden **▶ Çöz**'e basabilirsiniz. Sorun sürerse bir virüs koruma programı çözücüyü engelliyor olabilir; Devre Analizi'ni yeniden kurmayı deneyin.

### Çöz'e basınca "Büyük devre" diye soruyor.
AC devrelerde eleman sayısı arttıkça çözüm çok uzar. Devrede **85 ya da daha fazla** eleman varsa (toprak, ölçüm probu ve bağlantı noktaları sayılmaz) program çözmeden önce sorar: çözüm **yaklaşık 2 dakika** sürebilir, hatta bu sürede bitmeyebilir. **Çöz** derseniz durum satırında geçen süre görünür; **Vazgeç** derseniz çözülmez. Devreyi küçültmek çözümü hızlandırır. DC devrelerde bu uyarı çıkmaz.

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
Bazı yöntemler her devreye uymaz. Örneğin Millman tam iki ana düğüm ister, Geçici Durum tek bir kondansatör ya da bobin ister, Rezonans yalnızca seri, paralel ve seri R + paralel LC devreleri içindir. Program bu durumda sebebini yazar ve aynı sonuçları başka bir yoldan (genellikle Düğüm Gerilimleri) anlatır. Hangi durumlarda uygulanamadığı, yöntemlerin kendi sayfalarında anlatılır.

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
