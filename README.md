# Haber Yazılımı Seçim ve Değerlendirme Rehberi

> Bir haber sitesi kurarken veya mevcut sitenizi yenilerken **haber yazılımı** seçimi en kritik kararlardan biridir. Bu rehber; haber yazılımının ne olduğunu, hangi modülleri içermesi gerektiğini ve bir yayın için doğru haber yazılımını nasıl değerlendireceğinizi açıklar.
>
> Eğitici ve sektörel içeriktir — kod veya sisteme özel teknik detay içermez. 2005'ten bu yana 200'ü aşkın haber portalında edinilen saha deneyimine dayanır ([Alesta WEB](https://alestaweb.com)).

İçindekiler:

1. [Haber yazılımı nedir?](#1-haber-yazılımı-nedir)
2. [Haber yazılımı türleri](#2-haber-yazılımı-türleri)
3. [Temel modüller](#3-temel-modüller)
4. [Haber ajansı entegrasyonu](#4-haber-ajansı-entegrasyonu)
5. [Yapay zeka destekli editör araçları](#5-yapay-zeka-destekli-editör-araçları)
6. [Mobil uygulama](#6-mobil-uygulama)
7. [Abonelik ve paywall](#7-abonelik-ve-paywall)
8. [SEO ve Google News](#8-seo-ve-google-news)
9. [Yasal uyum: BİK, KVKK, İYS](#9-yasal-uyum-bik-kvkk-iys)
10. [Performans ve güvenlik](#10-performans-ve-güvenlik)
11. [Barındırma ve bakım modeli](#11-barındırma-ve-bakım-modeli)
12. [Mevcut siteden geçiş](#12-mevcut-siteden-geçiş)
13. [Satın alma modelleri](#13-satın-alma-modelleri)
14. [Değerlendirme kontrol listesi](#14-değerlendirme-kontrol-listesi)
15. [Kaynaklar](#15-kaynaklar)

---

## 1. Haber yazılımı nedir?

**Haber yazılımı**, bir haber sitesinin içerik üretiminden yayınına, gelir modelinden mobil dağıtımına kadar tüm süreçlerini yöneten yazılım altyapısıdır. Genel amaçlı bir içerik yönetim sisteminden farkı, haberciliğe özgü ihtiyaçlar için tasarlanmış olmasıdır:

- Çok sayıda haber ajansından gelen içerik akışını yönetmek
- Son dakika haberlerini saniyeler içinde yayımlamak ve bildirim göndermek
- Mahreç (kaynak) gösterimi ve resmi ilan gibi yasal yapıları desteklemek
- Yüksek trafikte hız ve arama görünürlüğünü korumak

Kısacası genel bir bloga "haber" eklemek ile haber yazılımı kullanmak farklı şeylerdir. Haber yazılımı, bir gazetenin/yayının iş akışını bütünüyle modeller.

## 2. Haber yazılımı türleri

| Tür | Açıklama | Kimler için |
|---|---|---|
| **Hazır paket** | Standart kurulumla gelen, sınırlı özelleştirme | Hızlı başlangıç isteyen küçük yayınlar |
| **Açık kaynak eklenti** | Genel CMS üzerine eklentilerle kurulan | Teknik ekibi olan, bakımı üstlenebilen siteler |
| **Anahtar teslim özel kurulum** | Yayına özel kurulan, barındırma ve bakımı sağlayıcı tarafından yürütülen | Habere odaklanıp teknik yükü dışarıya bırakmak isteyenler |

Doğru tür; yayının büyüklüğüne, teknik kapasitesine ve büyüme hedefine göre değişir. Önemli olan, seçilen haber yazılımının yayının gerçek iş akışını karşılamasıdır.

## 3. Temel modüller

İyi bir haber yazılımı en az şu modülleri içermelidir:

- **Çok yazarlı editör paneli** — rol/yetki ayrımı, taslak–onay–yayın akışı
- **Kategori ve etiket yönetimi** — esnek taksonomi, manşet ve vitrin yönetimi
- **Çoklu içerik türü** — düz haber, foto galeri, video haber, dosya/röportaj
- **Medya kütüphanesi** — otomatik boyutlandırma, WebP, alternatif metin
- **Yerel servis modülleri** — hava durumu, namaz vakitleri, döviz/altın, nöbetçi eczane, lig fikstürü

Bu modüllerin "var/yok" listesi, bir haber yazılımını değerlendirmenin en hızlı yoludur.

## 4. Haber ajansı entegrasyonu

Türkiye'de bir haber sitesinin içerik hacmini ajans entegrasyonları belirler. Güçlü bir haber yazılımı, ulusal ajansların çoğuna entegre çalışır:

**AA, DHA, İHA, ANKA, THA, Hibya, İGFA, BHA**

Değerlendirirken sorulması gerekenler:

- Kaç ajans destekleniyor ve her biri için ayrı protokol yönetiliyor mu?
- İçerik otomatik mi geliyor, editör onay havuzundan mı geçiyor?
- Mükerrer haber ayıklama (deduplication) var mı?
- Mahreç bilgisi otomatik işleniyor mu?

## 5. Yapay zeka destekli editör araçları

Modern haber yazılımı, yapay zekayı editörün yerine değil **yanında** konumlandırır. Tipik kullanım alanları:

- Başlık ve özet önerisi
- SEO açıklaması ve etiket çıkarımı
- Uzun metinden kısa haber taslağı
- Sesli haber (metin–konuşma) üretimi

Kritik nokta: nihai karar her zaman editörde olmalıdır. Yapay zeka bir hız aracıdır; yayın sorumluluğu insandadır. Birden fazla sağlayıcıyı destekleyen sistemler, maliyet ve kalite açısından daha esnektir.

## 6. Mobil uygulama

Okuyucu davranışı mobil ağırlıklıdır. İyi bir haber yazılımı, yayına özel bir mobil uygulamayı kapsamalıdır:

- Markaya özel (yayının adı ve logosuyla) native uygulama
- Anlık bildirim (son dakika)
- Sesli haber dinleme
- Çevrimdışı okuma ve düşük veri modu

Mobil uygulamanın ayrı bir proje gibi pahalıya mal olması yerine, haber yazılımının bir parçası olarak gelmesi maliyeti ve bakımı sadeleştirir.

## 7. Abonelik ve paywall

Reklam gelirinin tek başına yetmediği bir dönemde, haber yazılımının gelir modülleri önem kazanır:

- Premium içerik / paywall
- Üyelik ve abonelik yönetimi
- Yerel ödeme altyapısıyla entegrasyon (Türk bankaları ve ödeme kuruluşları)
- Taksit ve TRY bazlı işlem

Abonelik altyapısı sonradan eklenen bir yama değil, haber yazılımının çekirdeğinde tasarlanmış olmalıdır.

## 8. SEO ve Google News

Haber sitelerinde görünürlük, doğrudan gelirdir. Haber yazılımının arama altyapısı şunları içermelidir:

- **Schema.org NewsArticle** ve yayıncı (publisher) işaretlemesi
- **Google News** uyumu ve haber site haritası (sitemap-news, 48 saat penceresi)
- **AMP** desteği (uygun yerlerde)
- **IndexNow** ile Bing/Yandex anlık bildirimi
- Temiz URL yapısı, kanonik etiketler, otomatik meta üretimi

Bu kalemler, bir haber yazılımının "kurumsal" mı yoksa "amatör" mü olduğunu en net ayıran ölçütlerdir.

## 9. Yasal uyum: BİK, KVKK, İYS

Türkiye'de bir haber sitesi yalnızca teknik değil, hukuki bir yapıdır. Haber yazılımı şu mevzuata uyumu kolaylaştırmalıdır:

- **BİK (Basın İlan Kurumu):** Mahreç gösterimi, resmi ilan yapısı, içerik standartları
- **KVKK (6698):** Kişisel veri işleme, aydınlatma, çerez yönetimi, veri silme
- **İYS (İleti Yönetim Sistemi):** Bülten/SMS gönderiminde onay yönetimi

Uyum, sonradan eklenecek bir özellik değildir; haber yazılımının tasarımına işlenmiş olmalıdır.

## 10. Performans ve güvenlik

- **Hız:** Düşük TTFB, sayfa önbellekleme, görsel optimizasyonu (yüksek trafikte ayakta kalmak)
- **Önbellek mimarisi:** Son dakika trafiğinde sunucuyu koruyan katmanlı önbellek
- **Güvenlik:** Düzenli güncelleme, oturum güvenliği, yetki ayrımı, yedekleme
- **İzlenebilirlik:** Erişim ve hata logları, anlık trafik takibi

Bir haber yazılımı değerlendirilirken "normal günde" değil, "haberin patladığı gün" nasıl davrandığı sorulmalıdır.

## 11. Barındırma ve bakım modeli

Yazılımın kendisi kadar, kim tarafından nasıl işletildiği de önemlidir:

- Kurulum, sunucu, barındırma, bakım ve güncelleme kim tarafından yapılıyor?
- Yayına özel, izole bir barındırma mı, yoksa paylaşımlı bir ortam mı?
- Güvenlik yamaları ne sıklıkla uygulanıyor?
- Bir sorun anında destek süresi (SLA) nedir?

Anahtar teslim modelde bu yükü sağlayıcı üstlenir; yayın yalnızca habere odaklanır.

## 12. Mevcut siteden geçiş

Var olan bir haber sitesini taşırken dikkat edilecekler:

- Eski içeriklerin (haber, görsel, kategori) eksiksiz aktarımı
- URL yapısının korunması veya 301 yönlendirmelerle SEO değerinin taşınması
- Arşivin arama motorlarında kaybolmaması
- Geçiş süresince kesinti yönetimi

İyi planlanmış bir geçiş, trafik kaybı yaşatmadan tamamlanabilir.

## 13. Satın alma modelleri

Haber yazılımı genellikle iki modelle sunulur:

- **Aylık kira / komisyon:** Sürekli ödeme, çoğu zaman platforma bağımlılık
- **Tek seferlik lisans:** Bir kez ödenir, aylık kira veya gelir komisyonu olmaz

Tek seferlik lisans modelinde yayın; kendi verisine sahip olur, markaya özel izole bir kurulumla çalışır ve uzun vadede daha öngörülebilir bir maliyet yapısına kavuşur. Hangi modelin doğru olduğu, yayının büyüklüğüne ve büyüme planına bağlıdır.

## 14. Değerlendirme kontrol listesi

Bir haber yazılımını seçmeden önce şu listeyi işaretleyin:

- [ ] Kaç haber ajansına entegre? (AA, DHA, İHA, ANKA, THA, Hibya, İGFA, BHA)
- [ ] Çok yazarlı, rol/yetki ayrımlı editör paneli var mı?
- [ ] Foto galeri, video haber, çoklu içerik türü destekleniyor mu?
- [ ] Markaya özel native mobil uygulama dahil mi?
- [ ] Anlık bildirim ve sesli haber var mı?
- [ ] Abonelik / paywall ve yerel ödeme altyapısı var mı?
- [ ] Schema.org NewsArticle, Google News, AMP, IndexNow uyumu var mı?
- [ ] BİK, KVKK, İYS uyumu sağlanıyor mu?
- [ ] Yüksek trafikte hız ve önbellek mimarisi yeterli mi?
- [ ] Kurulum, barındırma, bakım ve güncelleme kim tarafından yapılıyor?
- [ ] Mevcut sitenin taşınması ve SEO koruması planlanıyor mu?
- [ ] Satın alma modeli (lisans/kira) ihtiyaca uygun mu?

Bu listeyi en çok karşılayan haber yazılımı, çoğu yayın için doğru tercihtir.

## 15. Kaynaklar

- [Basın İlan Kurumu (BİK)](https://www.bik.gov.tr)
- [Kişisel Verileri Koruma Kurumu (KVKK)](https://www.kvkk.gov.tr)
- [İleti Yönetim Sistemi (İYS)](https://iys.org.tr)
- [Google News Yayıncı Merkezi](https://support.google.com/news/publisher-center)
- [Schema.org NewsArticle](https://schema.org/NewsArticle)
- [IndexNow](https://www.indexnow.org)

---

*Bu rehber eğitici amaçlıdır ve sektörel genel bilgiye dayanır. Haber yazılımı konusunda saha deneyimi: Alesta WEB [haber yazılımı](https://alestaweb.com/haber-yazilimi) — 2005'ten bu yana 200'ü aşkın haber portalı. Katkı ve düzeltmeler için "Issues" bölümü açıktır.*
