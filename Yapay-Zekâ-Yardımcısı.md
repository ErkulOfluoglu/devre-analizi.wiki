Çözümle ilgili sorularınızı Türkçe sorabileceğiniz bir yardımcıdır: "Bu akım neden negatif çıktı?", "Thevenin direncini bulurken kaynakları neden sıfırladık?" gibi.

**Tamamen isteğe bağlıdır.** Program çözme, anlatım ve alıştırma işlerinin hepsini yapay zekâ olmadan, internetsiz yapar.

![İsteğe bağlı yapay zekâ kurulumu](https://github.com/ErkulOfluoglu/devre-analizi/raw/main/docs/ekran/04-yapay-zeka.png)

## Nasıl çalışır?

- Yardımcı **sizin bilgisayarınızda** çalışır: ücretsiz **Ollama** programı ve Google'ın açık modeli **Gemma 4** ile. Sorularınız hiçbir yere gönderilmez.
- Yardımcı, devrenizi ve programın ürettiği doğrulanmış adım adım çözümü bilir; cevabını buna göre verir.
- Çözümden sonra sonuç panelindeki **Yapay zekâya sor (isteğe bağlı)** kutusunu açıp sorunuzu yazın, Enter'a basın.

## Kurulum

Terminal açmanız gerekmez; her şey programın içinden yapılır. **Yapay zekâya sor** kutusu, yardımcı kurulu değilse kurulum ekranını gösterir:

1. **Ollama programı:** **Ollama'yı indir** düğmesi resmi indirme sayfasını tarayıcıda açar. İndirip her program gibi kurun (İleri, İleri, Bitir).
2. **Yapay zekâ modeli:** Program Ollama'yı bulunca **Modeli indir** düğmesi açılır. Model ilerleme çubuğuyla iner; bu sırada programı kullanmaya devam edebilirsiniz.

İnternet yalnızca bu iki indirme için gerekir. Sonrasında yardımcı da internetsiz çalışır.

**Ollama kurulu ama kapalıysa** kurulum ekranında **Başlat** düğmesi çıkar; bu düğme bilgisayarınızda kurulu olan Ollama'yı açar. Böyle açılan Ollama, Devre Analizi'ni kapattıktan sonra da açık kalır (Ollama'yı kendiniz açmışsınız gibi). Kapatmak isterseniz genellikle görev çubuğunun sağındaki Ollama simgesinden kapatabilirsiniz.

## Hangi model? (bellek)

Program bilgisayarınızın belleğine (RAM) bakıp uygun modeli kendisi önerir:

| Bellek (RAM) | Model | Diskte kapladığı yer |
|---|---|---|
| 16 GB ve üstü | gemma4:e4b | yaklaşık 7 GB |
| 8–16 GB | gemma4:e2b | yaklaşık 5 GB |
| 8 GB'tan az | önerilmez | — |

8 GB'ın altında program uyarır; yine de kurup deneyebilirsiniz ama yavaş çalışabilir.

## Çalıştığı yer: ekran kartı, işlemci, NPU

Yardımcı kutusundaki **Çalıştığı yer** listesinden yapay zekânın bilgisayarınızın hangi parçasında çalışacağını seçersiniz:

| Seçenek | Ne yapar? |
|---|---|
| **Otomatik** | En hızlısını kendisi seçer; parantez içinde bu bilgisayarda hangisini seçtiği yazar, ör. "Otomatik (ekran kartı)". Çoğu kişi için en iyisi budur. |
| **Ekran kartı** | Ollama ekran kartını kullanır; bir cevap genelde yarım dakikadan kısa sürer. Uygun ekran kartı yoksa seçilemez. |
| **İşlemci** | Her bilgisayarda çalışır ama en yavaşıdır; bir cevap 1 dakikayı bulabilir. Çalışırken bilgisayar yavaşlayabilir. |
| **NPU** | Yalnızca yapay zekâ işlemcisi (NPU) olan AMD Ryzen AI bilgisayarlarda, ayrıca kurulan **FastFlowLM** programıyla çalışır (aşağıda). İşlemci ve ekran kartı boş kalır. |

Seçilemeyen seçeneklerin altında sebebi yazar. Seçiminiz hatırlanır; bir sonraki açılışta o seçenek kullanılamıyorsa program **Otomatik**'e döner.

Cevap geldikten sonra listenin yanındaki **Şu an:** satırı modelin gerçekte nerede çalıştığını söyler: "Şu an: ekran kartında", "Şu an: işlemcide", "Şu an: NPU'da" gibi. Model ekran kartının belleğine sığmazsa bir kısmı ekran kartında, kalanı işlemcide çalışabilir; satır bunu da yazar.

### İşlemcinin içindeki (tümleşik) ekran kartı

NVIDIA kartlarını ve ayrı takılan AMD ya da Intel kartlarını Ollama kendiliğinden kullanır. Ayrı ekran kartı olmayan pek çok dizüstü bilgisayarda ise ekran kartı işlemcinin içindedir (**tümleşik** kart); Ollama bu kartı ancak özel bir ayarla açılırsa kullanır.

Böyle bir bilgisayarda **Ekran kartı**'nı seçerseniz program önce size sorar:

- **Yeniden başlat** derseniz program Ollama'yı kapatıp ekran kartı ayarıyla yeniden açar.
- Bu ayar yalnızca Devre Analizi açıkken geçerlidir. Programı kapatınca Ollama eski hâline döner: önceden açıksa eskisi gibi yeniden açılır, kapalıysa kapalı kalır. Windows ayarlarınız değişmez.
- Bir model indirilirken Ollama yeniden başlatılmaz; indirme bitince ya da iptal edilince yeniden deneyin.
- **Vazgeç** derseniz seçim **Otomatik**'e döner.
- Yeniden başlatma olmazsa program bunu söyler; **İşlemci** ile devam edebilirsiniz.

### NPU (isteğe bağlı, FastFlowLM ile)

Bazı yeni AMD Ryzen AI bilgisayarlarda (Ryzen AI 300 serisi ve sonrası) yapay zekâ için ayrı bir işlemci, **NPU**, bulunur. Yardımcı bu NPU'da da çalışabilir; bunun için ücretsiz **[FastFlowLM](https://github.com/ROCm/FastFlowLM)** programı gerekir.

- **FastFlowLM, Devre Analizi ile birlikte gelmez** ve program onu sizin yerinize indirmez ya da kurmaz. İsterseniz kendi sayfasından indirip kurun ve FastFlowLM'in kendi talimatlarıyla **gemma4-it:e4b** (ya da daha küçük **gemma4-it:e2b**) modelini indirin.
- Kurulum bitince **Çalıştığı yer** listesinde **NPU** seçilebilir hâle gelir. Program, NPU'nun ve modelin hazır olup olmadığını FastFlowLM'e sorarak anlar; hazır değilse sebebini listede yazar.
- NPU kullanılabiliyorsa **Otomatik** de NPU'yu seçer. NPU seçiliyken (ya da Otomatik NPU'yu seçtiğinde) program FastFlowLM'i kendisi açar ve kendi açtığı FastFlowLM'i kapanırken kapatır. Otomatik seçiliyken FastFlowLM açılamazsa yardımcı Ollama ile devam eder.
- Bellek dolmasın diye aynı anda yalnızca **bir model** bellekte tutulur: NPU'ya geçince Ollama'daki model bellekten çıkarılır, Ollama'ya dönünce NPU'daki model kapatılır.

## Sayılar denetlenir

Küçük dil modelleri hesap yaparken sayı uydurabilir. Bu yüzden program, yardımcının cevabındaki her sayıyı (birimi ve önekiyle) kesin çözümle karşılaştırır:

- Bütün sayılar çözümle uyuşuyorsa cevabın altında **"Sayılar çözümle doğrulandı"** yazar.
- Uyuşmayan sayılar varsa **"Şu sayılar programın çözümüyle doğrulanamadı, dikkatli olun"** notuyla listelenir.
- **Alıştırma modundayken** bir sorunun cevabını veren sayılar **■■** ile gizlenir; yardımcı cevabı söyleyemez, yalnızca yol gösterir.

"2 düğüm", "1. adım" gibi sayma sayıları ve R1, V2 gibi eleman adları denetlenmez.

> Yine de küçük modeller kavramsal hata yapabilir. **Yardımcıyı bir öğretmen yerine değil, ipucu veren bir arkadaş gibi kullanın.** Kesin cevap her zaman **Anlatım** sekmesindedir.

## Lisanslar

Ollama (MIT), Gemma 4 (Apache 2.0) ve FastFlowLM programla birlikte dağıtılmaz; kurarsanız kendi lisans koşulları geçerlidir. FastFlowLM'in programı MIT lisanslıdır; NPU'da çalışan parçaları ise kaynak kodu açık olmayan, ücretsiz kullanılabilen ayrı bir lisansla (FastFlowLM NPU Binary License) gelir; ticari kullanım koşulları o lisansın metnindedir.

## İlgili sayfalar

- [Alıştırma Modu](Alıştırma-Modu)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
