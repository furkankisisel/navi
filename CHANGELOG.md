# Changelog / Sürüm notları

Installers are published in [navi-releases](https://github.com/furkankisisel/navi-releases/releases). / Kurulum dosyaları navi-releases deposunda yayınlanır.

## 0.9.39 — 2026-11-30
- Housekeeping after the calendar removal. / Takvim kaldırıldıktan sonra iç temizlik.

## 0.9.38 — 2026-11-30
- Removed the Agenda tab and Google Calendar support. Navi no longer asks for any Google permission, and old Google sign-in data is deleted on update.
- Ajanda sekmesi ve Google Takvim bağlantısı kaldırıldı. Navi artık Google'dan hiçbir izin istemiyor; eski Google giriş verileri güncellemede silinir.

## 0.9.37 — 2026-11-30
- Fixed: the notch could be mistaken for a full-screen app and hide itself when the desktop or taskbar was in front.
- Düzeltme: masaüstü ya da görev çubuğu öndeyken çentik tam ekran uygulama sanılıp kendini gizleyebiliyordu.

## 0.9.34 – 0.9.36 — 2026-11-26
- Media, volume and brightness, resource stats, Bluetooth, Windows notifications, Quick Share and clipboard/screen-snip now run in a small native helper written in Rust instead of PowerShell. Total memory use drops from about 790 MB to about 200 MB.
- Medya, ses ve parlaklık, kaynak ölçümü, Bluetooth, Windows bildirimleri, Quick Share ve pano/ekran kırpma PowerShell yerine Rust ile yazılmış küçük bir yerel yardımcıda çalışıyor. Toplam bellek kullanımı yaklaşık 790 MB'tan yaklaşık 200 MB'a indi.

## 0.9.15 – 0.9.33 — 2026-11-25 / 26
- New installer and update card in Navi's own style; square app icon.
- Pull-cord to hide and show the notch; six pill positions and a round "ball" form.
- Editable tabs and tab profiles, stopwatch and custom focus durations.
- Resources tab: sort by CPU, memory, disk, network, GPU or battery, end tasks from the list, per-app battery impact.
- Home tab: drag-and-drop layout editor; Shortcuts card with real icons.
- Option to hide Claude/Codex status on the pill; mute Navi.
- Low memory mode and periodic memory trimming.
- Simpler, tidier settings.
- Removed the mail feature and Spotify device switching.
- Yeni kurulum ve güncelleme kartı, kare uygulama simgesi.
- Çentiği gizleyip gösteren ip; altı hap konumu ve yuvarlak "top" biçimi.
- Düzenlenebilir sekmeler ve sekme profilleri, kronometre ve özel odak süreleri.
- Kaynaklar sekmesi: işlemci, bellek, disk, ağ, ekran kartı ve pile göre sırala, görevleri listeden sonlandır, uygulama başına pil etkisi.
- Ana sayfa: sürükle-bırak düzen editörü; gerçek simgeli Kısayollar kartı.
- Claude/Codex durumunu hapta gizleme seçeneği; Navi'yi sessize alma.
- Düşük bellek modu ve düzenli bellek kırpma.
- Daha sade ayarlar.
- Mail özelliği ve Spotify cihaz değiştirme kaldırıldı.
