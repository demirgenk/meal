# Meal Arama

Kur'ân-ı Kerîm mealinde Türkçe arama yapan, sonuçları **sure numarasına** veya **nüzul sırasına** göre gösteren, Türkçe bir kelimeyi **Arapça kökü üzerinden** de arayabilen ve sonuçları **sesli okuyabilen** bir web uygulaması. Telefona uygulama gibi kurulabilir (PWA) ve ilk yüklemeden sonra internet olmadan çalışır.

## Özellikler

- **Meal metninde arama:** Türkçe karakterlerden bağımsız arama (`kuran`, `Kur'ân`, `KURAN` aynı sonucu verir). Kelimenin ekli hâlleri de bulunur (`sabır` → `sabırlı`, `sabredenler`).
- **Eşleşme seçenekleri:** Tüm kelimeler, tam ifade, tam kelime.
- **Sıralama:** Sure numarasına göre (Fâtiha → Nâs) veya nüzul sırasına göre (Alak → Nasr).
- **Süzgeçler:** Tek bir sure, Mekke veya Medine'de inen sureler.
- **Arapça kökle arama:** Türkçe bir kelime yazılır. Uygulama mealde o kelimenin geçtiği ayetleri bulur, bu ayetlerde en çok birlikte geçen Arapça kökleri sıralar. Seçilen kökün Kur'ân'daki tüm geçişleri Arapçasıyla ve mealiyle gösterilir. Yapılan her arama adımı "Yapılan aramalar" kutusunda yazılır. Arapça harflerle kök de (`صبر`) doğrudan yazılabilir.
- **Konu / soru araması:** "İnsanların canı alınırken ne olur" gibi bir soru yazılır. Soru ekleri atılır, kelimeler ek ve çekimleriyle aranır, konuyla ilişkili kelimeler (ölüm, ecel, melek vb.) eklenir. Soru kalıpları (nasıl biridir, kimdir, nedir…) kelime kökünden ayıklanır. Ayetler BM25 ile puanlanır. Bulunan ayetlerin komşu ayetleri de ilgili sayılır (anlatım çoğu zaman birkaç ayet sürer, komşular soluk çizgiyle işaretlenir). Kavram bir sure adıyla eşleşirse (münafık → Münâfikûn) o sure öne çıkarılır. Yapay zekâ kullanılmaz, çevrimdışı çalışır. Bu kelime eşleştirmesidir, anlam eşleştirmesi değildir: ilgili bazı ayetler ilk sıralarda çıkmayabilir, "Daha fazla göster" ile açılır. İlişkili kelime listesi `index.html` içinde `LEX` dizisindedir ve genişletilebilir.
- **Yapay zekâ ile cevap (kendi API anahtarınızla):** Konu modunda anahtarınızı yapıştırın. Sağlayıcı anahtarın başından otomatik anlaşılır (`AIza` Gemini, `sk-ant-` Anthropic, `gsk_` Groq, `sk-or-` OpenRouter, `xai-` xAI, `sk-` OpenAI). Listedeki sağlayıcılar: Gemini, OpenAI, Anthropic, Groq, OpenRouter, Mistral, DeepSeek, xAI, Together, Ollama ve "Başka / özel" (OpenAI uyumlu herhangi bir servisin adresi). Model alanı boşsa "Getir" ile veya otomatik olarak anahtarınızla kullanılabilir modeller listelenir. "Gelişmiş" bölümünden API biçimi (OpenAI, Gemini, Anthropic) ve anahtarın gönderiliş şekli (Bearer, x-api-key, api-key, adreste ?key=) elle seçilebilir. "Bağlantıyı dene" düğmesi tek istekle anahtarı sınar. Cevap iki aşamalıdır: model sorudan arama kelimeleri çıkarır, uygulama en ilgili 100 ayeti toplar, model yalnızca bu ayetlere dayanarak `[sure:ayet]` alıntılı cevap yazar. Anahtar yalnızca tarayıcınızda ("Bu cihazda hatırla" işaretliyse) saklanır. Soru ve ayetler seçtiğiniz sağlayıcıya gönderilir. Bazı servisler tarayıcıdan doğrudan erişime (CORS) izin vermez, bu durumda başka bir sağlayıcı deneyin. Ücretsiz kotalar ve model adları değişebilir. Cevap hata yapabilir, alıntıları ayetlerle karşılaştırın.
- **Yanıt kartı:** Yapay zekâ cevabı, `[sure:ayet]` atıfları dokunulabilir olarak gösterilir. Atfa dokunmak ayetin meal metnini açar, böylece cevap kaynağıyla karşılaştırılır. Kartta **Sesli oku** (duraklat, durdur, hız), **Paylaş**, **Kopyala**, **TXT indir** ve destekleyen cihazlarda **Dosya olarak paylaş** düğmeleri vardır.
- **Paylaş:** Telefonda sistemin paylaşım menüsünü açar, yani WhatsApp, Telegram, E-posta, Notlar, Dosyalar ve cihazdaki diğer uygulamalar listelenir (Android Chrome ve iPhone Safari, `https://` adresinde). Paylaşım menüsü olmayan tarayıcıda WhatsApp, Telegram ve E-posta bağlantıları çıkar ve metin panoya kopyalanır.
- **ai_txt klasörü:** Her yapay zekâ yanıtı (ayarı kapatılabilir) `.txt` dosyası olarak `ai_txt` klasörüne kaydedilir. Uygulama üç yerden okur ve "Konu / soru" modunda **Kayıtlı yanıtlar (ai_txt)** bölümünde birleştirir: (1) cihazdaki uygulama içi klasör (telefon dahil, kalıcı), (2) bilgisayarda **Klasör bağla** ile seçilen gerçek bir klasör (yalnızca masaüstü Chrome/Edge; yanıtlar bu klasöre dosya olarak yazılır ve oradan okunur), (3) depodaki `ai_txt/` klasörü (salt okunur; dosya adları `ai_txt/index.json` içinde listelenir). Yanıtlar açılır, sesli okunur, paylaşılır, aranır ve silinir. Dışarıdan `.txt` dosyaları **İçe aktar** ile eklenir. **Hepsini indir (.zip)** tüm yanıtları hazır `index.json` ile indirir, zip içindeki `ai_txt` klasörünü depoya yükleyerek yanıtları herkese açık/ortak hâle getirebilirsiniz. Yeni bir soru yazarken, kayıtlı yanıtlardan ilgili olanlar "Yapılan aramalar" kutusunun altında önerilir. Telefonda gerçek bir klasöre yazmak mümkün değildir; **TXT indir** veya **Dosya olarak paylaş** ile dosyayı Dosyalar uygulamasına kaydedebilirsiniz.
- **Sesli okuma:** Sonuçlar tarayıcının metin okuma sesiyle sırayla okunur (sure adı, ayet numarası, meal). Duraklat, durdur, hız ve "buradan oku" seçenekleri vardır. Arapça okuma yalnızca cihazda Arapça ses varsa çalışır.
- **Kompakt mobil arayüz:** Üstte sabit bir çubukta mod seçimi (Meal, Arapça kök, Konu / soru) ve arama kutusu durur. Sıralama, eşleşme, sure ve indiği yer ayarları "Süzgeç" düğmesinin arkasındadır.
- **7 tema:** Açık, Koyu, Sepya, Gece mavisi, Orman, Yüksek kontrast, Lavanta. Sağ üstteki "Tema" düğmesiyle seçilir, cihazda hatırlanır. "Cihaz ayarını izle" seçilirse açık/koyu cihaz ayarına göre değişir.
- **Çevrimdışı ve kurulabilir:** İlk açılıştan sonra internet gerekmez.

## Dosyalar

```
index.html             Uygulamanın kendisi (arayüz ve arama kodu)
veri.json              Meal metni: 114 sure, 6236 ayet, nüzul sırası, indiği yer
arapca.json            Arapça kelimeler ve kökleri (yalnızca "Arapça kökle ara" kullanılınca yüklenir)
manifest.webmanifest   Telefona kurulum bilgisi
sw.js                  Çevrimdışı çalışma (service worker)
icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png
ai_txt/                Kaydedilmiş yapay zekâ yanıtları (.txt) ve index.json (dosya listesi)
```

## GitHub Pages ile yayınlama

1. Bu dosyaları depoya yükleyin. Depoda başka dosyalar (örneğin PDF'ler) varsa bunları `docs` adlı bir klasöre koyun. Yeni ve boş bir depo da kullanılabilir.
2. Depoda **Settings → Pages** bölümüne gidin.
3. **Source** olarak "Deploy from a branch" seçin. **Branch** olarak `main`, klasör olarak `/docs` (veya dosyaları ana dizine koyduysanız `/ (root)`) seçin.
4. Birkaç dakika sonra adres şu biçimde açılır: `https://KULLANICI_ADI.github.io/DEPO_ADI/`

Dosyalar adreste ana dizin olarak (`index.html`, `veri.json` yan yana) durmalıdır. Bütün yollar göreli olduğu için alt klasörde de çalışır.

## Telefona kurma

- **Android (Chrome):** Adresi açın, ⋮ menüsünden **"Uygulamayı yükle"** veya **"Ana ekrana ekle"** seçin.
- **iPhone (Safari):** Adresi açın, Paylaş düğmesinden **"Ana Ekrana Ekle"** seçin. Bu seçenek Safari dışındaki tarayıcılarda görünmeyebilir.
- **Bilgisayar (Chrome, Edge):** Adres çubuğunun sağındaki kurulum simgesine tıklayın.

PWA'nın çalışması için adresin `https://` olması gerekir. GitHub Pages bunu otomatik sağlar.

## Yerel bilgisayarda deneme

`index.html` dosyasına çift tıklamak yeterli değildir. Tarayıcılar yerel dosyalarda `veri.json` okumayı engeller. Bunun yerine küçük bir yerel sunucu açın:

```
cd docs
python3 -m http.server 8000
```

Sonra tarayıcıda `http://localhost:8000` adresini açın.

## Güncelleme

Sürüm numarası sayfanın sol üstünde (`APP_VER`, `index.html` içinde) görünür. Yeni sürüm yüklediğinizde bunu ve `sw.js` sürümünü birlikte artırın. Telefonda yeni numarayı görmek güncellemenin geldiğini gösterir.

Meal verisini veya sayfayı değiştirirseniz `sw.js` dosyasının ilk satırlarındaki sürüm numarasını artırın:

```js
var V = "meal-arama-v3";   // örn. "meal-arama-v3"
```

Artırmazsanız telefonlar eski sürümü göstermeye devam edebilir.

## Veri kaynakları

- **Türkçe meal:** Viyana Kuran Okulu, *Kur'ân-ı Kerîm Meali* (PDF olarak sağlanan metin). Metin PDF'den otomatik çıkarılmış, sure ve ayetlere ayrılmış, satır sonlarındaki bölünmüş kelimeler birleştirilmiştir.
- **Arapça metin, kelime kökleri:** [mustafa0x/quran-morphology](https://github.com/mustafa0x/quran-morphology). Bu veri, [Quranic Arabic Corpus](http://corpus.quran.com) morfoloji verisinin (v0.4) bir türevidir. Kullanım koşulları için bu kaynakların kendi sayfalarına bakın.
- **Nüzul sırası:** Yaygın kullanılan Kahire (Mısır) baskısı sıralaması. Farklı bir sıralama kullanmak isterseniz `veri.json` içindeki her surenin `nuzul` alanını değiştirmeniz yeterlidir.
- **Ayet sayıları:** Standart (Hafs) sayım, toplam 6236 ayet.

## Bilinen noktalar

- **Saffat 33:** Kaynak PDF'de bu ayetin Türkçesi yer almıyor. Metin ayrıca eklenmiştir (*"O gün onlar azap çekmede ortaktırlar."*). Meal metninden gelmediği için doğruluğunu kendi basımınızdan kontrol edin.
- **Fâtiha:** Mealde besmele ayrı bir ayet olarak numaralanmıyor. Arapça sonuçlarda besmele satırında bunu belirten bir not görünür. Fâtiha 1:7, mealde iki ayete bölündüğü için iki ayet birlikte gösterilir.
- **Dipnotlar:** Ayetlerin altındaki dipnot ve açıklama satırları, bulundukları ayetin metnine dahildir.
- **Arapça kök seçimi:** Türkçe kelimeden Arapça köke geçiş otomatik hesaplanır (aynı ayetlerde birlikte geçme sıklığına göre). Mealde nadir geçen kelimelerde doğru kök ilk sırada çıkmayabilir. Aday listesinden doğru olanı işaretleyebilirsiniz.
- **Çoğul ekleri:** Kök aramasında `-lar/-ler` ekleri otomatik atılır, diğer ekler atılmaz. Ekli bir kelime bulunamazsa gövdesini yazın.
- **Sesli okuma:** Telefonun kendi metin okuma sesini kullanır. Türkçe ses yoksa cihaz ayarlarından eklenmelidir. iPhone'da okuma düğmeye dokunarak başlatılmalıdır.

## Gizlilik notu

`ai_txt/` klasörünü depoya yüklerseniz içindeki sorular ve yanıtlar depoyu görebilen herkese açık olur. Kişisel sorularınız varsa o dosyaları yüklemeyin. Cihazdaki ve bağlı klasördeki kayıtlar yalnızca sizindir.

## Telif notu

Bu depo herkese açıksa meal metni de herkese açık olur. Metnin yayın izninden emin değilseniz depoyu özel (private) tutun veya yalnızca kendi kullanımınız için çalıştırın.
