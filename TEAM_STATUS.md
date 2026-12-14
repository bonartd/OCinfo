# TEAM_STATUS.md — OCinfo Ortak Çalışma Defteri

> **Bu dosya ekibin ortak hafızasıdır.** İşe başlamadan önce baştan sona oku,
> iş bitince en alta kayıt ekle. Kurallar: [`AGENTS.md`](AGENTS.md).
>
> - "Aktif Çalışma": işe başlarken satır **ekle**, iş bitince **sil**.
> - "Kayıt Defteri": **append-only** — en yeni kayıt **EN ALTTA**. Eski kayıtlar asla
>   silinmez veya değiştirilmez (tek istisna: kendi kaydına sonradan commit hash'i yazmak).
> - Başkasının adına kayıtlı dosyaya dokunma.

---

## Aktif Çalışma

| Kim | Araç | Dosyalar | Başlangıç (YYYY-AA-GG SS:DD) |
|-----|------|----------|------------------------------|
| _(şu an aktif çalışma yok)_ | | | |

---

## Kayıt Şablonu

Aşağıdaki bloğu kopyalayıp **Kayıt Defteri'nin en altına** yapıştır ve doldur:

```markdown
### YYYY-AA-GG SS:DD — Ad Soyad (Araç adı)
- **Durum:** Tamamlandı | Devam ediyor | Bloke
- **Dokunulan dosyalar:** `yol/dosya1`, `yol/dosya2`
- **Yapılan iş:** Kısa ve net açıklama.
- **Sıradaki adım:** Bir sonraki kişinin / oturumun yapması gereken.
- **Commit:** `abc1234`
```

---

## Kayıt Defteri

<!-- Yeni kayıtları BU SATIRIN ALTINA, dosyanın en sonuna ekleyin. Eski kayıtları silmeyin. -->

### 2026-10-21 10:15 — bonartd (Claude Code)
- **Durum:** Tamamlandı (yayın adımı **Bloke**)
- **Dokunulan dosyalar:** `AGENTS.md`, `TEAM_STATUS.md`, `README.md`, `CLAUDE.md`, `.cursorrules`, `.github/copilot-instructions.md`, `.github/workflows/pages.yml`, `.gitignore`, `docs/EKIP_KURULUM.md`, `app/index.html`, `app/assets/{css,js,img}/.gitkeep`, `app/data/.gitkeep`
- **Yapılan iş:** Ekip çalışma altyapısı kuruldu: bağlayıcı kurallar (AGENTS.md, iPadOS 15.5 PWA/kiosk teknik kuralları dahil), ortak defter, araç köprüleri (Claude Code, Cursor, Copilot), README, ekip kurulum rehberi ve hazır prompt. Teknoloji kararı: saf HTML/CSS/JS, derleme adımı yok; `app/` klasörü GitHub Actions ile Pages'e yayınlanacak. Özel depo `bonartd/OCinfo` oluşturuldu ve push edildi. Uygulamanın kendisi **geliştirilmedi**.
- **Yer tutucu içerik:** `app/index.html` yalnızca "hazırlanıyor" sayfasıdır (manifest, Service Worker, ikon yok). `app/assets/*` ve `app/data/` boş klasörlerdir (`.gitkeep`). AGENTS.md'de adı geçen `config.js`, `sw.js`, `manifest.webmanifest` henüz yok. Hareketsizlik süresi (90 sn) varsayılan öneridir. Anket yanıtlarının gönderileceği servis kararlaştırılmadı.
- **Bloke:** GitHub Pages açılamadı — hesabın ücretsiz planı özel depolarda Pages'i desteklemiyor (HTTP 422). Çözüm seçenekleri: (1) GitHub Education (yasar.edu.tr adresiyle Teacher/Student → ücretsiz Pro) veya GitHub Pro; (2) depoyu public yapmak. Seçimden sonra: Ayarlar → Pages → Source: **GitHub Actions**, ardından Actions'tan iş akışını yeniden çalıştır. İlk iş akışı çalışması bu yüzden başarısız olabilir.
- **Sıradaki adım:** Pages engelini çöz; collaborator'ı ekle (Settings → Collaborators); PWA kabuğu (manifest, iOS meta, sw.js, hareketsizlik zamanlayıcısı, ana sayfa iskeleti) ve `app/data/` JSON şemalarını tasarla; anket verisinin nereye gideceğine karar ver; ikon/görsel varlıkları topla.
- **Commit:** `76ad5df`

### 2026-10-21 10:25 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `README.md`, `AGENTS.md`, `docs/EKIP_KURULUM.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Önceki kayıttaki Pages engeli çözüldü: depo sahibinin kararıyla depo **public** yapıldı, GitHub Pages (Source: GitHub Actions) açıldı, yayın iş akışı başarıyla çalıştı. Canlı adres https://bonartd.github.io/OCinfo/ doğrulandı (HTTP 200, yer tutucu sayfa). Belgelerdeki "özel depo" ve "henüz aktif değil" ifadeleri güncellendi; AGENTS.md'ye deponun herkese açık olduğu uyarısı eklendi.
- **Sıradaki adım:** Collaborator'ı ekle (push yetkisi için gerekli); PWA kabuğu (manifest, iOS meta, sw.js, hareketsizlik zamanlayıcısı, ana sayfa iskeleti) ve `app/data/` JSON şemalarını tasarla; anket verisinin nereye gideceğine karar ver.
- **Commit:** `bd5e526`

### 2026-10-21 10:50 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `docs/OFIS_KURALLARI.md` (yeni), `README.md`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Ofisin resmî sitesi (https://odunccihaz.yasar.edu.tr/, YAŞAR ID girişli rezervasyon sistemi) belgelere eklendi. Sitedeki 10 ödünç alma kuralı `docs/OFIS_KURALLARI.md`'ye kaynak ve tarihle alındı; öğrenci için kart özeti taslağı, belirsizlikler (3 gün sınırı ile günlük talep ilişkisi, iade saatinin hangi gün olduğu, proje sorumlusunun kim olduğu, 1 dönem engelin kapsamı), sitede olmayan bilgiler (yer, saatler, iletişim, iptal, hasar/kayıp, cihaz listesi) ve yazım düzeltmeleri yazıldı. AGENTS.md 3.6'ya kural eklendi: rezervasyon sitesi kiosk'a gömülmez, QR kodla yönlendirilir.
- **Sıradaki adım:** `docs/OFIS_KURALLARI.md` Bölüm 3'teki soruları Ödünç Cihaz Ofisi / Bilgi İşlem ile netleştir; ofis yeri, saatleri, iletişim ve cihaz listesini topla.
- **Commit:** `8efa8dc`

### 2026-10-21 11:30 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/index.html`, `app/manifest.webmanifest`, `app/sw.js`, `app/assets/css/app.css`, `app/assets/js/{config,app,idle,rotator}.js`, `app/assets/js/pages/rezervasyon.js`, `app/data/kurallar.json`, `app/assets/img/{qr-odunccihaz.svg,icon-180.png,icon-192.png,icon-512.png}`, `AGENTS.md`, `README.md`, `TEAM_STATUS.md` (`.gitkeep` dosyaları silindi)
- **Yapılan iş:** Kiosk kabuğu kuruldu: iOS meta etiketli PWA, Service Worker (`ocinfo-v1`; kabuk önce önbellekten, JSON önce ağdan), üst çubukta saat/tarih ve çevrimdışı rozeti, otomatik dönen sayfa altyapısı (dokunulunca durur, 90 sn hareketsizlikte ilk sayfaya döner; nokta ve kaydırma ile geçiş), arka plandan dönüşte başa dönme, gece 04:00'te sessiz yenileme. **Sayfa 1:** rezervasyon sitesine giden statik QR (SVG, segno ile bir kez üretildi; çalışma zamanı bağımlılığı yok) + 3 adımlı yönlendirme + 10 kural kartı (`data/kurallar.json`, Kural 7 kırmızı vurgulu). Doğrulama: 1024×768, 1080×810, 1180×820 yatay ve 810×1080 dikeyde taşma yok; QR'ın `https://odunccihaz.yasar.edu.tr/` okuduğu, döndürücü ve hareketsizlik zamanlayıcısı tarayıcıda test edildi.
- **Doğrulanamayan:** Service Worker / çevrimdışı çalışma bu ortamın tarayıcısında test edilemedi (önizleme tarayıcısı SW kaydını engelliyor); gerçek iPad'de denenmeli. Gerçek iPad'de ana ekrana ekleme ve Güdümlü Erişim de henüz denenmedi.
- **Yer tutucu:** İkonlar geçici "OC info" ikonu. Kural kartlarındaki kısa metinler sadeleştirmedir; asıl metin JSON'daki `orijinal` alanında.
- **Sıradaki adım:** iPad'de canlı adresten test (ana ekrana ekle, uçak modunda aç). Sonra Sayfa 2 (memnuniyet anketi + görüş/öneri) — önce anket yanıtlarının nereye gönderileceğine karar verilmeli.
- **Commit:** `58291e9`

### 2026-10-21 12:05 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/css/app.css`, `app/sw.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 1'deki kurallar iki sütunlu kartlardan **tek sütunlu, ince çizgilerle ayrılmış sade listeye** çevrildi ("Başlık — açıklama" aynı satırda, küçük yuvarlak numara). Kural 7 kutu yerine kırmızı numara ve kırmızı metinle vurgulanıyor. Yalnızca CSS değişti (HTML/JSON aynı). `sw.js` önbellek sürümü `ocinfo-v2` yapıldı. 1024×768, 1080×810 ve 810×1080'de taşma olmadığı doğrulandı.
- **Sıradaki adım:** iPad'de canlı test; Sayfa 2 (memnuniyet anketi) için yanıtların gideceği yer kararı.
- **Commit:** `0b23e92`

### 2026-10-21 12:50 — bonartd (Claude Code)
- **Durum:** Tamamlandı (deneme sürümü; Drive bağlantısı **kurulmadı**)
- **Dokunulan dosyalar:** `app/assets/js/pages/anket.js` (yeni), `app/assets/js/{app,config,rotator}.js`, `app/index.html`, `app/assets/css/app.css`, `app/sw.js`, `tools/google-apps-script/anket.gs` (yeni), `docs/ANKET_KURULUM.md` (yeni), `AGENTS.md`, `README.md`, `TEAM_STATUS.md`
- **Yapılan iş:** **Sayfa 2 — memnuniyet anketi:** "Ödünç Cihaz Ofisi'nin hizmetlerinden memnun musun?" sorusu, 5 gülen yüz (Hiç memnun değilim → Çok memnunum). Yüze dokununca isteğe bağlı görüş/öneri + ad formu, Gönder → 6 sn teşekkür ekranı → başa dönüş. Yanıtlar (tarih, saat, ad, puan, memnuniyet, görüş, id) önce iPad'de `localStorage` kuyruğuna yazılır, `config.surveyEndpoint`'e (Google Apps Script) gönderilir; bağlantı yoksa bekler, `online` olayında ve 60 sn'de bir tekrar denenir; betik id ile tekrarları ayıklar. Apps Script betiği "Yanıtlar" sayfasına başlıklı satır ekler, girdiyi doğrular, formül enjeksiyonunu engeller. Altyapı: sayfalar `reset()` sağlayabilir (hareketsizlikte çağrılır); sayfa noktaları üst çubuğa taşındı; form alanlarında kaydırma ile sayfa değişmez. `sw.js` → `ocinfo-v3`. AGENTS.md 3.6 güncellendi: ad ve görüş isteğe bağlı (önceki "anonim" kuralı kullanıcı isteğiyle değişti).
- **Doğrulama:** Tarayıcıda yüz → form → gönder → teşekkür → 6 sn sonra sıfırlama; kuyruğa doğru kayıt; sahte uç noktayla hata durumunda bekleme, `online` ile gönderip kuyruğu boşaltma; hareketsizlikte formun temizlenip Sayfa 1'e dönmesi; 1080×810, 1024×768, 810×1080 düzenleri. Gerçek Apps Script ile ve iPad klavyesiyle **test edilmedi**.
- **Yer tutucu:** `config.surveyEndpoint` boş (yanıtlar iPad'de birikir). Ekrandaki gizlilik/KVKK metni yer tutucu.
- **Sıradaki adım:** `docs/ANKET_KURULUM.md`'ye göre Drive'da e-tabloyu ve Apps Script dağıtımını kur, URL'yi `config.surveyEndpoint`'e yaz; iPad'de gerçek gönderimi dene. KVKK metnini kurumla teyit et.
- **Commit:** `987719b`

### 2026-10-21 13:10 — bonartd (Claude Code)
- **Durum:** Tamamlandı (Apps Script dağıtımı kullanıcıda bekliyor)
- **Dokunulan dosyalar:** `tools/google-apps-script/anket.gs`, `docs/ANKET_KURULUM.md`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı anket yanıtları için ortak "Mega Tablo - 2026" e-tablosundaki boş **"OCinfo"** sayfasını belirledi. Tablo birçok başka projenin sayfasını içerdiği için betik **bağımsız Apps Script projesi** olarak yeniden düzenlendi: `openById` + yalnızca `OCinfo` sayfası (sayfa yoksa yeni sayfa açmaz, hata verir); tablo kimliği depo herkese açık olduğu için betiğin `SPREADSHEET_ID` komut dosyası özelliğinde tutulur. `kurulumTesti()` (izin + başlık satırı) ve tabloya erişimi doğrulayan `doGet` eklendi. Kurulum rehberi buna göre yeniden yazıldı. Uygulama koduna dokunulmadı.
- **Sıradaki adım:** Kullanıcı `docs/ANKET_KURULUM.md` adımlarıyla betiği dağıtıp Web uygulaması URL'sini verecek → `app/assets/js/config.js` `surveyEndpoint`'e yazılacak, `sw.js` sürümü artırılacak ve gerçek gönderim denenecek.
- **Commit:** `0caaa86`

### 2026-10-21 13:35 — bonartd (Claude Code)
- **Durum:** Tamamlandı (Apps Script dağıtımı kullanıcıda bekliyor)
- **Dokunulan dosyalar:** `tools/google-apps-script/anket.gs`, `tools/google-apps-script/appsscript.json` (yeni), `docs/ANKET_KURULUM.md`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Güvenlik değerlendirmesi sonrası kullanıcı kararıyla anket yanıtları ortak "Mega Tablo - 2026" yerine **yalnızca anket için açılmış ayrı bir e-tabloya** yazılacak (adresi depoya yazılmadı; kullanıcıda). Betik tabloya **bağlı** hâle getirildi ve `appsscript.json` ile izni `spreadsheets.currentonly`'ye daraltıldı (hesaptaki diğer tablolara erişemez). "Yanıtlar" sayfası yoksa boş ilk sayfa yeniden adlandırılır. `doGet` artık tablo bilgisi döndürmüyor; `doPost` hata ayrıntısı sızdırmıyor. Önceki kayıttaki `SPREADSHEET_ID` / `openById` yaklaşımı kaldırıldı. Rehber ve AGENTS.md 3.6 güncellendi.
- **Sıradaki adım:** Kullanıcı rehberdeki 7 adımla betiği anket tablosuna kurup Web uygulaması URL'sini verecek → `config.surveyEndpoint` + `sw.js` sürümü → gerçek gönderim testi.
- **Commit:** `d319e92`

### 2026-10-21 14:25 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/config.js`, `app/sw.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı, anket tablosuna bağlı Apps Script'i (odunccihaz@gmail.com hesabı, `spreadsheets.currentonly` izni) kurup Web uygulaması olarak dağıttı; adres `config.surveyEndpoint`'e yazıldı. `sw.js` → `ocinfo-v4`. Doğrulama: `doGet` yanıt veriyor; POST ile satır yazılıyor; aynı id ikinci kez yazılmıyor (`duplicate`); geçersiz puan reddediliyor; tarayıcıdan `text/plain` POST'ta CORS sorunu yok, yanıt okunabiliyor. AGENTS.md sayfa tablosunda Sayfa 2 "Hazır".
- **Not:** Testler sırasında tabloya "TEST … (silinebilir)" adlı deneme satırları yazıldı; kullanıcı silebilir.
- **Sıradaki adım:** iPad'de canlı adresle uçtan uca dene (çevrimdışı yanıtın bağlantı gelince gitmesi dahil). KVKK aydınlatma metnini kurumla teyit et. Sonra Sayfa 3 (en çok kullanılan ekipmanlar) — veri kaynağı belirlenmeli.
- **Commit:** `f155bce`

### 2026-10-21 14:45 — bonartd (Claude Code)
- **Durum:** Tamamlandı (Apps Script'in yeni sürümü kullanıcı tarafından dağıtılacak)
- **Dokunulan dosyalar:** `app/assets/js/pages/anket.js`, `app/assets/js/config.js`, `app/assets/css/app.css`, `app/sw.js`, `tools/google-apps-script/anket.gs`, `docs/ANKET_KURULUM.md`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Aynı kişinin tekrar yanıtını zorlaştırmak için (kullanıcı kararı: kiosk içi çözüm): **"Ad" alanı kaldırıldı**, anket anonim. Görüş kutusunun altına isteğe bağlı **bölüm seçimi** (Radyo, Televizyon ve Sinema · Görsel İletişim Tasarımı · Yeni Medya ve İletişim · Halkla İlişkiler ve Reklamcılık · Çizgi Film ve Animasyon · Diğer → yazma alanı; `Diğer: …` olarak kaydedilir). **60 sn kuralı** (`config.surveyCooldownSec`): gönderimden sonra teşekkür ekranı geri sayımla kalır; yüz tıklaması, hareketsizlik sıfırlaması ve sayfa yeniden yüklemesi beklemeyi atlatmaz (son gönderim zamanı `localStorage`'da). Betik: sütunlar `Tarih, Saat, Bölüm, Puan, Memnuniyet, Görüş, Kayıt ID, Alınma zamanı, Not`; başlık satırı farklıysa otomatik güncellenir; 10 dk'da en fazla 60 kayıt (CacheService) — sınırda `limit` döner, iPad kaydı kuyrukta tutar; iPad saatine göre önceki yanıta 55 sn'den yakın kayıt `Not` sütununda "şüpheli". `sw.js` → `ocinfo-v5`. AGENTS.md 3.6 ve kurulum rehberi (betik güncelleme adımları dahil) güncellendi.
- **Doğrulama (tarayıcı, sahte uç noktayla):** "Diğer: Müzik" gönderimi, `ad` alanının gitmemesi, geri sayım, bekleme sırasında yüz tıklaması/hareketsizlik/yeniden yüklemenin teşekkür ekranında kalması, süre bitince soru ekranına dönüş, `limit` yanıtında kuyruğun korunup sonra boşalması. Yeni betik gerçek Apps Script'te **henüz çalışmıyor**.
- **Sıradaki adım:** Kullanıcı yeni `anket.gs`'yi yapıştırıp `kurulumTesti`'ni çalıştıracak ve **Dağıtımları yönet → Yeni sürüm** ile dağıtacak (URL aynı kalır). Sonra canlı gönderim kontrolü. Tablodaki eski TEST satırları silinebilir.
- **Commit:** `797f200`

### 2026-10-21 15:00 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı yeni `anket.gs`'yi Apps Script'e yapıştırıp **sürüm 2** olarak dağıttı (web uygulaması adresi değişmedi). Canlı uç noktaya iki deneme satırı gönderildi; kullanıcı tabloda doğruladı: başlıkta **Bölüm** ve **Not** sütunları var, bölüm değerleri yazılıyor, 5 sn arayla gelen ikinci satırda "şüpheli" notu var. Anket sayfası (Sayfa 2) uçtan uca çalışır durumda.
- **Not:** Tabloda "TEST … (silinebilir)" deneme satırları var; kullanıcı silecek.
- **Sıradaki adım:** iPad'de canlı deneme. Betik ileride değişirse güncellemeyi kolaylaştırmak için `clasp` kurulumu düşünülebilir (Node.js gerekir; kullanıcı onayı alınmadı). Sonra Sayfa 3 (en çok kullanılan ekipmanlar) — veri kaynağı belirlenmeli.
- **Commit:** `da6f74a`

### 2026-10-21 15:15 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/img/logo-yasar.png` (yeni), `app/index.html`, `app/assets/css/app.css`, `app/sw.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Üst çubuktaki beyaz kutudaki "OC" yazısı yerine kullanıcının verdiği **Yaşar Üniversitesi 25. yıl logosu** konuldu. Logo beyaz kenar boşluklarından kırpılıp (%2 pay) 192×192 kare PNG yapıldı; kutu boyutu (48 px) aynı, logo 3 px iç boşlukla ortalı, `object-fit: contain` ile kesilmeden sığıyor. `sw.js` → `ocinfo-v6`, logo önbellek listesine eklendi. Ana ekran ikonları (icon-180/192/512) değişmedi — hâlâ geçici "OC info".
- **Sıradaki adım:** İstenirse ana ekran ikonları da logoyla yapılabilir. Sonra Sayfa 3.
- **Commit:** `a02561b`

### 2026-10-21 15:25 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/img/icon-180.png`, `app/assets/img/icon-192.png`, `app/assets/img/icon-512.png`, `app/sw.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Geçici "OC info" ana ekran ikonları, Yaşar Üniversitesi 25. yıl logosuyla değiştirildi: beyaz opak zemin, logo ortalı, iOS köşe yuvarlaması için logo çevresinde ~%13 boşluk (orijinal görselden 180/192/512 px). `sw.js` → `ocinfo-v7`.
- **Not:** iOS ana ekran ikonu eklenirken kaydedilir; iPad'de yeni ikon için ana ekrandaki OCinfo kaldırılıp Safari'den yeniden "Ana Ekrana Ekle" yapılmalı.
- **Sıradaki adım:** Sayfa 3 (en çok kullanılan ekipmanlar) — veri kaynağı belirlenmeli.
- **Commit:** `e726277`

### 2026-10-21 16:00 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/istatistik.js` (yeni), `app/data/istatistik.json` (yeni), `tools/veri/istatistik_olustur.py` (yeni), `app/assets/js/app.js`, `app/assets/css/app.css`, `app/sw.js`, `.gitignore`, `AGENTS.md`, `README.md`, `TEAM_STATUS.md`
- **Yapılan iş:** **Sayfa 3 — Kullanım istatistikleri.** Kaynak: kullanıcının verdiği "2025-2026 Eğitim Yılına Ait Ödünç Cihaz Ofisi Verileri.xlsx" (1.199 rezervasyon, 238 kullanıcı, 1 Eylül 2025–30 Eylül 2026). Excel **depoya eklenmedi** (ad soyad içerir); `tools/veri/istatistik_olustur.py` yalnızca anonim sayım küpü üretir (bölüm, sınıf, ay, gün bazında rezervasyon; bölüm-sınıf ve bölüm-sınıf-ay bazında farklı kullanıcı). 5 kişiden az kullanıcılı birimler (Film Tasarımı, Endüstriyel Tasarım, Radyo Program Yapımcısı, Belirtilmemiş) "Diğer"de; Medya Merkezi Müdürlüğü "Medya Merkezi (personel)" olarak ayrı. Sınıf "0" = "Sınıf bilgisi yok / personel". Sayfa: 4 özet kutusu (rezervasyon, farklı kullanıcı, en yoğun ay, en çok kullanan bölüm — personel ve Diğer hariç), kullanıcının seçtiği grafik (Bölüm / Sınıf / Aylar / Haftanın günü), kitle filtresi (Tüm kullanıcılar / Yalnızca öğrenciler = 1–4. sınıf, personel hariç), ölçü (Rezervasyon / Kişi; gün grafiğinde gizli). Kütüphanesiz SVG çubuklar, tek seri tek renk, en yüksek çubuk koyu; çubuğa dokununca ayrıntı ve pay. Hareketsizlikte varsayılan grafiğe döner; yön değişince yeniden çizilir. Sayfa rotasyonda 40 sn. `sw.js` → `ocinfo-v8`.
- **Doğrulama:** Sayımlar Excel'deki "Bölüm Özeti" ile birebir (ör. RTS 276, YMİ 263, toplam 1.199/238). Tarayıcıda tüm görünüm/filtre kombinasyonları, dokunma ayrıntısı, hareketsizlik sıfırlaması; 1080×810, 1024×768, 810×1080'de taşma yok.
- **Not:** Excel'de cihaz/ekipman sütunu yok; "en çok kullanılan ekipman" bu veriyle yapılamaz. Ödünç süresi (iade − rezervasyon) verisi var ama gösterilmedi (çoğu kayıt 3 gün kuralını aşıyor görünüyor; ofisle yorumlanmalı).
- **Sıradaki adım:** Sayfa 4 için ekipman bazlı veri iste. Veri güncellenince AGENTS.md 3.6'daki komutla JSON'u yeniden üret.
- **Commit:** `ef27b1d`

### 2026-10-21 16:10 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/sw.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Service Worker kurulumunda kabuk dosyaları artık `cache: 'reload'` ile sunucudan taze alınıyor; önceden `cache.addAll` tarayıcının HTTP önbelleğinden (GitHub Pages 10 dk) eski kopya alıp yeni sürüm önbelleğine kalıcı yazabilirdi. `ocinfo-v9`. Canlıda Sayfa 3 dosyalarının önbellekte doğru olduğu doğrulandı.
- **Sıradaki adım:** Sayfa 4 için ekipman bazlı veri.
- **Commit:** `1140d80`

### 2026-10-21 16:50 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/anket.js`, `app/assets/js/pages/istatistik.js`, `app/data/istatistik.json`, `tools/veri/istatistik_olustur.py`, `app/assets/css/app.css`, `app/sw.js`, `AGENTS.md`, `README.md`, `docs/ANKET_KURULUM.md`, `TEAM_STATUS.md`
- **Yapılan iş:** **Anket:** gizlilik metni yalnızca "Yanıtlar anonimdir."; **bölüm zorunlu** (seçilmeden "Gönder" pasif, altında "Göndermek için bölümünü seç."; "Diğer"de ad yazılmadan pasif); seçeneklere **Endüstriyel Tasarım** eklendi. **Sayfa 3:** başlık "Ödünç Cihaz Sistemi Kullanım Bilgileri", tarih alt satırı kaldırıldı; yalnızca rezervasyon (kişi ölçüsü ve kitle filtresi kaldırıldı); **Medya Merkezi verisi ve 31 Ağustos 2026 sonrası** dahil değil (850 rezervasyon). Yeni görünümler: **Teslim alma günü** (rezervasyon başlangıç tarihine göre; notla belirtildi) ve **İade günü**. Özet kutuları: rezervasyon, en yoğun ay, en yoğun iade günü, en çok kullanan bölüm. **Çok yıllı hazırlık:** JSON eğitim yılı bazında (`yillar`); betik birden çok Excel alır, yalnızca tamamlanmış yılları yazar, verilen yılları yeniler/diğerlerini korur, sütunları başlık adından bulur (sıra ve ad varyasyonları), bölüm yazımlarını birleştirir, Türkçe büyük/küçük harfe dikkat eder; tarihte saat varsa teslim alma/iade **saati** grafikleri, birden çok yıl varsa **yıl seçimi** ve **Yıllar** grafiği kendiliğinden açılır. `sw.js` → `ocinfo-v10`.
- **Değerlendirme:** Excel'de **saat bilgisi yok** (2.398 tarih değerinin tümü yalnızca gün) → yoğun saat analizi bu veriyle yapılamaz. Gün bazında anlamlı: iadelerin %45'i pazartesi (380/850), hafta sonu iade yok; teslim alma (rezervasyon başlangıcı) da en çok pazartesi (212), ancak 111 rezervasyon hafta sonu başlıyor.
- **Doğrulama:** Anket zorunluluk mantığı ve "Endüstriyel Tasarım" gönderimi (sahte uç nokta). Sayfa 3 tüm görünümleri gerçek veriyle; çok yıllı/saatli yapı **sahte (kişisel veri içermeyen) 2024-2025 dosyasıyla** denendi (farklı başlık sırası/adları, saatli tarihler, yazım farklılıkları) ve ardından gerçek JSON geri yüklendi. 1080×810, 1024×768, 810×1080'de taşma yok. Geçici Excel kopyaları silindi.
- **Sıradaki adım:** Kullanıcı önceki yılların Excel'lerini iletince betiğe verip JSON'u yenile. Saatli veri mümkünse ofisten iste.
- **Commit:** `19b8db0`

### 2026-10-21 17:20 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/istatistik.js`, `app/data/istatistik.json`, `tools/veri/istatistik_olustur.py`, `app/assets/css/app.css`, `app/sw.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Sayfa 3 düzenlemeleri (kullanıcı isteği): kaynak satırı yalnızca "Kaynak: Ödünç Cihaz Ofisi rezervasyon kayıtları."; özet kutusu "Rezervasyon sayısı"; **sınıf bilgisi "0" olan kayıtlar** betikte tamamen çıkarıldı (Medya Merkezi zaten hariç) → 845 rezervasyon; sınıf grafiğinde yalnızca 1–4. **Teslim alma / iade günü** artık çubuk değil **ısı haritası**: satır Pazartesi–Cuma (hafta sonu yok), sütun ay, hücrede sayı yok; tek ton 5 düzey (Çok sakin → Çok yoğun), "Sakin → Yoğun" göstergesi, dokununca "Pazartesi · Aralık 2025 — Çok yoğun". Çubuklar genişletildi (dikey en fazla 110 px / bandın %80'i, yatay 48 px). Dar ekranda ısı haritası ay etiketleri yıl olmadan. `ocinfo-v11`.
- **Doğrulama:** Tüm görünümler 1080×810, 1024×768, 810×1080'de taşmasız; ısı haritasında `.val` (sayı) yok; dokunma metni doğru. Excel geçici kopyası JSON üretildikten sonra silindi.
- **Sıradaki adım:** Önceki yılların Excel'leri gelince betiğe ver.
- **Commit:** `aa70d14`

### 2026-10-21 17:45 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/sw.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 3 sadeleştirildi: **teslim alma / iade günü** görünümleri (ısı haritası) ve saat görünümleri kaldırıldı; aynı veriden gelen "En yoğun iade günü" özet kutusu da kaldırıldı (3 kutu: rezervasyon sayısı, en yoğun ay, en çok kullanan bölüm). Sekmeler yerine **açılır menü**: grafiğin sol üstünde "Bölümlere göre ▼" (dolu üçgen ikon, açıkken döner); seçenekler Bölümlere / Sınıflara / Aylara / **Yıllara göre** (önceki yıllar eklenince dolacak; şimdilik tek çubuk). Varsayılan bölümler; menü seçimden sonra, dışarı dokununca ve hareketsizlikte kapanır. Birden çok yıl varsa menünün yanında yıl seçimi görünür. Kullanılmayan ısı haritası/sekme stilleri silindi. `ocinfo-v12`. Veri betiği değişmedi (gün/saat bilgisi JSON'da duruyor, gösterilmiyor).
- **Doğrulama:** Tüm menü seçenekleri, dışarı dokunma, hareketsizlik sıfırlaması; 1080×810 ve 810×1080'de taşma yok.
- **Sıradaki adım:** Önceki yılların Excel'leri gelince betiğe ver; "Yıllara göre" ve yıl seçimi kendiliğinden dolar.
- **Commit:** `4441dda`

### 2026-10-21 18:20 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/app.js`, `app/assets/js/config.js`, `app/assets/js/pages/rezervasyon.js`, `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/sw.js`, `AGENTS.md`, `README.md`, `TEAM_STATUS.md`
- **Yapılan iş:** **Telefon uyumu.** Kontrolde bulunanlar: üst çubukta başlık 3 satıra bölünüyor ve saat taşıyordu; ankette form kendi içinde kayıyor, "Gönder" yarım kalıyordu; Sayfa 3'te bölüm adları soldan kesiliyordu; telefonda otomatik sayfa geçişi ve "QR'ı telefonunla okut" uygunsuzdu. Düzeltmeler: **telefon modu** (`html.is-phone`, ekranın kısa kenarı < `config.phoneMaxShortSide` = 600): otomatik geçiş, hareketsizlik sıfırlaması, gece yenilemesi kapalı; Sayfa 1'de QR ve güvenlik notu yerine **"Ödünç Cihaz Sistemi'ne git"** düğmesi ve uyarlanmış adım metni (`kiosk-only` / `phone-only` sınıfları). Sıkı üst çubuk (40 px logo, 16 px başlık iki satıra inebilir, 30 px nokta). Anket adımları telefonda üst üste değil normal akışta. İstatistik: dar ekranda bölüm adı çubuğun üstünde; dar sütunlarda ay etiketi tek kelime; telefonda grafik 400 px. `config.js` yorum sırası düzeltildi. `ocinfo-v13`.
- **Doğrulama:** 375×812, 360×740'te tüm sayfalarda yatay taşma 0; yatay telefon (812×375, `is-phone` elle) taşma 0; telefonda 31 sn sonra sayfa değişmiyor; iPad 1080×810'da `is-phone` yok, QR görünür, 31 sn'de otomatik geçiş çalışıyor. Gerçek telefonda denenmedi.
- **Sıradaki adım:** Gerçek iPhone/Android'de canlı adresle dene.
- **Commit:** `6ecddbb`

### 2026-10-21 18:35 — bonartd (Claude Code)
- **Durum:** Tamamlandı (gerçek telefonda doğrulanacak)
- **Dokunulan dosyalar:** `app/assets/css/app.css`, `app/sw.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı bildirimi: "mobilde ilk sayfa tam çıkmıyor". Olası neden: sayfalar üst üste duruyor; aktif olmayanlar yalnızca `opacity: 0; pointer-events: none` idi. iOS Safari'de saydam ama kaydırılabilir bir katman (telefonda Sayfa 3) pointer-events: none olsa bile alttaki sayfanın kaydırmasını yakalayabiliyor → Sayfa 1 aşağı kaydırılamıyor (iPad'de Sayfa 1 kaydırma gerektirmediği için görülmüyordu; Chrome tabanlı önizlemede de oluşmuyor). Düzeltme: aktif olmayan sayfalar geçiş bitince `visibility: hidden` (geçiş animasyonu korunur). `ocinfo-v14`.
- **Doğrulama:** 375×812'de yalnızca aktif sayfa görünür, Sayfa 1 sona kadar kayıyor ve 10. kural görünüyor; geçişler ve Sayfa 3 grafiği doğru. iOS'taki asıl davranış önizlemede yeniden üretilemedi → kullanıcı iPhone'da deneyecek.
- **Sıradaki adım:** Kullanıcıdan gerçek telefonda sonucu al; sorun sürerse ekran görüntüsü iste.
- **Commit:** `7e7291c`

### 2026-10-21 18:45 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı gerçek telefonda doğruladı: `ocinfo-v14` ile (aktif olmayan sayfalar `visibility: hidden`) ilk sayfa artık tam görünüyor ve kaydırılabiliyor. Önceki kayıttaki iOS kaydırma teşhisi doğrulandı.
- **Sıradaki adım:** Önceki yılların Excel verileri gelince Sayfa 3'e ekle; Sayfa 4 (en çok kullanılan ekipmanlar) için cihaz bazlı veri bekleniyor.
- **Commit:** (bu kayıt)

### 2026-11-02 14:35 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/rezervasyon.js`, `app/data/kurallar.json`, `app/assets/js/pages/anket.js`, `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/sw.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteği: sayfa içeriklerine minimalist geliş/gidiş animasyonları; Sayfa 1'de daha az ve daha iri metin, daha çok grafik. **Sayfa 1 yeniden tasarlandı:** QR kartı sadeleşti ("Rezervasyon için okut", büyük QR, adımlar simgeli: Okut › Giriş yap › Talep et; güvenlik notu kaldırıldı); kurallar 10 satırlık liste yerine **zaman şeridi** (Teslim al en erken 11:00 — en fazla 3 gün — İade et en geç 10:00; çizgi soldan çizilir) + **8 simgeli kart** (Online talep, 1 adet, Her gün ayrı talep, Onay şart, Devredilemez, Kontrol ederek al, Eksiksiz iade, Geç iade [kırmızı]). Kart metinleri `kurallar.json` → `ekran` (her kart dayandığı kural numaralarıyla; 10 kuralın tümü kapsanıyor; resmî metin aynı dosyada). Simgeler satır içi SVG (kütüphane yok). Dikeyde kartlar 2 sütun, simge solda; telefonda 2 sütun, zaman şeridi 2 satır. **Animasyonlar:** sayfa geçişi kayma yerine hafif ölçek+solma; `.anim` + `--i` ile sıralı giriş (460 ms, 60 ms arayla); ankette adım değişince yeniden oynar; Sayfa 3'te çubuklar tabandan büyür, değerler sonra belirir; çubuğa dokunma grafiği yeniden çizmez. `prefers-reduced-motion` ile hepsi kapanır. `ocinfo-v15`.
- **Doğrulama:** 1180×820, 1080×810, 1024×768, 810×1080'de Sayfa 1 taşmasız, kart başlıkları taşmıyor (1024'te başlık boyutu genişliğe bağlandı); 375×812 telefonda yatay taşma yok. Animasyonların oynadığı ekran görüntüsü ve hesaplanan stil ile doğrulandı. Gerçek iPad'de akıcılık henüz denenmedi.
- **Sıradaki adım:** iPad'de animasyonların akıcılığını kontrol et. Önceki yılların verisi ve Sayfa 4 için cihaz verisi bekleniyor.
- **Commit:** `8ed51e7`

### 2026-11-02 15:40 — bonartd (Claude Code)
- **Durum:** Tamamlandı (öneri; **uygulama koduna dokunulmadı**, kullanıcı onayı bekleniyor)
- **Dokunulan dosyalar:** `docs/KULLANIM_LOGU.md` (yeni), `docs/ornekler/OCinfo_kullanim_logu_ORNEK_sentetik.xlsx` (yeni), `tools/veri/ornek_log_olustur.py` (yeni), `.gitignore`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı, istatistikler log olarak tutulacaksa önce sentetik örnek ve kayıt yeri bilgisi istedi. Uygulamada şu an kullanım logu yok (yalnızca anket). **Tasarım önerisi** yazıldı: yalnızca etkileşimler + sistem olayları (otomatik döngü kaydedilmez); 12 olay türü; oturum = ilk dokunmadan 90 sn hareketsizliğe; sütunlar Kayıt No/Tarih/Saat/Gün/Cihaz/Oturum/Olay/Sayfa/Ayrıntı/Süre/Sürüm; kişisel veri ve IP yok. **Kayıt yeri:** anket e-tablosunda yeni "Kullanım Logu" sayfası, aynı Apps Script adresine `tur: "log"` toplu POST (yeni izin/adres yok); iPad'de `localStorage` kuyruğu (≤2.000 olay, 5 dk / 50 olayda bir, çevrimdışı bekler). Hacim ~25.000 satır/yıl; eğitim yılı sonunda arşiv önerisi. **Sentetik örnek Excel** (2–15 Kasım 2026, 1.011 olay, 217 kiosk oturumu; sayfalar: Okuma Rehberi, Olay Kaydı, Günlük Özet, Saatlik Yoğunluk) — tek iPad için oturumlar çakışmaz, oturumda en fazla bir anket. `.gitignore`'a `!docs/ornekler/*.xlsx` istisnası.
- **Sıradaki adım:** Kullanıcı örneği inceleyip onaylarsa `docs/KULLANIM_LOGU.md` Bölüm 7'deki adımlarla uygula (betik yeni sürüm dağıtımı kullanıcıda).
- **Commit:** `8731b46`

### 2026-11-02 17:10 — bonartd (Claude Code)
- **Durum:** Tamamlandı (Apps Script yeni sürüm dağıtımı kullanıcıda bekliyor)
- **Dokunulan dosyalar:** `app/assets/js/log.js` (yeni), `app/assets/js/app.js`, `app/assets/js/rotator.js`, `app/assets/js/config.js`, `app/assets/js/pages/{rezervasyon,anket,istatistik}.js`, `app/sw.js`, `tools/google-apps-script/anket.gs`, `docs/KULLANIM_LOGU.md`, `docs/ANKET_KURULUM.md`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı onayıyla **kullanım logu uygulandı** (`docs/KULLANIM_LOGU.md`). `log.js`: olay kuyruğu (`ocinfo-log-kuyruk`, ≤2.000, aşımda "Kayıt kaybı"), kiosk oturumu (K-AAGG-NNN, günlük sayaç; ilk dokunma → başladı, hareketsizlik → bitti + etkin süre), telefon oturumu (T-AAGG-xxxx), toplu gönderim (5 dk / 50 olay / oturum sonu / bağlantı gelince; kapanışta sendBeacon), yalnızca `ok:true` ile silme. Olaylar: Uygulama açıldı, Oturum başladı/bitti, Sayfa değişti (yalnız nokta/kaydırma; rotator'a `onChange` + neden eklendi), Grafik/Yıl/Çubuk seçildi, Anket puan/gönderildi (Kayıt ID)/yarıda bırakıldı (Geri, hareketsizlik — oturum bitmeden yazılır), Rezervasyon bağlantısı açıldı (telefon), Bağlantı koptu/geldi, Gece yenilemesi. `config.appVersion = 'ocinfo-v16'` = `sw.js` CACHE. **anket.gs:** `tur:"log"` dalı → "Kullanım Logu" sayfası (12 sütun, Kayıt No + Alınma zamanı), izinli olay listesi, paket tekrar ayıklama (CacheService 6 sa), ayrı log kotası (120 paket/10 dk); `gunlukOzet()` → "Günlük Özet" + "Saatlik Yoğunluk"; `kurulumTesti` log sayfasını da hazırlar; `takeQuota` önek/sınır parametreli.
- **Doğrulama:** anket.gs sahte Google servisleriyle (JXA) denendi: anket yanıtı çalışıyor; 7 olaylık pakette geçersiz tür ayıklandı (6 yazıldı); aynı paket tekrarında yazılmadı; özet ve saatlik tablo doğru. Tarayıcıda (sahte uç nokta) kiosk oturumunun 11 olayı doğru sırayla tek pakette gitti, kuyruk boşaldı; telefon olayları doğru; eski betik reddederken olaylar kuyrukta kaldı. Gerçek tabloda **henüz denenmedi**.
- **Sıradaki adım:** Kullanıcı yeni `anket.gs`'yi yapıştırıp `kurulumTesti` çalıştıracak ve Dağıtımları yönet → Yeni sürüm ile dağıtacak; isteğe bağlı `gunlukOzet` için günlük tetikleyici. Sonra gerçek tabloda birkaç olay kontrol edilecek.
- **Commit:** `4a70111`

### 2026-11-02 17:30 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı yeni `anket.gs`'yi yeni sürüm olarak dağıttı. Canlı uç noktaya test paketi gönderildi (oturum "TEST", ayrıntı "TEST (silinebilir)"): `{"ok":true,"yazilan":3}` (4 olaydan geçersiz tür ayıklandı), aynı paket tekrarı `duplicate`, boş paket `geçersiz paket`. "Kullanım Logu" sayfasında 3 TEST satırı olmalı; kullanıcı silebilir.
- **Sıradaki adım:** iPad'den gerçek olayların gelmesini izle; istenirse `gunlukOzet` için günlük tetikleyici.
- **Commit:** (bu kayıt)

### 2026-11-02 18:30 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/config.js`, `app/assets/js/pages/anket.js`, `app/assets/js/app.js`, `app/assets/css/app.css`, `app/sw.js`, `AGENTS.md`, `docs/ANKET_KURULUM.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı kararıyla **60 sn bekleme kuralı şimdilik kapatıldı** (`config.surveyCooldownSec: 0`; yoğunluk olursa yeniden açılacak). Teşekkür ekranı bekleme kuralından bağımsız en az 5 sn görünür (`THANKS_SEC`). **Bekleyen yanıt rozeti:** üst çubukta çevrimdışıyken "Çevrimdışı · N yanıt bekliyor" (sarı), bağlıyken gönderilemeyen yanıt varsa "N yanıt gönderiliyor" (mavi), hepsi gidince gizli (`anket.js` → `bekleyenYanit()`, `app.js` her saniye günceller). Bilgi: anket kuyruğunun adet/süre sınırı yok; Safari localStorage ~5 MB → binlerce yanıt; risk süre değil, uygulamanın ana ekrandan silinmesi / Safari verisinin temizlenmesi (belgelere uyarı eklendi). `config.appVersion` ve `sw.js` → `ocinfo-v17`.
- **Doğrulama:** Tarayıcıda (sahte uç nokta): teşekkür 5 sn sonra soru ekranına dönüyor, ikinci yanıt hemen verilebiliyor; rozet "2 yanıt gönderiliyor" → çevrimdışı "Çevrimdışı · 2 yanıt bekliyor" → gönderilince gizli.
- **Sıradaki adım:** —
- **Commit:** `3183cea`

### 2026-11-02 19:30 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/assets/js/config.js`, `app/sw.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 3, Sayfa 1'deki görsel dile taşındı: başlık "Kullanım Bilgileri"; **solda üç özet kartı** — iri toplam ("845 rezervasyon · 2025-2026"), en yoğun ay (iri ay adı + 12 aylık mini çubuk şeridi, en yoğun ay koyu), en çok kullanan bölüm (toplam içindeki payı gösteren halka + iri yüzde + bölüm adı); **sağda büyük grafik** (açılır menü korunarak): bölüm grafiğinde ad çubuğun üstünde, çubuk tüm genişlikte (46 px), dikey çubuklar bandın %84'ü (≤150 px), değerler 17–22 px kalın, etiketler 15–18 px; "En yüksek: …" satırı kaldırıldı, ayrıntı yalnızca çubuğa dokununca (ad · sayı · %). Halka ve ay şeridi de girişte animasyonlu. Dar sütunda ay etiketi tek kelime (eşik 80 px). Dikeyde kartlar üstte 3 sütun; telefonda alt alta. `ocinfo-v18`.
- **Doğrulama:** 1080×810, 1024×768, 810×1080 ve 375×812'de taşma yok; aylar grafiğinde etiket çakışması yok (12 ay); özet kartları ve tüm grafik türleri doğru; log çağrıları (grafik/yıl/çubuk) korunuyor.
- **Sıradaki adım:** —
- **Commit:** `d64d0c9`

### 2026-11-02 21:00 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `tools/veri/istatistik_olustur.py`, `tools/veri/sorumlu_bolum.ornek.json` (yeni), `.gitignore`, `app/data/istatistik.json`, `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/assets/js/config.js`, `app/sw.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcının verdiği "2016-2025 Eğitim Yıllarına Ait Ödünç Cihaz Ofisi Verileri.xlsx" (sayfalar "15-16 Kayıtlar" … "25-26 Kayıtlar"; "Bölümler"/"Kullanıcılar" özetleri atlandı) Sayfa 3'e eklendi. **Betik:** yıl sayfa adından; aynı yıl iki kaynakta varsa kaydı çok olan seçilir (2025-26 için ayrı dosya, 845 kayıt; eski dosyadaki 4 kayıtlık parça elendi); Medya Merkezi ve sınıf "0" hariç, boş sınıf dahil (bilinmiyor); bölümü belirtilmemiş kayıtlar kullanıcının verdiği 14 kişilik proje sorumlusu → bölüm eşlemesiyle bağlandı (1.526 kayıt) — eşleme kişi adı içerdiği için depoda değil, yerel `tools/veri/sorumlu_bolum.json`'da (.gitignore; depoda adsız şablon `sorumlu_bolum.ornek.json`); Film Tasarımı ve Endüstriyel Tasarım kendi adıyla; "Animasyon" → Çizgi Film ve Animasyon, "Yeni Medya ve Gazetecilik" → Yeni Medya ve İletişim; diğer birimler (Video Tasarımcısı, Web Ofisi, Sosyal Medya, Radyo Program Yapımcısı vb.) "Diğer"; "5 kişiden az → Diğer" kuralı kaldırıldı; kısmi yıl işareti (2015-16: Ocak–Ağustos 2016); veri küpü bölüm × sınıf × ay'a indirildi (269 KB → 39 KB). Sonuç: 11 yıl, **10.370 rezervasyon**. **Sayfa 3:** yıl seçimi açılır menü ("2025-2026 ▼", kısmi yıllar işaretli), "Yıllara göre" 11 sütun (dar ekranda "15-16"); "Belirtilmemiş" çubuk değil not satırında ("Bölüm bilgisi olmayan 1.613 kayıt (%84) grafikte yok."); sınıf görünümünde bilinen sınıf oranı notu; kısmi yıl notu; "En çok kullanan" Diğer ve Belirtilmemiş'i saymaz. `ocinfo-v19`.
- **Doğrulama:** Toplamlar betik çıktısıyla aynı; JSON'da ad yok; 1080×810 ve 375×812'de taşma yok; yıl menüsü telefonda kaydırılabilir; tüm görünüm/yıl kombinasyonları denendi. Geçici Excel kopyaları silindi.
- **Açık konu:** Eski yıllarda bölümsüz kaydın çoğunda proje sorumlusu da boş (4.249). Eşlemede olmayan ve çok kaydı olan başka proje sorumluları da var (en kalabalık 9 kişi ~1.300 kayıt); kullanıcıya soruldu. (Adlar burada yazılmaz.)
- **Commit:** `b3d7f49`

### 2026-11-02 21:40 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/data/istatistik.json`, `app/sw.js`, `app/assets/js/config.js`, `TEAM_STATUS.md` (+ yerel, depoda olmayan `tools/veri/sorumlu_bolum.json`)
- **Yapılan iş:** Kullanıcı, önceki kayıtta açık kalan 9 proje sorumlusunun bölümlerini bildirdi (7'si bir bölüme, 1'i "Diğer"e); yerel eşleme 14 → 23 kişi. Veri yeniden üretildi: proje sorumlusundan bölüme bağlanan kayıt 1.526 → 2.836; ör. 2016-17'de bölüm bilgisi olmayan oran %84 → %61. Toplam değişmedi (10.370). JSON'da ad yok; geçici Excel kopyaları silindi. `ocinfo-v20`.
- **Not:** Kalan "belirtilmemiş" kayıtların çoğunda proje sorumlusu da boş; bunlar eşlemeyle çözülemez.
- **Sıradaki adım:** —
- **Commit:** `33bae44`

### 2026-11-02 22:10 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 3'teki açıklama satırı tamamen kaldırıldı: "Bölüm bilgisi olmayan … kayıt grafikte yok", "Sınıf bilgisi olan kayıtlar …" ve "2015-2016 kısmi yıldır" notları; yıl menüsündeki ve "Yıllara göre" etiketlerindeki "(kısmi)" ekleri. Grafik ve veri değişmedi (Belirtilmemiş yine çubuk olarak çizilmez). JSON'daki `kismi` alanı korunuyor ama gösterilmiyor. `ocinfo-v21`.
- **Doğrulama:** Bölüm / sınıf / yıllar görünümlerinde ve 2015-2016 seçiliyken sayfada "kısmi", "grafikte yok", "Sınıf bilgisi" metni yok; taşma yok.
- **Sıradaki adım:** —
- **Commit:** `fcc74d2`

### 2026-11-02 22:45 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/istatistik.js`, `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle "Bölümlere göre" çubukları kalınlaştırıldı: geniş grafikte çubuk satır yüksekliğinin %80'i (≤76 px; 1080×810'da 53 px, dikeyde 56 px), bölüm adı çubuğun **içinde** beyaz kalın yazı; ad sığmazsa çubuğun sağında, sığmıyorsa yazı 13 px'e kadar küçülür (gerçek yazı genişliği `getComputedTextLength` ile ölçülür); değer yazısı 17–24 px. Dar grafikte (telefon, < 560 px) ad çubuğun üstünde, çubuk ≤52 px; telefonda grafik yüksekliği 420 → 560 px (çubuk 38 px). `ocinfo-v22`.
- **Doğrulama:** 1024×768 ve 810×1080'de 11 yılın hepsinde ad/değer taşması yok (dışarıdaki ad en az 18 px); 375×812'de taşma yok.
- **Sıradaki adım:** —
- **Commit:** `bfd6c0b`

### 2026-11-02 23:30 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/ekipman.js` (yeni), `app/data/ekipmanlar.json` (yeni), `app/assets/img/ekipman/*.jpg` (yeni, 10 dosya), `app/assets/js/app.js`, `app/assets/js/log.js`, `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcının verdiği "Alınan Ekipmanlar-2026.pdf" listesinden **Sayfa 4 — "Sisteme yeni eklenen ekipmanlar"** eklendi. PDF'teki 10 ürün görseli çıkarıldı, beyaz zemine JPEG (520 px, toplam ~245 KB) olarak `assets/img/ekipman/`'a kondu. Yatay iPad'de 5×2 görselli kart (görsel büyük, altında cihaz adı + model, sağ üstte "N adet"), dikey iPad'de 2×5 (görsel solda), telefonda 2 sütun kayan liste. Başlıkta "10 çeşit · 26 adet". Karta dokununca görsel büyür; dokununca / hareketsizlikte kapanır. Yeni log olayı yok (yalnızca sayfa adı "4 · Yeni Ekipmanlar"). `ocinfo-v23`.
- **Doğrulama:** 1080×810, 1024×768, 810×1080 ve 375×812'de taşma ve kaydırma yok (telefonda dikey kayar), tüm görseller yükleniyor, büyütme penceresi ekrana sığıyor. Geçici PDF kopyası silindi.
- **Sıradaki adım:** Gerçek iPad'de görsel netliği kontrolü; yeni ekipman geldikçe JSON + görsel eklenir.
- **Commit:** `4cd5a9a`

### 2026-11-02 23:55 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/ekipman.js`, `app/data/ekipmanlar.json`, `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 4'te "Görseller temsilidir." notu kaldırıldı; görsel büyütme penceresi yerine **dönen kart** yapıldı: karta dokununca kart 3B döner (yalnızca transform), lacivert arka yüzde cihaz adı ve **3 temel özellik** görünür; aynı anda tek kart açık, tekrar dokununca / başka karta dokununca / hareketsizlikte ön yüze döner. Ön yüzün sağ altında küçük "çevir" simgesi. Özellikler üretici/satıcı sayfalarından derlendi (`ekipmanlar.json` → `ozellik`; ör. FX30 Super 35 26 MP, 4K 120p; Osmo Pocket 4 1 inç, 4K 240 fps; VB99 Lite 99 Wh, USB-C PD 65 W; MK290XTA3 ~171 cm). `ocinfo-v24`.
- **Doğrulama:** 1080×810, 1024×768, 810×1080 ve 375×812'de hiçbir arka yüzde taşma yok, sayfa kaydırması yok (telefonda dikey kayar); reset() açık kartı kapatıyor.
- **Not:** Aktif çalışma satırı bu kısa düzeltmede eklenmedi (tek oturum, aynı dosyalar).
- **Sıradaki adım:** Özellik metinlerini ofis personeli kontrol edebilir.
- **Commit:** `24b5223`

### 2026-11-03 00:10 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/ekipman.js`, `app/sw.js`, `app/assets/js/config.js`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 4 kartlarının ön yüzünde **marka ve model üstte kalın** (ör. "DJI Osmo Pocket 4"), **ürün adı altta** (ör. "Gimballi El Kamerası"). Arka yüz değişmedi. `ocinfo-v25`.
- **Doğrulama:** 1024×768, 810×1080 ve 375×812'de taşma ve sayfa kaydırması yok.
- **Not:** Tek satırlık düzeltme; aktif çalışma satırı eklenmedi.
- **Sıradaki adım:** —
- **Commit:** `a819ab2`

### 2026-11-03 09:05 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/rotator.js`, `app/assets/js/app.js`, `app/assets/js/log.js`, `app/assets/js/pages/ekipman.js`, `app/assets/js/pages/istatistik.js` (yalnızca başlık yorumu), `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı bildirimi: tablette yeni ekipman kartları kayıyor, üst üste biniyor, boyutları farklı (telefonda düzgün). **Düzeltme:** kart artık ızgara hücresine mutlak konumla oturuyor (`.eq-item` relative, kart/iç/yüzler `position:absolute`), görsel de kendi alanına mutlak oturuyor (`object-fit: contain`) — görselin doğal boyutu ve uzun adlar kartı büyütemez; yatay iPad'de yazı alanı sabit yükseklikte (3 satırlık ad), böylece tüm görseller eşit; telefonda kart 250 px. **Sayfa sırası:** Yeni ekipmanlar 3., Kullanım bilgileri 4. sayfa (log adları "3 · Yeni Ekipmanlar", "4 · Kullanım Bilgileri"; eski log satırlarında eski numaralar kalır). **Parmakla kaydırma:** iPad'de pointer olayları sayfa kaydırılınca `pointercancel` ile iptal olduğu için kaydırma çalışmıyordu; dokunmada `touchstart/touchend`, farede pointer kullanılıyor; eşik 50 px ve hareket belirgin yatay olmalı (|dx| > 1,5·|dy|), form alanlarında ve açık menüde çalışmaz. Sağdan sola → sonraki, soldan sağa → önceki sayfa; geçişte sayfa kayış yönünde yana kayarak çıkar, karşı taraftan girer (`--x`, yalnızca transform/opacity). `ocinfo-v26`.
- **Doğrulama:** 1080×810, 1024×768, 810×1080, 375×812'de 10 kartın hepsi aynı boyutta, çakışma 0, taşma 0, sayfa kaydırması yok (telefonda dikey kayar); dönen kart arka yüzü taşmıyor. Dokunma olayı benzetimiyle: sola kaydırma ileri, sağa geri, dikey hareket sayfa değiştirmiyor. Gerçek iPad Safari 15.5'te henüz denenmedi.
- **Not:** Kısa düzeltme; aktif çalışma satırı eklenmedi.
- **Sıradaki adım:** iPad'de kartlar ve kaydırma kontrol edilmeli.
- **Commit:** `3dc1a7e`

### 2026-11-03 09:40 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/css/app.css`, `app/assets/js/config.js`, `app/assets/js/app.js`, `app/assets/js/pages/istatistik.js`, `app/sw.js`, `AGENTS.md`, `README.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle (1) Sayfa 1 zaman şeridinde "Teslim al / İade et" etiketleri 16 → `clamp(20px, 3.3vh, 30px)` (1080×810'da 27 px), "en erken / en geç" 14 → `clamp(16px, 2.4vh, 22px)` (19 px); saatler 36 px — etiketler hep saatlerden küçük; telefonda 20 / 16 px. (2) Otomatik geçiş **6 sn** (`rotationSec`), istatistik sayfasının 40 sn istisnası kaldırıldı. (3) Dokununca geçiş durur; son dokunuştan **45 sn** (`idleTimeoutSec`) sonra açık formlar/kartlar sıfırlanır ve geçiş **bulunulan sayfadan devam eder** (eskiden ana sayfaya dönüyordu). `ocinfo-v27`.
- **Doğrulama:** Ölçüldü: sayfalar 5→11→17 sn'de döndü; 19. sn'de dokunuş → 64. sn'ye kadar aynı sayfa, 71. sn'de sonraki sayfa. Zaman şeridi 1080×810, 810×1080 ve 375×812'de taşmıyor.
- **Not:** Kısa düzeltme; aktif çalışma satırı eklenmedi.
- **Sıradaki adım:** —
- **Commit:** `378606b`

### 2026-11-11 14:55 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/takvim.js` (yeni), `app/assets/js/rotator.js`, `app/assets/js/app.js`, `app/assets/js/log.js`, `app/assets/js/pages/anket.js`, `app/assets/js/pages/ekipman.js` ve `istatistik.js` (yalnızca başlık yorumu), `app/assets/css/app.css`, `app/index.html`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `tools/veri/ornek_log_olustur.py`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle (1) Anket ilk adımının en altına ortalı bilgilendirme notu ("Bu değerlendirme, hizmet kalitesinin iyileştirilmesi amacıyla yapılmaktadır. Katılım gönüllüdür ve kişisel veri toplanmamaktadır."), 16 px (ipucu 18 px). (2) **Yeni Sayfa 3 — Cihaz takvimi:** https://odunccihaz.yasar.edu.tr/takvim/ tam sayfa çerçevede; sandbox (form gönderimi/açılır pencere/üst pencere yok), takvim dışına gidilirse hemen geri yüklenir; çerçeve içi dokunuşlar kiosk'a ulaşmadığından saydam perde: ilk dokunuş geçişi durdurur ve kaydırmayı kiosk'a verir, perde kalkar, 15 sn sonra geri gelir; boşta 10 dk'da bir ve hareketsizlikte yeniden yüklenir. Ekipmanlar 4., Kullanım bilgileri 5. sayfa (log adları güncellendi). AGENTS.md 3.6'daki "rezervasyon sistemi gömülmez" kuralına bu sayfa için istisna ve korumalar yazıldı. (3) **Noktalar yerine tarayıcı benzeri sekmeler** (kapatma düğmesi yok, simge + ad; etkin sekme sahneye bağlanır, altındaki çizgi sonraki sayfaya kalan 6 sn'yi gösterir, dokunulunca gizlenir); telefonda etkin olmayan sekmeler yalnızca simge. Log nedeni `nokta` → `sekme`. `ocinfo-v28`.
- **Doğrulama:** 1080×810, 1024×768, 810×1080, 375×812'de sekmeler kısaltmasız, sayfalar taşmıyor; anket notu en altta ortalı. Takvim çerçevede yükleniyor; "Sisteme giriş"e basınca ~1 sn içinde takvime geri dönüyor; perde üzerinde sola kaydırma sonraki sayfayı açıyor ve süre çizgisi duruyor. Gerçek iPad'de henüz denenmedi.
- **Not:** Aktif çalışma satırı eklenmedi (tek oturum). Takvim iPad çevrimdışıyken gösterilemez (dış site).
- **Sıradaki adım:** iPad'de takvim kaydırması ve sekmeler kontrol edilmeli.
- **Commit:** `f7bac17`

### 2026-11-11 15:00 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle takvim sayfasında sitenin üst kısmı ("Genel Bakış" sekmesi, "Cihaz Talebinizi Yapınız", "Sisteme Giriş" düğmesi, bilgi kutusu) gizlendi; görünüm renk açıklamasından başlıyor. Dış siteye erişilemediği için çerçeve `--tk-kirp` kadar yukarı kaydırılıyor (iPad 196 px, telefon 230 px; renk açıklaması 1080/810 genişlikte 207 px, 375'te 241 px'te ölçüldü). `ocinfo-v29`.
- **Doğrulama:** 1080×810, 810×1080 ve 375×812'de takvim renk açıklamasından başlıyor, üst kısım görünmüyor.
- **Not:** Site düzeni değişirse kırpma değeri yeniden ölçülmeli. Kısa düzeltme; aktif çalışma satırı eklenmedi.
- **Sıradaki adım:** —
- **Commit:** `0e02a91`

### 2026-11-11 15:15 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/css/app.css`, `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle takvimde sekmelerle renk açıklaması arasına boşluk: kırpma iPad 196 → 186 px, telefon 230 → 221 px; bilgi kutusu yine görünmüyor, renklerin üstünde sitenin kendi zemininde ~20 px boşluk kalıyor. `ocinfo-v30`.
- **Doğrulama:** 1080×810'da sekme ile renkler arasında boşluk var, bilgi kutusundan iz yok.
- **Not:** Kısa düzeltme; aktif çalışma satırı eklenmedi.
- **Sıradaki adım:** —
- **Commit:** `0d998b9`

### 2026-11-11 15:25 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/app.js`, `app/assets/js/pages/takvim.js`, `app/assets/js/log.js`, `app/assets/css/app.css` (yorum), `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle Sayfa 3'ün adı "Cihaz takvimi" → **"Rezervasyon takvimi"** (sekme, sayfa başlığı, çerçeve başlığı, log adı "3 · Rezervasyon Takvimi"). `ocinfo-v31`.
- **Doğrulama:** 768×1024'te (en dar iPad) beş sekme adı da kısaltmasız sığıyor.
- **Not:** Kısa düzeltme; aktif çalışma satırı eklenmedi. Eski log satırlarında "3 · Cihaz Takvimi" kalır.
- **Sıradaki adım:** —
- **Commit:** `2382050`

### 2026-11-11 15:35 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `app/assets/js/pages/takvim.js` (silindi), `app/assets/js/app.js`, `app/assets/js/log.js`, `app/assets/css/app.css`, `app/assets/js/pages/ekipman.js` ve `istatistik.js` (yalnızca başlık yorumu), `app/sw.js`, `app/assets/js/config.js`, `AGENTS.md`, `TEAM_STATUS.md`
- **Yapılan iş:** Kullanıcı isteğiyle **Rezervasyon takvimi sayfası kaldırıldı** (modül, stiller, sekme, SW kaydı, AGENTS.md 3.6 istisnası ve tablo satırı). Sıra yeniden: 1 Kurallar, 2 Anket, 3 Yeni ekipmanlar, 4 Kullanım bilgileri (log adları buna göre). Sekmeler ve anket notu yerinde. `ocinfo-v32`.
- **Doğrulama:** Yerelde 4 sayfa ve 4 sekme yükleniyor, sayfa hatası yok.
- **Not:** Takvim sayfası geri istenirse `2382050` commit'indeki `pages/takvim.js` ve `.tk` stilleri kullanılabilir. Kısa değişiklik; aktif çalışma satırı eklenmedi.
- **Sıradaki adım:** —
- **Commit:** `7ce464c`

### 2026-11-19 16:10 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `docs/ANKET_KURULUM.md`, `TEAM_STATUS.md` (+ anket e-tablosunda yeni "Haftalık Özet" sekmesi; depoda değil)
- **Yapılan iş:** Kullanıcı isteğiyle anket e-tablosuna ilk sekme olarak **"Haftalık Özet"** eklendi (Sheets bağlantısıyla). Yalnızca formül (betik/tetikleyici yok, `TODAY()` ile kendini günceller): son tamamlanan hafta (pzt–paz) yanıt sayısı, ortalama puan, önceki haftayla fark, 5→1 puan dağılımı (█ çubuklarıyla), görüş yazan ve şüpheli sayısı, başından beri toplam/ortalama; son 8 hafta tablosu ve sütun (yanıt) + çizgi (ortalama) grafiği. Görüş metinleri gösterilmiyor. Tablo yerel ayarı tr_TR → formül ayırıcısı `;`. `docs/ANKET_KURULUM.md`'ye bölüm eklendi. Ayrıca bu Mac'te "OCinfo haftalık anket özeti" zamanlanmış görevi (pazartesi 09:00, Claude uygulaması) kuruldu.
- **Doğrulama:** 9–15 Kasım için 6 yanıt / 4,7; önceki hafta 21 / 4,4; toplam 31 / 4,4 — ham veriden elle hesaplananla aynı.
- **Sıradaki adım:** "Yanıtlar" sütun sırası değişirse Haftalık Özet formülleri güncellenmeli.
- **Commit:** (bu kayıt)

### 2026-12-14 13:55 — bonartd (Claude Code)
- **Durum:** Tamamlandı
- **Dokunulan dosyalar:** `docs/ANKET_KURULUM.md`, `TEAM_STATUS.md` (+ anket e-tablosundaki "Haftalık Özet" sekmesi; depoda değil)
- **Yapılan iş:** Kullanıcı isteğiyle Haftalık Özet sekmesi güncellendi: "Son 8 hafta" yerine anketin başladığı haftadan (2 Kasım) bu yana tüm haftalar (`SEQUENCE` + `COUNTIFS`/`BYROW`; her hafta kendiliğinden bir satır uzar), grafik bu aralığa bağlandı; dönem boyunca **bölümlere göre** yanıt/ortalama tablosu (`QUERY`, F30) eklendi; üstteki geçen/önceki hafta hücreleri doğrudan formüle çevrildi. Not: dizi içinde `AVERAGEIFS` çalışmıyor, haftalık ortalama `BYROW(LAMBDA)` ile. Ayrıca kullanıcıya masaüstünde tek sayfalık Word raporu hazırlandı (3 Kasım – 14 Aralık; Medya Merkezi personelinin 2 yanıtı hariç: 68 yanıt, ort. 4,1); rapor depoya eklenmedi.
- **Doğrulama:** Haftalık değerler önceki tabloyla aynı (21/4,4 · 6/4,7 · 9/4,1 · 11/4,2 · 8/3,5 · 13/3,5); bölüm tablosu ham veriden hesaplananla aynı. Sekmenin görünümü tarayıcıda oturum kapalı olduğundan görülemedi.
- **Sıradaki adım:** —
- **Commit:** (bu kayıt)
