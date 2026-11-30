# PROGRESS — ilan-analiz

> **Tek giriş noktası.** Yeni oturum: bu dosyayı oku → "Sıradaki kod işi"nde ilk `[ ]` maddeyi yap →
> bitince `[x]` yap, "Son oturumlar"a **tek satır** ekle (en fazla 5 satır tut, eskisini sil).
> Ayrıntı `YAPILACAKLAR.md`'de (yalnız gerekirse). Kod işi kalmadıysa yeni iş uydurma;
> "kod sırası boş" de ve 👤 listesini göster.

## Ne
İkinci el araç ilanlarını değerlendiren tarayıcı uzantısı (sahibinden.com, arabam.com): km/yaş yorumu,
medyan fiyat karşılaştırması, pazarlık hedefi; kullanıcının kendi Gemini anahtarıyla. PII maskeleme.

## Durum (2026-11-07)
- Kod tarafı (ayrıştırıcı, arayüz, tema/zoom/kontrast, popup durumları, mağaza ekranları, sürüm akışı) tamam.
- Bu oturumda koşuldu: `pnpm -r test` → shared **107**, extension **286**, backend **3** — hepsi yeşil.
- Gerçek Gemini anahtarıyla ve canlı ilan sayfasında hiç denenmedi (ürünün çalıştığının tek kanıtı bu).

## Doğrulama
```bash
pnpm install --frozen-lockfile && pnpm -r test && pnpm -r exec tsc --noEmit
```

## Sıradaki kod işi (🤖)
1. [x] **CI maliyeti** (1.5) — `ci.yml` zaten yalnız `pull_request` + `main` push'unda koşuyor (2026-09-09'dan beri; 2026-11-25'te doğrulandı).
2. [ ] **Üçüncü site adaptörü** (1.4) — siteler seçildi: önce letgo, sonra dod.com.tr. **Engelli:** iki site de bot doğrulaması döndürüyor (letgo: Akamai, `www.letgo.com`; dod: Cloudflare, `www.dod.com.tr`), gerçek fixture alınamadı → 👤 5.
3. [ ] 👤 2.2'den gerçek eksik ilan HTML'i gelirse fixture olarak ekle (1.1).

## Senden beklenen (👤) — sırayla
1. 2.1 Kendi Gemini anahtarınla birkaç gerçek ilan (şema bozuluyor mu, kalite, token/gecikme, 429).
2. 2.2 Ayda bir canlı sayfa kontrolü (sessiz kırılma noktası).
3. 2.3 Firefox'ta `about:debugging` ile yükleme.
4. 2.4 Mağaza hesapları (Chrome 5 USD, AMO), gizlilik sayfası yayını · 2.5 KVKK / site kullanım şartları değerlendirmesi.
5. 1.4 letgo (araba liste + tekil ilan) ve dod.com.tr sayfalarını kendi tarayıcından "yalnız HTML" kaydedip ver — adaptörler bundan yazılacak.

## Son oturumlar
- 2026-11-30 — 1.4 letgo/dod denendi: iki site de bot doğrulamasının arkasında, gerçek sayfa alınamadı; kod yazılmadı, engel belgelendi.
- 2026-11-25 — Belge denetimi: CI maddesi zaten yapılmıştı, kapatıldı; 396 test yeşil.
- 2026-11-07 — PROGRESS.md oluşturuldu; 396 test yeşil (kod değişikliği yok).
