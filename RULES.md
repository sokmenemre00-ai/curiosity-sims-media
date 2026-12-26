# Curiosity Sims: video kuralları

Bu kanalın her videosu bu dosyaya göre tasarlanır ve yayından önce sondaki kontrol listesinden geçer.
Amaç tek: izleyici ilk saniyede kaydırmasın, sonucu merak ettiği için sonuna kadar izlesin ve başa sarsın.

Kuralların bir kısmı veriye, bir kısmı türün başarılı kanallarına, bir kısmı tasarım kararına dayanıyor. Her kuralın yanında hangisi olduğu yazıyor: **[veri]**, **[tür]** ya da **[karar]**. Kaynaklar en altta.

---

## 0. Görsel kalite: 3D, sinematik, modern

Emre'nin kuralı (22 Aralık 2026): videolar iki boyutlu, basit ve ilkel görünmeyecek; 3D, sinematik ve çağımıza uygun gelişmiş görsellerle yapılacak. Bu bölüm diğer bütün kurallardan önce gelir. **[karar]**

V1. **Sahne gerçek 3D olarak render edilir.** Düz zemin üstünde düz daireler ya da kareler ana sahne olamaz. Sayaçlar, sorular ve olay yazıları 2D katman olarak üstüne eklenebilir ama cam panel, gölge ya da parlama ile sahneye uyumlu görünür.
V2. **Işık:** en az bir ana ışık ve bir kenar (rim) ışığı, ya da bir HDRI ortam ışığı. Yumuşak gölgeler görünür. Tek düze, gölgesiz ışık yok.
V3. **Malzeme:** fiziksel tabanlı (PBR) malzemeler; parlak, metalik, cam ya da dokulu yüzeyler. Zemin yansıtır ya da dokuludur. Düz, dokusuz tek renk yüzey ana nesnede kullanılmaz.
V4. **Kamera:** hiçbir zaman tamamen sabit değildir; yavaş yaklaşma, yörünge ya da takip hareketi yapar. Her videoda en az 3 kamera kurgusu olur: açılışta genel plan, ortada takip, doruğa yakın plan. Yakın planlarda alan derinliği (bulanık arka plan) açıktır.
V5. **Derinlik ve atmosfer:** ön plan ile arka plan ayrılır (sis, hafif hacimsel ışık ya da vinyet). Renk yönetimi AgX, ışık saçan yüzeylerde hafif parlama (bloom).
V6. **Hareket:** hızlı nesnelerde hareket bulanıklığı (motion blur) açıktır. Hareket fizik gibi görünür: zıplama, yuvarlanma, çarpışma ivmesi.
V7. **Olay efektleri:** eleme, çarpışma ve kazanma anlarında kıvılcım, parçalanma, ışık patlaması ya da şok dalgası gibi 3D efekt olur.
V8. **Görüntü temizliği:** gürültü giderme sonrası karlanma, titreşim ve tırtıklı kenar görünmez. Birbirini izleyen 3 kare yan yana konup titreşim kontrol edilir.
V9. **Stil:** koyu, şık zemin üstünde doygun takım renkleri; "premium ürün render'ı" görünümü. Çocuk oyunu ya da eski flash oyunu görünümü yok.
V10. **Önce önizleme:** son render'dan önce %25 çözünürlükte kısa bir önizleme alınır, kamera ve ışık ona bakılarak düzeltilir.

### Varsayılan üretim yolu (bu ortamda denendi)

- **Araç:** Blender 5.3'ün Python modülü `bpy` (PyPI'dan `python3 -m pip install bpy`), **Cycles, CPU**. 22 Aralık 2026'da bu çalışma ortamında kuruldu ve çalıştı.
- **EEVEE çalışmıyor:** ortamda GPU yok (Vulkan başlatılamadı), EEVEE render'ı çıktı vermedi. Bu yüzden yalnızca Cycles kullanılır.
- **Ölçülen hız** (4 CPU çekirdeği, test sahnesi: 40 parlak top, ışık saçan halka, 2 alan ışığı, alan derinliği, AgX):
  - 1080x1920, 32 örnek, gürültü giderme: kare başına yaklaşık **67 sn**.
  - 720x1280 (%67), 8 örnek, gürültü giderme, en fazla 4 ışık sekmesi: kare başına yaklaşık **11 sn**, gözle görülür kalite farkı yok.
- **Önerilen ayar:** 720x1280'de 8-16 örnekle render, ffmpeg ile `lanczos` ölçekleyerek 1080x1920'ye büyütme, 30 fps. 30 saniyelik bir video 900 kare, yani yaklaşık **2,5-3 saat** render demek. Render arka planda çalıştırılır ve ilerleme takip edilir.
- **Yazılar:** ekran yazıları ve sayaçlar render'dan sonra PIL ya da ffmpeg ile 2D katman olarak keskin biçimde eklenir (V1'e uygun stilde).
- **Fizik:** simülasyon Python'da hesaplanır (sonuç ve seed kontrolü için, kural 10), her nesnenin konumu Blender'da anahtar kareye yazılır. Böylece ekrandaki sonuç simülasyonun gerçek çıktısı olur (kural 50).
- **Test script'i:** `/mnt/project-files/merak-kanali/scripts/test_3d_render.py`.

## 1. İlk kare ve ilk 1 saniye: kaydırmayı durdur

1. **Siyah ekran, logo, fade-in, "hi guys" yok.** İlk kare zaten oyunun kendisi: sahne kurulu, taraflar görünür, bir şey hareket ediyor. **[veri]** Shorts'ta izleyicinin izlemeyi seçip seçmediğini YouTube "Chose to view / Swiped away" olarak ölçüyor; karar ilk anda veriliyor.
2. **Hareket en geç 0,5 saniyede başlar.** Duran bir kare kaydırılır. **[karar]**
3. **Soru ilk karede ekranda.** En fazla 8 kelime, iki satırı geçmez, büyük ve yüksek kontrastlı. Örnek: `Which box hits 1 MILLION first?` **[karar]**
4. **Soru tek cümleyle anlaşılır.** İzleyici neyin yarıştığını, kazanma şartını ve bitiş çizgisini açıklama okumadan anlamalı. **[karar]**

## 2. İlk 3 saniye: tarafını seçtir

5. **İlk 3 saniyede izleyici üç şeyi bilir:** ne yarışıyor, kim nasıl kazanır, kendisi kimi tutacak. **[veri]** İlk 3 saniye Shorts'ta kaydırmanın en çok olduğu yer olarak tarif ediliyor (vidIQ; Opus Clip'in kaynaksız verisine göre bırakanların %50-60'ı burada bırakıyor).
6. **Her videoda izleyicinin kendini koyacağı bir taraf var:** ülke, bayrak, takım, renk, para birimi, hayvan, "sen" ve "arkadaşın". Ekranda açıkça söylenir: `Pick your color`, `Find your country`. **[tür]** Türün en çok izlenen videoları taraf tutturanlar: "100 Countries Marble Race" (Riley Marbles, 10,9 milyon), "If the Ball Hits Your Country, It's Deleted" (Last Ball Lab'ın 1 numarası).
7. **Her 4 videodan en az 1'i ülke veya bayrak temalı.** Çünkü bütün dünyadan izleyici kendi ülkesini arar. **[tür]**
8. **Başlangıç durumu ekranda sayılarla görünür** (kaç top, kaç takım, ne kadar para). Bu, izleyicinin aklına "benimki kaç tur dayanır" sorusunu koyar. **[karar]**

## 3. Sonuç sona kadar belli olmamalı

9. **Kazanan ilk 5 saniyeden tahmin edilemez.** Simülasyon seed'i buna göre seçilir. **[karar]**
10. **Liderlik en az 2 kez el değiştirir ve son el değiştirme videonun son %25'inde olur.** Seed taramasında bu ölçülür, tutmayan seed kullanılmaz. **[karar]**
11. **Bir "underdog" anı olur:** kazanan taraf bir noktada kaybediyor gibi görünür (tek topa düşer, geride kalır). Bu an ekranda söylenir: `YELLOW is down to 1 ball…` **[karar]**
12. **Sonuç hiçbir yerde önceden verilmez:** başlıkta, kapakta, açıklamanın ilk satırında, ilk saniyelerde yok. Kapakta kazanan gösterilmez. **[karar]**
13. **Matematiksel videolarda sezgiye ters bir sonuç seçilir** (ikiye katlanan 1 kuruş gibi). Cevabı herkesin bildiği soru kullanılmaz. **[karar]**

## 4. Açık döngüler: izleyiciye bekleyecek bir şey ver

14. **Bitişe ne kadar kaldığı her an görünür:** kalan sayısı (`REMAINING 7`), gün sayacı, ilerleme çubuğu ya da hedef çizgisi. İzleyici sonun yakın olduğunu bilirse kalır. **[karar]**
15. **Videonun başında bir söz verilir ve videoda tutulur.** Örnek: `Wait for day 25`, `The last 2 get a speed panel`. Tutulmayacak söz verilmez. **[tür]** Türdeki başarılı başlıklar ("Wait for Germany…", "(But Big Countries Get Extra Lives)") izleyiciye bekleyecek bir şey veriyor.
16. **Tek bir merak sorusu kapanınca bir yenisi açılır.** Biri elendiğinde "sıradaki kim?", lider değiştiğinde "geri dönebilir mi?" Ekran yazısı bu soruyu sorar. **[karar]**

## 5. Tırmanış ve kırılma

17. **Video aşamalara bölünür, her 8-10 saniyede bir aşama değişir:** çember daralır, hız artar, kural değişir, oyuncu sayısı yarıya iner. Aşama değişimi ekranda yazılır (`Circle shrinks!`). **[karar]**
18. **Videonun %40-60'ı arasında bir kırılma olur:** beklenmedik bir kural, ani geri dönüş ya da sürpriz eleme. **[karar]**
19. **Gerilim sona doğru artar:** son 2-3 tarafta tempo, ses ve yakınlaştırma yükselir. Final hiçbir zaman ortadaki bölümden sakin olmaz. **[karar]**

## 6. Tempo: ekran hiç durmaz

20. **En geç 2-3 saniyede bir görünür bir şey olur:** eleme, yazı, yakınlaştırma, renk patlaması, sayaç atlaması. 3 saniyeden uzun durgun bölüm yok. **[veri]** İyi performans gösteren Shorts'ta ortalama 2-4 saniyede bir kesme ya da değişim olduğu söyleniyor (Opus Clip, kaynak belirtmiyor).
21. **Ölü zaman kesilir ya da hızlandırılır.** Simülasyonda hiçbir şeyin olmadığı bölümler 1,5-3 kat hızlandırılır ve bu ekranda belirtilir (`x2`). **[karar]**
22. **Olay yazıları en fazla 5 kelime** ve olay anında çıkar, olaydan sonra en fazla 1,5 saniye kalır. **[karar]**

## 7. Ekran yazısı

23. **Bütün ekran yazısı İngilizce.** Basit kelimeler, kısa cümleler. **[karar]** (Emre, 22 Aralık 2026: "İngilizce olsun".)
24. **Para ve sayılar uluslararası biçimde:** `1,000,000`, `$` ya da birimsiz. TL ve Türkçe biçim (`1.000.000`, `%25`) kullanılmaz; yüzde `25%` yazılır. **[karar]**
25. **Okunabilirlik:** 1080 piksel genişlikte en küçük yazı 40 px, ana soru 80 px ve üstü; koyu zeminde açık renk ya da kontur. **[karar]**
26. **Güvenli alan:** önemli hiçbir şey altta yaklaşık 380 px'e (başlık ve açıklama alanı), sağda yaklaşık 140 px'e (beğen, yorum butonları) ve üstte yaklaşık 120 px'e konmaz. **[karar]** Bu sayılar YouTube arayüzünün kapladığı alana göre yaklaşık değerler; yeni videoda telefonda kontrol edilir.
27. **Ses kapalı izlenince de anlaşılır.** Her önemli olay ekranda yazıyla da görünür. **[veri]** Opus Clip ekrana yazılı altyazının izlenmeyi %15-25 artırdığını söylüyor (kaynak belirtmiyor).

## 8. Ses

28. **Ses telifsizdir:** kodla üretilir ya da lisansı belgelenmiş bir kaynaktan gelir. **[karar]**
29. **Her olay türünün kendi sesi var:** çarpışma, eleme, liderlik değişimi, kazanma. Aynı olay hep aynı sesle duyulur, böylece izleyici sesten olayı tanır. **[karar]**
30. **Finalde ses yükselir:** son 5-10 saniyede gerilim tonu, kazanma anında belirgin bir vuruş. **[karar]**
31. **Ses seviyesi yaklaşık -14 LUFS,** patlama yok. **[karar]**

## 9. Final ve başa dönüş

32. **Doruk anı ağır çekim, yakınlaştırma ya da donma ile en fazla 1,5 saniye uzatılır.** Daha uzunu sabrı zorlar. **[karar]**
33. **Kazanan en az 1,5 saniye net görünür,** sonra en fazla 3 saniyelik sonuç kartı gelir (sıralama, şaşırtıcı bir sayı). **[karar]**
34. **Son satır tarafa bağlı bir yorum sorusu:** `Where did your color finish?`, `Which side did you pick?` **[tür]**
35. **"Thanks for watching", abone ol kartı, uzun bitiş ekranı yok.** **[karar]**
36. **Son kare başa bağlanır:** son karenin rengi ve yerleşimi ilk kareye yakın olur ya da son sahne yeni turun başlangıcını gösterir, böylece video kesintisiz döner. **[veri]** Mart 2025'ten beri Shorts'ta her tekrar oynatma yeni bir görüntüleme sayılıyor (vidIQ, Bytecap); Opus Clip tekrar izlemeyi davet eden bir son kare öneriyor.

## 10. Uzunluk

37. **Her video 25-30 saniyedir.** Kuruluş, tırmanış ve final için yeterli ama ölü zamana yer bırakmıyor. **[karar]** (Emre, 26 Aralık 2026.) vidIQ'nun aktardığı 35 milyar görüntülemelik analize göre 13 ve 60 saniyelik Shorts öne çıkıyor; Opus Clip 15-30 saniyeyi öneriyor ama ikisi de "tek doğru süre yok" diyor. Kendi kanalımızın verisi gelince bu aralık güncellenir.
38. **Her saniye bir işe yarar.** Bir bölüm çıkarılınca video anlaşılır kalıyorsa o bölüm çıkarılır. **[karar]**

## 11. Başlık, açıklama, kapak

39. **Başlık bir soru ya da meydan okuma,** konu ve tarafları içerir, sonucu vermez, `#shorts` ile biter. İlk 60 karakter tek başına anlaşılır, toplam en fazla 100 karakter. **[karar]**
40. **Başlıkta küçük bir kural ya da söz denenir:** `…but big countries get extra lives`, `wait for the last 3`. **[tür]**
41. **Açıklama:** 2-3 kısa satır (kurgu + yorum sorusu) ve 3-5 hashtag. **[karar]**
42. **Kapak:** 1080x1920, en fazla 5 kelime, taraflar görünür, kazanan görünmez, küçük boyutta okunur, İngilizce. Videodan bir kare kullanılır ve Türkçe ya da gereksiz yazı kapatılır. **[karar]**

## 12. Çeşitlilik ve YouTube'un tekrar eden içerik kuralı

YouTube 16 Temmuz 2026'da "inauthentic content" kuralını netleştirdi: şablonla kolayca üretilmiş, videodan videoya az fark olan, anlatı yayı olmayan içerik para kazanamıyor ve karar kanal düzeyinde verilebiliyor (TechCrunch, Tubefilter). Bu yüzden:

43. **Her video yeni bir soru sorar.** Aynı soru farklı renkle tekrar yüklenmez. **[veri]**
44. **Aynı ana mekanik (son kalan top, kutu dolumu, yarış pisti vb.) arka arkaya iki videoda kullanılmaz ve son 5 videoda en fazla 1 kez yer alır.** **[karar]**
45. **Her videonun anlatı yayı var:** kurulum, tırmanış, kırılma, doruk, sonuç. Bu beş bölüm video planında yazılı olur. **[veri]** YouTube'un tarifinde "narrative arc" eksikliği tekrar eden içeriğin işareti.
46. **Görsel kimlik tutarlı, kurgu değişken:** yazı tipi ve renk dili kanalın kendisi; sahne, kural ve kamera her videoda farklı. **[karar]**
47. **Rahatsız edici içerik yok:** acı çeken hayvan, gerçek felaket, korku ya da duygu sömürüsü üzerine kurulu sahne yok. **[veri]** YouTube "off-putting" içeriği ayrıca para kazanmaktan çıkarıyor.
48. **Para videoları örnektir, yatırım tavsiyesi değildir.** Gerçek kişi ya da yapay zekâ karakteri finans tavsiyesi vermez; sonuç kartında `Simulation, not financial advice` yazar. **[veri]** YouTube hassas konularda yapay zekâ karakterlerini ayrıca sayıyor.
49. **Ayda bir 8-10 dakikalık derleme** o ayın en iyi Shorts'larından yapılır. **[tür]** Satisfying 2D Sims'in en çok izlenen 5 videosunun hepsi 9 dakikalık derleme.

## 13. Doğruluk

50. **Matematik ve fizik kodla doğrulanır.** Ekrandaki her sayı simülasyonun gerçek çıktısıdır. **[karar]**
51. **Rastgele sonuçlar "gerçek hayatta böyle olur" diye sunulmaz;** ekranda ya da açıklamada simülasyon olduğu belli olur. **[karar]**

## 14. Teknik ve düzen

52. **Video:** 1080x1920, 30 ya da 60 fps, H.264 + AAC, MP4. **[karar]**
53. **Bu kanal hiçbir yerde Historical What If ile karışmaz:** onun repoları, dosyaları, hesapları, zamanlayıcısı kullanılmaz. Dosyalar bu repoda ve `/mnt/project-files/merak-kanali/` altında. **[karar]** (Emre, 22 Aralık 2026.)

---

## Her video için kontrol listesi

Yayından önce her madde işaretlenir ve sonuç `episode.json` içindeki `rules_check` alanına yazılır. Bir madde bile "hayır" ise video yayına girmez, düzeltilir.

| # | Kontrol | Nasıl bakılır |
|---|---|---|
| 1 | İlk kare oyunun kendisi, siyah ya da logo yok; hareket 0,5 sn'de başlıyor | İlk 1 sn'nin karelerine bak |
| 2 | Soru ilk karede, en fazla 8 kelime, İngilizce | İlk kare |
| 3 | İlk 3 sn'de taraflar, kazanma şartı ve "pick your side" çağrısı var | 0-3 sn kareleri |
| 4 | Liderlik en az 2 kez değişiyor, sonuncusu son %25'te | Simülasyon günlüğü |
| 5 | Underdog anı var ve ekranda söyleniyor | Simülasyon günlüğü + kare |
| 6 | Bitişe kalan (sayaç, kalan sayısı ya da ilerleme) her an görünüyor | Rastgele 5 kare |
| 7 | Başta verilen söz videoda tutuluyor | İzle |
| 8 | Aşama 8-10 sn'de bir değişiyor, %40-60 arasında kırılma var | Zaman çizelgesi |
| 9 | 3 sn'den uzun durgun bölüm yok | Zaman çizelgesi |
| 10 | Bütün yazılar İngilizce, sayılar uluslararası biçimde, Türkçe karakter yok | Kareler + metin taraması |
| 11 | Yazılar güvenli alanda ve en az 40 px | Kareler |
| 12 | Ses telifsiz, olay sesleri var, yaklaşık -14 LUFS | ffmpeg loudnorm ölçümü |
| 13 | Doruk en fazla 1,5 sn uzatılmış, kazanan en az 1,5 sn görünüyor, sonuç kartı en fazla 3 sn | Zaman çizelgesi |
| 14 | Son satır tarafa bağlı yorum sorusu; bitiş ekranı yok | Son kare |
| 15 | Son kare başa bağlanıyor | İlk ve son kareyi yan yana koy |
| 16 | Süre 25-30 sn | ffprobe |
| 17 | Başlık soru, sonucu vermiyor, en fazla 100 karakter, `#shorts` var | episode.json |
| 18 | Kapak en fazla 5 kelime, kazanan yok, İngilizce | cover.jpg |
| 19 | Ana mekanik son videoyla aynı değil ve son 5'te en fazla 1 kez | index.json |
| 20 | Beş bölümlük anlatı yayı planda yazılı | episode.json `arc` |
| 21 | Rahatsız edici içerik yok; para videosunda "not financial advice" var | İzle |
| 22 | Ekrandaki sayılar simülasyonun gerçek çıktısı | Script çıktısı |
| 23 | 1080x1920, H.264 + AAC | ffprobe |
| 24 | Historical What If'ten hiçbir dosya, hesap ya da araç kullanılmadı | Dosya yolları |
| 25 | Sahne 3D render (Cycles), düz 2D şekil ana sahnede yok | Kareler |
| 26 | Işıkta ana + kenar ışığı ya da HDRI, PBR malzeme, yansıtan ya da dokulu zemin | Kareler |
| 27 | Kamera hareketli, en az 3 kamera kurgusu, yakın planda alan derinliği, hızlı nesnede hareket bulanıklığı | Zaman çizelgesi + kareler |
| 28 | Olay anlarında 3D efekt var; gürültü, titreşim ve tırtık yok | Ardışık 3 kare |

---

## Kaynaklar

- vidIQ, [How Does the YouTube Shorts Algorithm Work in 2026?](https://vidiq.com/blog/post/youtube-shorts-algorithm/): "Chose to view / Swiped away" ölçüsü, ilk 1-3 sn kancası, Mart 2025'ten beri tekrar oynatmanın görüntüleme sayılması, 35 milyar görüntülemelik süre analizi.
- Bytecap, [YouTube Shorts retention benchmarks](https://www.bytecap.io/research/youtube-shorts-retention-benchmarks) (17 Temmuz 2026): YouTube'un evrensel bir "iyi izlenme oranı" vermediği, karşılaştırmanın kendi benzer videolarla yapılması gerektiği.
- Opus Clip, [The Ideal YouTube Shorts Length & Format for Retention](https://www.opus.pro/blog/ideal-youtube-shorts-length-format-retention): süre, kesme sıklığı, altyazı ve ilk 3 sn sayıları. Kaynak ve yöntem belirtmiyor, yön gösterici olarak alındı.
- TechCrunch, [YouTube clarifies policies around AI slop and upsetting videos](https://techcrunch.com/2026/07/20/youtube-clarifies-policies-around-ai-slop-and-upsetting-videos/) (20 Temmuz 2026) ve Tubefilter, [inauthentic content monetization policy update](https://www.tubefilter.com/2026/07/13/youtube-inauthentic-content-monetization-policy-update/) (13 Temmuz 2026): tekrar eden, şablon ve rahatsız edici içerik kuralı.
- The Next Web, [YouTube's AI slop crackdown and faceless creators](https://thenextweb.com/news/youtube-ai-slop-crackdown-faceless-creators-collateral-damage): kararın kanal düzeyinde verilmesi.
- Kanal verileri (Riley Marbles, Last Ball Lab, Satisfying 2D Sims): vidIQ kanal sayfaları, Emre için hazırlanan "Simülasyon videoları izleniyor mu?" araştırmasında (22 Aralık 2026).

Kanalın kendi verisi geldikçe (izlemeyi seçen oranı, ortalama izlenme yüzdesi, tekrar izleme) **[karar]** kuralları bu veriye göre güncellenir ve değişiklik bu dosyanın sonuna tarihle yazılır.

## Değişiklikler

- **26 Aralık 2026:** Video süresi 25-45 saniyeden (en fazla 59) 25-30 saniyeye indirildi (kural 37, kontrol 16). Emre'nin kararı.
