# Steam Ürün Rehberi: Bir Ürün/Oyunda Neler Olmalı?

> **Hedef:** Matilda için (ve istersek şirket içi iletişim aracı olarak) "iyi hazırlanmış bir Steam ürünü" neye benzer, bunu herkes kayda alsın.
> **Örnek:** [On-Together: Virtual Co-Working](https://steamdb.info/app/3707400/) (App 3707400, geliştirici GigaPuff, yayıncı Future Friends Games). Sade, iyi bir model: arkadaşlarla/yabancılarla birlikte çalışma, hangout, üretkenlik araçları.
> **Önemli:** Buradaki **rakamlar değil, VERİ YAPISI** önemli. Kendi rakamlarımızı kendi başarımız ve konumumuz üretecek. Kaynak sayfalar sadece veri olarak okundu (SteamDB: info, config, patchnotes, charts, price history).

## 1. Kimlik ve künye (Info)
- App ID, App Type (Game / Utility vb.), Developer, Publisher, Franchise
- Desteklenen sistemler (Windows, macOS, Linux/SteamOS durumu), Teknoloji (örn. Unity Engine)
- Çıkış tarihi (UTC), son değişiklik numarası (changenumber), son kayıt güncellemesi
- Dış linkler: Store, Hub, PCGW, IGDB, resmi site, sosyal hesaplar (Bluesky, X)
- Ders: Her ürünün tek bir "künye kartı" olmalı; bizde de her uygulamanın ID, sahip, sürüm, platform, teknoloji alanı sabit olsun.

## 2. Mağaza sayfası alanları
- **Kısa açıklama** (2-3 cümle, ne işe yaradığını net söyler) + uzun açıklama
- **Capsule/header görseli** + ekran görüntüleri + **trailer'lar** (Launch Trailer, her büyük özellik için ayrı güncelleme trailer'ı, örn. "Voice Chat Update")
- **Etiketler (Tags)**: ~20 adet, hem tür hem his: Life Sim, Utilities, Cute, Relaxing, Casual, Co-op, Multiplayer, Family Friendly... (kitleyi bulmak için kritik)
- **Kategoriler (Categories)**: Single-player, Multi-player, Online Co-op, Steam Achievements, Steam Cloud, Stats, Family Sharing, Cloud Gaming
- **Diller**: Arayüz için 7 dil (EN, PT-BR, RU, ZH-CN, ES-LATAM, FR, JA), ses sadece EN, altyazı hepsinde. Dil seçimi pazar seçimidir.
- Not: Matilda gibi bir "yardımcı/üretkenlik" ürünü için hem *Utilities* hem *oyun hissi* etiketleri birlikte kullanılabilir.

## 2b. Mağaza sayfasında yol haritası ve tema/içerik tanıtımı (ikinci örnek: Dungeon Alchemist)
Ek örnek olarak Dungeon Alchemist mağaza sayfası (ekran görüntüleri) incelendi; yine sayı değil yapı:
- **Yol Haritası (Roadmap) görseli**: Kickstarter, Beta, Early Access, her büyük içerik güncellemesi (tarihli: ay/yıl), "In Progress" olan şu anki çalışma, planlı Release ve sonraki yıl hedefleri; "Free Update" rozetleri, hangi güncellemenin ücretsiz olduğunu gösterir. Alt notta "kopyanız otomatik güncellenir" ve kalan stretch goal'lar yazılı.
- Ders: Tamamlanan, devam eden ve planlanan işleri tek bir görselde göster. Kullanıcıya güven verir, wishlist'i besler. Matilda için de sade bir "Şimdi / Sıradaki / Sonra" yol haritası hazırlanmalı.
- **Tartışmalar kutusu**: "Hataları paylaşın ve geri bildirim bırakın" + "Tüm tartışmalara bak" bağlantısı; topluluk geri bildirimi mağaza sayfasından erişilebilir olsun.
- **"Bir tema seç" bölümü**: ürünün sunduğu içerik/ayar seçeneklerini ikonlu 7'li bir ızgarayla anlatır (ormanda, taverna, kale vb. temalar). Ders: özellik/içerik çeşitliliğini görsel ve kısa metinle göster; kullanıcı ilk adımda ne seçeceğini anlasın.
- Steam Workshop ve ücretsiz güncelleme rozetleri güncelleme tablosunda ayrı işaretlenir.

## 3. Paketler, DLC, Depot
- Packages (3), DLC (2), Depots (2): ürün tek parça değil; ana uygulama + içerik depoları (ör. Windows/macOS ayrı depot) + opsiyonel DLC.
- Ders: Platforma göre ayrı depot, kozmetik/ek içerik için DLC düşünülmeli.

## 4. Yapılandırma (Config / Launch)
- `installdir`, her platform için çalıştırılabilir dosya ve launch tipi (Windows exe, macOS .app)
- `oslist`, mimari (64-bit, Apple Silicon desteği)
- Steam Deck / SteamOS uyumluluk durumu ve test edilen build ID (Compatible / Unsupported)
- Controller ve stat görünürlüğü gibi bayraklar (community_visible_stats, controllertagwizard vb.)

## 5. Steam özellikleri (kullanıcı güveni)
- **Steam Cloud saves**: ilerleme/ayarlar cihazlar arası taşınır
- **Achievements (Başarımlar)** + **Stats**: bağlılığı artırır, sosyal kanıt üretir
- **Family Sharing**, **Cloud Gaming** desteği
- **Mods / Workshop** sekmesi (varsa) ve **Screenshots**, **Related apps**

## 6. Fiyat ve bölgesel fiyatlandırma
- Her ülke/bölge için ayrı para birimi ve fiyat (Çin, Rusya, Endonezya, Türkiye/MENA, LATAM, CIS, SASIA vb.). Steam "önerilen bölgesel fiyat" mantığıyla çalışır; USD karşılığı bölgeye göre farklı.
- Fiyat geçmişi: güncel fiyat, en düşük kayıtlı fiyat, indirim yüzdesi (ör. özel promosyon bitiş tarihi görünür).
- Ders: Launch'tan önce bölge fiyat tablosu çıkarılmalı; indirim takvimi planlanmalı (launch indirimi, sezonluk satışlar, "özel promosyon").

## 7. Yama notları ve güncelleme ritmi (Patches / Update history)
- Build'ler, depot değişiklikleri ve duyurular ayrı izlenir. Büyük özellik = ayrı duyuru + trailer (örn. sesli sohbet güncellemesi).
- Mağaza varlıklarının (capsule, ekran görüntüleri) yenilenmesi de kayda geçer; Steam Deck uyumluluk testi gibi olaylar da.
- Ders: Düzenli, tarihli, sürüm numaralı yama notu = canlı ürün sinyali. Biz de her değişikliği: tarih, build/versiyon, ne değişti (yeni özellik / düzeltme / içerik) şeklinde kaydedelim.

## 8. Başarıyı gösteren veriler (SteamDB Charts)
Takip edilecek *metrik türleri* (değerler bizim kendi sonucumuz olacak):
- Anlık oyuncu, 24 saatlik zirve, tüm zamanlar zirvesi (+ zaman çizgisi: 48s/1h/1ay/max)
- Mağaza sıralamaları: günlük aktif kullanıcı, çok satanlar, istek listesi (wishlist) etkinliği
- Takipçi sayısı, yorum sayısı ve **yorum skoru %** (kullanıcı memnuniyeti)
- Sahip tahminleri (Gamalytic, PlayTracker gibi üçüncü kaynaklar), Twitch izleyici ve zirveleri
- Aylık oyuncu kırılımı

## 9. Matilda için kontrol listesi
- [ ] Künye: ID, sahip, platformlar, teknoloji, çıkış tarihi
- [ ] Yol haritası görseli (Şimdi / Sıradaki / Sonra) + geri bildirim/tartışma bağlantısı
- [ ] Net kısa açıklama + trailer + ekran görüntüleri
- [ ] 15-20 etiket, doğru kategoriler (çoklu oyuncu / co-op / bulut / başarım)
- [ ] Dil planı (arayüz dilleri, ses, altyazı)
- [ ] Platforma göre depot/paket yapısı, ileride DLC
- [ ] Bulut kayıt, başarımlar, istatistikler, aile paylaşımı
- [ ] Bölgesel fiyat tablosu + indirim takvimi
- [ ] Yama notu şablonu ve düzenli güncelleme ritmi
- [ ] Metrik panosu: oyuncu, wishlist, takipçi, yorum skoru, sıralama
- [ ] Şirket içi iletişim kullanımı **opsiyonel**, zorunlu olmayan bir uygulama (On-Together'daki gibi birlikte çalışma/hangout hissi iyi bir model)

_Kayıt tarihi: 2026-12-10. Kaynak: SteamDB (app 3707400) sayfaları ve kullanıcı ekran görüntüleri; sayı değil yapı esas alınmıştır._
