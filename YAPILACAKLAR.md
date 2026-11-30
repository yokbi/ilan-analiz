# İlan Analiz — Yapılacaklar

Son ölçüm: **2026-10-24** · Dal: `main` (`242f68f`) + mağaza ekran görüntüleri ve sürüm akışı

Bu dosya açık işlerin tek listesidir. Her madde ya **bende** (kod tarafı, bu
depoda yapılabilir) ya **sizde** (hesap, anahtar, para veya hukuki karar
gerektirir). Ayrıntılı gerekçeler
[`TEST-HAZIRLIGI-YAPABILECEKLERIM.md`](TEST-HAZIRLIGI-YAPABILECEKLERIM.md) ve
[`TEST-HAZIRLIGI-YAPAMAYACAKLARIM.md`](TEST-HAZIRLIGI-YAPAMAYACAKLARIM.md)
dosyalarındadır; burada yalnız **kalan iş** durur.

---

## 0. Bugünkü durum (ölçüldü, varsayılmadı)

| | |
|---|---|
| Test | **396 geçiyor / 0 kırık** — `shared` 107, `extension` 286, `backend` 3 |
| Test dosyası | 28 |
| Eksik/bozuk ilan | **Teste bağlı** — `extension/test/eksikAlan.test.ts` (tek alan) ve `fixtureEksik.test.ts` (4 elle kurulmuş fixture: eksik, fiyatsız, farklı düzen, arabam eksik) |
| Tip denetimi | Üç paket de temiz (`pnpm -r exec tsc --noEmit`) |
| CI | **Var** — `.github/workflows/ci.yml`; tip, test, iki hedefin paketi ve uçtan uca koşuyor |
| Uçtan uca | **Var** — `extension/e2e/uzanti.spec.ts`, uzantı yüklü gerçek Chromium (11 test; iki renk şeması ve beş görüntü alanı dahil) |
| Tema | **Koyu + açık** — panel, liste widget'ları ve popup sistem temasını izliyor (`prefers-color-scheme`). Metin/zemin çiftleri iki palette de WCAG AA ≥ 4.5 — `extension/test/kontrast.test.ts` |
| Zoom / dar pencere | Panel %100, %200, %300 zoom'da ve 360 / 300 px genişlikte ekranda kalıyor, yatay taşmıyor — `e2e/uzanti.spec.ts` "panel taşmıyor" |
| Popup durumları | Yükleniyor / boş / hata / kayıtlı — hiçbir yol popup'ı kilitli bırakmıyor (depo okuma, kaydetme, silme hataları ve Google 5xx ayrı mesajla). `extension/test/anahtar.test.tsx` |
| Desteklenen site | 2 (sahibinden.com, arabam.com) |
| Mağaza ekran görüntüleri | **Üretiliyor** — `npm run magaza:ekran` (extension içinde): 1280×800, dört PNG (detay koyu/açık, liste, popup) → `extension/magaza/ekranlar/`. Uçtan uca testlerle aynı kurulum (`e2e/baglam.ts`), ağ yok |
| Sürüm / değişiklik notu | **Akış var** — `npm run surum -- patch\|minor\|major` manifest sürümünü artırıp `extension/DEGISIKLIKLER.md`'ye başlık açıyor; `npm run paket` notu boş ya da sürümü geçersizse zip üretmiyor. `extension/test/surum.test.ts` |
| Mağaza gizlilik metinleri | **Hazır** — `extension/magaza/izin-gerekceleri.md`: tek amaç, `storage`, üç host izni, uzak kod, veri beyanı. Manifest'le ayrışırsa `extension/test/magazaMetni.test.ts` patlar |

Ölçüm komutları:

```bash
pnpm install --frozen-lockfile
pnpm -r test
pnpm -r exec tsc --noEmit
```

---

## 1. Kod tarafı — bu depoda yapılabilir

### 1.1 Ayrıştırıcı dayanıklılığı · öncelik: yüksek

Kod tarafında açık madde kalmadı. Eksik/bozuk ilan fixture'ları diğerleri gibi
**elle kuruldu**; gerçek sitenin eksik ilanı nasıl gösterdiğini bilmiyoruz.
2.2'deki canlı kontrolde eksik alanlı bir ilan görürseniz HTML'ini kaydedip
verin, gerçek örnek olarak eklenir.

### 1.2 Arayüz · öncelik: orta

Kod tarafında açık madde kalmadı.

> Zoom / dar pencere denetiminde iki gerçek kusur bulunup düzeltildi: panel
> `top: 90px` + `max-height: 84vh` ile kuruluyordu; %200 zoom'da (640×360 CSS
> görüntü alanı) alt kenarı 32 px, %300'de 52 px ekran dışına taşıyor, panelin
> sonu kaydırılamıyordu. Sabit 344 px genişlik 376 px'ten dar pencerede sol
> kenarı dışarı itiyordu (300 px'te −60). Boyutlar artık görüntü alanına bağlı.
> Zoom, görüntü alanı küçültülerek ölçülüyor — tarayıcının kendi zoom'u CSS
> açısından aynı şey.

> Kontrast denetimi sırasında üç gerçek kusur bulunup düzeltildi: koyu temada
> `--metin3` (küçük etiketler, placeholder) 2.9–3.2:1'deydi; liste rozetlerinin
> beyaz yazısı renkli zeminde 2.4–3.6:1'deydi; skor kutusundaki "10 üzerinden"
> yarı saydamlıkla soluklaşıyordu. Açık tema fixture üzerinde gerçek Chromium'da
> çizilip bakıldı; canlı
> sahibinden sayfasının üstünde gözle bakılması 2.2'deki kontrole dahil.

> Popup gözden geçirmesinde dört gerçek kusur bulunup düzeltildi: depo okuması
> reddedilince popup sonsuza dek "Yükleniyor…"da kalıyordu; doğrulanan anahtar
> kaydedilemezse düğme "Doğrulanıyor…"da kilitleniyordu; silme hatası sessizce
> yutuluyordu; Google'ın 5xx arızası "anahtar geçerli değil" diye gösterilip
> kullanıcıya sağlam anahtarını attırıyordu.

> Gemini isteğinin süresi yoktu: asılı kalan bir yanıt paneli sonsuza dek "Analiz
> ediliyor…"da bırakıyordu. Artık 60 sn sonra iptal ediliyor (gövde okuması dahil),
> panel "Google bir dakika içinde cevap vermedi" diyor ve analiz ikinci kez denemiyor.

> Stil sızıntısı bu listede **yok**: panel `attachShadow` ile Shadow DOM içine
> kuruluyor, sitenin CSS'i panele geçemiyor. Bakıldı, risk yok.

### 1.3 Mağaza için kod tarafı hazırlık · öncelik: orta

Kod tarafında açık madde kalmadı.

> Ekran görüntüleri kaydedilmiş fixture sayfalarının üstünde çekiliyor; fixture'larda
> sitenin kendi CSS'i yok, bu yüzden panelin arkasındaki sayfa biçimsiz görünüyor.
> Panel, liste rozetleri ve popup gerçek paketten çiziliyor. Daha vitrinlik bir görüntü
> isterseniz 2.2'deki canlı kontrolde gerçek bir ilan sayfasında 1280×800 pencereyle
> elle çekin; bu betik o zaman yalnız arayüz değişikliklerinin takibi için kalır.

### 1.4 Yeni site desteği · öncelik: düşük

- [ ] Üçüncü bir ilan sitesi adaptörü. Maliyeti yaklaşık 130 satır —
      yordamı [`CONTRIBUTING.md`](CONTRIBUTING.md)'de.
      Depo sahibi siteleri seçti: önce **letgo** (`https://www.letgo.com/araba_c15706`
      ve tekil ilanlar), sonra **dod.com.tr**; her biri ayrı PR.
      **Engel (2026-11-30): iki sitenin de gerçek sayfası bulut ortamından alınamadı.**
      - `www.letgo.com`: her URL (ana sayfa dahil) Akamai "Challenge Validation"
        sayfası (JS ile çözülen kripto bulmaca, ~1,9 KB) döndürüyor; ilan HTML'i,
        `__NEXT_DATA__` ya da veri ucu görünmüyor. `robots.txt` erişilebilir.
      - `www.dod.com.tr`: her URL (`robots.txt` dahil) Cloudflare yönetilen
        doğrulaması döndürüyor (HTTP 403, `cf-mitigated: challenge`). 403 vekil
        sunucudan değil Cloudflare'den geliyor; ek alan adı izni çözmez.
      - Doğrulamayı otomatik tarayıcıyla aşmak sitenin bot korumasını atlatmak
        olur — yapılmadı. Yapıyı tahmin ederek fixture yazmak da yasak
        (CONTRIBUTING). Bu yüzden adaptör kodu yazılmadı.
      - 👤 **Çözüm:** kendi tarayıcınızda bir letgo araba liste sayfasını ve bir
        tekil ilanı açıp "Farklı kaydet → Web sayfası, yalnız HTML" ile kaydedin
        (dod için de aynısı) ve depoya/oturuma verin. Kişisel alanlar
        (ad, telefon, mahalle) fixture'a alınırken maskelenecek; adaptör o
        HTML'den yazılır.
      - Hukuk notu (→ 2.5): letgo `robots.txt` genelde `Allow: /`; `/api/`,
        filtreli arama ve sohbet yolları tarayıcılara kapalı. İçerik betiği
        kullanıcının açtığı sayfayı okuduğu için tarama sayılmaz, ama letgo'nun
        `/api/` uçlarından veri çekmek hem `robots.txt`'e hem "kendiliğinden istek
        yok" kuralına aykırı olur — adaptör yalnız DOM'u okumalı. Kullanım
        şartları sayfaları da aynı doğrulamanın arkasında olduğu için okunamadı;
        dod.com.tr'nin `robots.txt`'i de okunamadı.

### 1.5 CI maliyeti · öncelik: düşük

- [x] CI yalnız `pull_request` ve `main` push'unda koşuyor (`on: push: branches: [main]`,
      2026-09-09'dan beri; 2026-11-25'te doğrulandı). Özellik dallarına her push'ta koşmuyor.

---

## 2. Sizde — hesap, anahtar, para veya hukuki karar

### 2.1 Gerçek Gemini anahtarıyla deneme · öncelik: yüksek

Ürünün ana özelliği hiç canlı koşulmadı. Testler sahte yanıtlarla yeşil.

- [ ] Kendi anahtarınızla birkaç gerçek ilan analiz edin.
- [ ] Modelin döndürdüğü metin şemayı bozuyor mu?
- [ ] Analiz **kalitesi** makul mü (pazarlık hedefi, kilometre yorumu)?
- [ ] İlan başına gerçek token ve gecikme ne kadar?
- [ ] Gerçek 429 (kota) davranışı. Kod 429'u yakalıyor ve testi var; kotanın
      nerede bittiği bilinmiyor.

### 2.2 Canlı sayfa doğrulaması · öncelik: yüksek, tekrarlayan

- [ ] **Ayda bir** gerçek bir ilan sayfası açıp panelin doğru okuduğunu gözle
      kontrol edin. Site bir sınıf adını değiştirdiğinde uzantı sessizce yanlış
      okur ve hiçbir test bunu haber vermez.

### 2.3 Firefox'ta gerçek yükleme · öncelik: orta

`build.mjs` Firefox hedefini üretiyor ve CI paketi derliyor, ama paket **hiç
gerçek bir Firefox'ta açılmadı.**

- [ ] `about:debugging` üzerinden geçici yükleme.
- [ ] Event page'in uyku/uyanma döngüsünde veri kaybı var mı?
- [ ] `storage` davranış farkları ve panelin görünümü.

### 2.4 Mağaza yayını · öncelik: orta

- [ ] Chrome Web Store geliştirici hesabı (5 USD tek seferlik).
- [ ] Firefox AMO hesabı (ücretsiz).
- [ ] Gizlilik politikası sayfasının bir yere kurulması — `backend/` bunu
      sunmak için var, `package.json`'da `railway` betiği hazır.
- [ ] Mağaza listesine ekran görüntülerini (`npm run magaza:ekran`) ve
      `extension/DEGISIKLIKLER.md`'deki sürüm notunu yüklemek.
- [ ] Chrome panelinin **Privacy practices** sekmesine
      [`extension/magaza/izin-gerekceleri.md`](extension/magaza/izin-gerekceleri.md)
      metinlerini yapıştırmak. İletişim e-postası ve şirket adı gizlilik
      politikasında hâlâ varsayılan (`ILETISIM_EPOSTA`, `SIRKET_ADI`).
- [ ] Mağaza incelemesi. Geniş host izni + harici API çağrısı yapan uzantılar
      elle inceleniyor; süreç günler sürebilir ve sorulara cevap veren bir insan
      ister.

### 2.5 Hukuk · öncelik: yayından önce zorunlu

- [ ] PII maskelemenin KVKK açısından yeterliliği. `shared/src/pii.ts` telefon,
      e-posta, IBAN, TC kimlik, plaka ve şasi maskeliyor ve testi var — ama bunun
      **yeterli olup olmadığı** teknik değil hukuki bir değerlendirme.
- [ ] Gizlilik politikası metninin kendisi.
- [ ] Üzerinde çalışılan sitelerin kullanım şartlarına uygunluk değerlendirmesi.
      letgo ve dod.com.tr eklenecekse onların şartları da (bkz. 1.4 notu: bot
      koruması yüzünden buradan okunamadı).

---

## 3. Kapsam dışı (eksik değil, karar)

| Konu | Neden listede yok |
|---|---|
| **iOS Safari uzantısı** | macOS + Xcode + Apple Developer hesabı (99 USD/yıl) ister. Ayrı bir proje kararı |
| **Android** | Chrome Android uzantı desteklemiyor — platform sınırı. Firefox Android hedeflenecekse bu bir ürün kararı |
| **Sunucu tarafı analiz** | Deponun kırmızı çizgisi: analiz kullanıcının tarayıcısında, kendi anahtarıyla üretilir |
| **Kendiliğinden sayfa çekme** | Kırmızı çizgi, teste bağlı (`extension/test/similar.test.ts`) |

---

## 4. Önerilen sıra

1. **2.1** — gerçek anahtarla deneme. Ürünün çalıştığının tek kanıtı bu.
2. **2.2** — canlı sayfa doğrulaması. En sessiz kırılma noktası burası.
3. **1.1** — 2.2'den çıkacak gerçek eksik ilan örneklerini fixture'a eklemek.
4. **2.3** — Firefox yüklemesi.
5. **1.4** — üçüncü site adaptörü (isteğe bağlı).
6. **2.4 / 2.5** — yayın ve hukuk.

---

## Bu dosyayı güncel tutma

Bir madde bitince kutusunu işaretlemek yerine **satırı silin** ve neyin
değiştiğini §0 tablosuna yazın. Ölçülmüş bir sayı (test adedi, site adedi)
değiştiyse ölçüm komutunu koşup güncelleyin — tahmin yazmayın.
