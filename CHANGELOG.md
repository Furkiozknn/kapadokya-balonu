# Değişiklik günlüğü

## v2.3 · Aralık 2026

Oyunun dengesi, puanlaması, uçuş/hedef üretimi ve fiziği değişmedi; yeni özellikler ekleme olarak gelir, eski kayıtlarla olduğu gibi açılır.

### Yenilikler
- **Oyun kolu desteği:** standart eşlemeli kollarda A/sağ tetik brülör, B/sol tetik supap (basılı tutulur), X fotoğraf, Y pilot balonu, LB işaret, RB kamera, yön tuşu ↑ Altın Saat vizörü, Start duraklat; sonuç kartında A = sonraki uçuş. Bir tuşa ilk basışta kısa ipucu çıkar. Yalnızca oyuncu girdisidir; `?auto` ve bot etkilenmez.
- **Yazı boyutu gerçekten çalışıyor:** Erişilebilirlik panelindeki "yazı boyutu" kaydırıcısı artık oyunun panellerini (menü, harita, ayarlar, sonuç kartı vb.) ve bildirimlerini büyütür. Uçuş sırasındaki HUD yerleşimi değişmez.
- **Yakınlaştırma kilidi kalktı:** sayfa açıklamasındaki `user-scalable=no` / `maximum-scale=1` kaldırıldı; oyun alanındaki sürükleme/çimdikleme hareketleri aynen çalışır.

### Teknik
- Yeni kayıt anahtarı yok. Sürüm etiketi v2.3.

## v2.2 · Aralık 2026

Oyunun dengesi, puanlaması, uçuş/hedef üretimi ve fiziği değişmedi; yeni özellikler ekleme olarak gelir, eski kayıtlarla olduğu gibi açılır.

### Yenilikler
- **Yumuşak iniş serisi:** üst üste yumuşak inişler (puan 65 ve üstü, oyunun "iniş" eşiği) seri oluşturur. Sonuç kartında seri ve rekoru görünür; sert iniş ya da başarısız uçuş seriyi sıfırlar. Seri 2 ve üstündeyken kısa bir ses çalar (efekt sesi kapalıysa duyulmaz).
- **Önceki en iyiyle karşılaştırma:** sonuç kartında bu uçuşun (Günlük Uçuş'ta günlüğün) önceki en iyi puanı ve aradaki fark.
- **Pilot Karnesi istatistikleri:** toplam uçuş, havada geçen süre, yumuşak iniş sayısı, en uzun seri.
- **Hızlı yeniden başlatma:** uçuşta `R`'ye 1,5 sn içinde iki kez basmak uçuşu baştan başlatır (tek basış yalnızca uyarır); sonuç kartında `R` tek basışla Tekrar'dır.
- **İlk uçuş vurgusu:** uçuş 1-2'de sıradaki ipucunun düğmesi (brülör, sonra supap) parlar. İpuçları kapalıysa görünmez.
- Yenilikler penceresine ve sürüm etiketine (v2.2) yeni girdi eklendi; tüm metinler TR/EN.

### Teknik
- Yeni kayıt anahtarı: `arena.kapadokya.stats` (`flown, landed, soft, air, streak, bestStreak`). Mevcut anahtarlara dokunulmadı.
- Azaltılmış hareket (sistem ya da Erişilebilirlik paneli) açıkken yeni animasyonlar kapanır; `?auto` ve `?nosave` yeni anahtarı yazmaz.

## v2.1 · Kasım 2026

Oyunun adresi, kayıt anahtarları ve oynanış değişmedi; eski kayıtlarla olduğu gibi açılır.

### Düzeltmeler
- Telefonda (dar ekranda) üst çubuktaki yıldızlar ekranın dışına taşıyordu; "Yakıt" yazısı çok dar ekranda gizlenip boşluklar daraltıldı, yıldızlar sığıyor.
- Sayfa açıklaması İngilizceydi; Türkçeye çevrildi. Paylaşım kartına (Twitter/X) başlık, açıklama ve görsel eklendi.
- Tarayıcı sekmesi için simge ve `theme-color` eklendi; yoktu.
- Var olmayan bir adres artık oyunun kendi 404 sayfasını gösteriyor (oyuna ve diğer oyunlara dönüş bağlantılarıyla).
- Ana menüdeki küçük bağlantıların dokunma alanı 44 px'e çıkarıldı.

### Yenilikler
- **Pilot Karnesi:** 12 uçuşun her biri için yıldız, en iyi skor, en kısa süre ve kalan yakıt tek tabloda; üstte toplam yıldız, biten uçuş, günlük en iyi ve defter notu sayısı. Veriler yereldir.
- **Başarımlar (10 adet):** ilk iniş, üç yıldız, üç bölge turu, vadinin pilotu, kusursuz sezon, tasarruflu pilot, günün pilotu, vadi bilgini. Kayıtlı ilerlemeden hesaplanır; eski kayıtların açtıkları ilk açılışta sessizce işlenir, yenileri iniş sonrası bildirimle görünür.
- **Yenilikler penceresi ve sürüm etiketi:** ana menüde "v2.1 · Kasım 2026" ve "Yenilikler" düğmesi.
- **Diğer oyunlar** bağlantısı ana menüde (https://furkiozknn.github.io/).

### Teknik
- Kayıt şeması geriye uyumlu genişledi: `best[i].bt` (en kısa süre) ve `ach` (açılan başarımlar) isteğe bağlı alanlardır.
- `tools/duman.mjs`: bağımlılıksız duman testi (sayfa açılışı, konsol hatası, oyun başlangıcı, etkileşim, telefonda taşma, yeni pencereler).
