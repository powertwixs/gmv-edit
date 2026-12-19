# Sürüm notları

## Beta 0.1.5 — 19 Aralık 2026

Paket sürümü `0.1.5-beta`.

- Reels tesliminde teknik kontrolü, açık onayı, planlamayı ve doğrulanmış yayını ayıran kontrol listesi eklendi.
- Yayın öncesi görsel tekrar kontrolü, düzenlenebilir kaynak teslimi ve son onaylı portföy seçkisi netleştirildi.
- Talimat ve referans güncellemesi; Python analiz araçları değişmedi.

## Beta 0.1.4 — 28 Kasım 2026

Paket sürümü `0.1.4-beta` · Git etiketi `v0.1.4-beta`

- Marka Reels revizyonlarında izinli son kaynak karesi, net kaynak aralığı, mevcut şablon ve bulanık kapanışın kontrolü belgelendi.
- Premiere'in kendi bulanıklaştırma efekti ve maske takibi için düzenlenebilir bir yöntem, güncel proje ile ona ait MP4'ü eşleştirme adımları eklendi.
- Etkinlik Reels akışına çekim bazında Rec.709 renk eşleme, doğal kutlama sesi ve kullanıcının onayladığı renk ayarlarını kaydetme eklendi.
- İlk kez etiketli pakete alınan SFX rehberi, kayıtlı ve sentezlenmiş ses ayrımı ile kaynak/lisans ve final ses doğrulamasını kapsar.

Bu sürüm talimat ve referans güncellemesidir. Dört analiz aracı aynı sürümdedir.

## Beta 0.1.3 — 17 Kasım 2026

Paket sürümü `0.1.3-beta` · Git etiketi `v0.1.3-beta`

- Onaylı bir Reel'de fiyatları maskeleme ve marka şablonu ekleme sırasında planları, zamanlamayı ve sesi koruma yöntemi eklendi.
- Sabit PNG imza, alfa kanallı kapanış ve düzenlenebilir kompozisyon için teslim ve doğrulama adımları belgelendi.
- Rehber, mevcut bir şablonun proje açma ve teslim kontrollerinden türetildi. Güncelleme, iş akışı talimatları ve doğrulama adımlarını içerir.

## Beta 0.1.2 — 29 Ekim 2026

Paket sürümü: `0.1.2-beta` · Git etiketi: `v0.1.2-beta`

- **Etkinlik Reels akışı:** tam konuşma cümlesi, J/L cut, ilgili iç görüntüler, kesintisiz müzik ve konuşma altında yumuşak fon seviyesi için kaynak temelli kararlar eklendi.
- **Hareketli özne ve grup kadrajı:** dans çiftinin iki üyesini koruma, öndeki kişinin grubu kapatmasını kontrol etme ve ilk/orta/son/kritik karelerle taslak düzeltme yöntemi eklendi.
- **Revizyon bütünlüğü:** güncel açılış geri bildirimi, görsel referansın kaynakta eşleştirilmesi, korunan ses ve manuel düzeltmelerin son plana işlenmesi netleştirildi.
- **Native Premiere doğrulaması:** kaydedilmiş projeden bağımsız sequence yükleme, çoklu projede aktif sequence kontrolü, stereo stemler, Motion saatleri, yinelenen Lumetri özellik adları ve HDR/Rec.709 kontrolleri belgelendi.
- **Taşınabilir Türkçe brief:** Antigravity veya başka bir kurgu ajanına verilebilen, araç ve kanıt sınırları açık bir kopyalama metni eklendi.

Süre belirtilmezse tam/kesintisiz müzik kuralı korunur. Kısa Reel sınırı yalnız güncel brief veya açıkça devam eden seri kapsamında uygulanır. Örnek değerler başka işe sabit reçete değildir; viral sonuç veya başka modelde aynı kalite garantisi verilmez.

Bu sürüm talimat/referans güncellemesidir. Yerel tamamlanmış teslimin teknik QA kayıtları ve native kontrol scriptleri incelenerek yöntemler çıkarıldı; özel görüntü, müzik, proje ve mesajlar paylaşılmaz. Bu yayın sırasında yeni müşteri videosu render edilmedi. Dört Python analiz aracı değişmedi. Ana skill/alt modül yapısı, bağlantılar, sürüm ve paket eşliği yayın öncesinde kontrol edilir.

## Beta 0.1.1 — 23 Ekim 2026

Paket sürümü: `0.1.1-beta` · Git etiketi: `v0.1.1-beta`

### Yenilikler

- **Reels Kurgu Önerileri alt modülü:** GMV içinden gerektiğinde yüklenen etkinlik/marka Reels rehberi eklendi.
- **Fotoğrafa göre hareket:** küçük ve uzaktaki kompakt kişi/gruplarda odaklı Scale yakınlaşma veya uzaklaşma; yatayda geniş içerikte Position taraması. Sabit zoom yüzdeleri yerine özne, çözünürlük ve süreye göre karar verilir.
- **Kamera açısı seçimi:** yüz, el, nesne ve aksiyonu en iyi gösteren kaynak açıya öncelik; geniş/orta/detay/tepki çeşitliliği ve hareket boyunca kadraj kontrolü. Dijital crop gerçek yeni kamera açısı olarak sunulmaz.
- **Davul ve müzik girişi:** gerçek kick/trampet atakları, aksiyonun hazırlık/sonuç anları ve izin verilen kısa kesitlerde kesilip yeniden başlıyormuş hissi veren girişler için kontrol adımları eklendi.
- **Doğal, canlı renk:** çekim bazında pozlama, beyaz dengesi, kontrast ve canlılık eşleme; ten tonu, parlak alan ve gölge ayrıntısını koruma önerileri eklendi.
- **MAFEN örnek incelemesi:** zaman aralıklı metin gözlemleri, Scale/Position karşılaştırması ve ölçüm sınırları eklendi. Özel fotoğraf/video ve yerel kullanıcı yolları paylaşılmaz.

### Korunan ve netleştirilen davranış

- Kullanıcı süre veya müzik bölümü belirtmezse müziğin tamamı, özgün sıra ve hızında, kesintisiz kullanılır. Bu kural ilk Beta 0.1 etiketinden sonra ana dala eklenmişti; bu sürüme dahildir.
- Açık kısa süre/bölüm talebi ve korunan timeline aralıkları önceliklidir. Reels alt modülü otomatik 20/30 saniye sınırı getirmez.
- Orijinaller ve düzenlenebilir native proje/Scale/Position anahtarları korunur. Gözlem, kullanıcı tercihi ve öneri ayrı tutulur.

### Doğrulama ve kapsam

Ana skill ve alt modül yapısal doğrulayıcıyla, yeni yerel belge bağlantıları ve sürüm etiketleri kontrol edilmiştir. Bu sürüm talimat ve referans güncellemesidir; dört Python analiz aracında değişiklik yoktur. Yeni bir video renderı veya kesintisiz görsel/işitsel onay iddiası içermez.
