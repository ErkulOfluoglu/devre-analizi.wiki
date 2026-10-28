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

## Hangi model? (bellek)

Program bilgisayarınızın belleğine (RAM) bakıp uygun modeli kendisi önerir:

| Bellek (RAM) | Model | İndirme boyutu |
|---|---|---|
| 16 GB ve üstü | gemma4:e4b | yaklaşık 6,6 GB |
| 8–16 GB | gemma4:e2b | yaklaşık 4,6 GB |
| 8 GB'tan az | önerilmez | — |

8 GB'ın altında program uyarır; yine de kurup deneyebilirsiniz ama yavaş çalışabilir.

## Sayılar denetlenir

Küçük dil modelleri hesap yaparken sayı uydurabilir. Bu yüzden program, yardımcının cevabındaki her sayıyı (birimi ve önekiyle) kesin çözümle karşılaştırır:

- Bütün sayılar çözümle uyuşuyorsa cevabın altında **"Sayılar çözümle doğrulandı"** yazar.
- Uyuşmayan sayılar varsa **"Şu sayılar programın çözümüyle doğrulanamadı, dikkatli olun"** notuyla listelenir.
- **Alıştırma modundayken** bir sorunun cevabını veren sayılar **■■** ile gizlenir; yardımcı cevabı söyleyemez, yalnızca yol gösterir.

"2 düğüm", "1. adım" gibi sayma sayıları ve R1, V2 gibi eleman adları denetlenmez.

> Yine de küçük modeller kavramsal hata yapabilir. **Yardımcıyı bir öğretmen yerine değil, ipucu veren bir arkadaş gibi kullanın.** Kesin cevap her zaman **Anlatım** sekmesindedir.

## Lisanslar

Ollama (MIT) ve Gemma 4 (Apache 2.0) programla birlikte dağıtılmaz; kurarsanız kendi lisans koşulları geçerlidir.

## İlgili sayfalar

- [Alıştırma Modu](Alıştırma-Modu)
- [Sıkça Sorulan Sorular](Sıkça-Sorulan-Sorular)
