# BoringFS

**Jailbreak gerektirmeyen, sandbox dışına çıkan iOS dosya yöneticisi.**

BoringFS; iPhone üzerinde `/` kök dizininden başlayarak sistem dosyalarını, uygulama container'larını ve kullanıcı verilerini gezmenizi sağlayan SwiftUI tabanlı bir dosya tarayıcısıdır. Erişebildiği yollarda gerçek okuma/yazma yapar; erişemediği dizinleri ise inode haritasından türetilen **kilitli listeleme** ile gösterir, böylece dosya adları görünür ama içerikleri kilitli kalır.

---

## Özellikler

- **Kök dosya sistemi gezintisi** — `/`, `/var`, `/Applications`, `/System`, uygulama container'ları, App Group'lar, `Library` ağaçları.
- **Gerçek erişim, kilitli görünüm** — sandbox extension alınabilen yollar okunur/yazılır; alınamayan dizinler kilit ikonuyla listelenir.
- **Uygulama container çözümleme** — UUID adlı `Containers/Data/Application` klasörleri, `.com.apple.mobile_container_manager.metadata.plist` üzerinden uygulama adı + bundle id olarak gösterilir.
- **Tam ekran "Unlocking…" konsolu** — erişim alınırken denenen grant adımları (photos grant, fid grant, bookmark grant, inode sweep, view list) canlı, renk kodlu olarak akar.
- **Dosya işlemleri** — kopyala, taşı, yeniden adlandır, sil, klasör/dosya oluştur, dosya içe aktar (Files'tan).
- **Görüntüleyici ve düzenleyici** — metin dosyalarını düzenle, QuickLook ile önizle, dosya bilgisi ve POSIX izinlerini gör.
- **Liste / Izgara görünümü**, arama, sıralama, gizli dosyalar, kenardan geri kaydırma.
- **Karanlık arayüz**, tek elle kullanıma uygun sade tasarım.
- **Açılış destek ekranı** — 10 saniyelik dolum çubuğu dolmadan "devam" butonu açılmaz.

## Nasıl çalışır?

BoringFS iki katmandan oluşur:

1. **Escape köprüsü (`EscapeBridge.swift` → `Escape/EscapeShim.{h,m}`)**
   `com.apple.siri.VoiceShortcuts.xpc` servisiyle konuşur ve bir yol için sandbox extension'ı şu rotalarla tüketmeye çalışır:
   - PhotosFileProvider göreli yol traversal'ı (`../../../../../...`)
   - LocalStorage `fid=<inode>` grant
   - Bookmark confusion
   - `photos_item` traversal denemeleri

   Başarılı bir grant sonrası yol ve alt ağacı process genelinde `FileManager` / `opendir` / `access()` ile erişilebilir hale gelir.

2. **Görünüm katmanı (SwiftUI)**
   - Dizin listelenemediğinde önce escape rotaları denenir; grant gelirse normal listeleme yapılır.
   - Hiçbir rota başarısızsa bir kez çalıştırılan inode sweep haritasından sanal listeleme üretilir: isimler gerçek, her öğe **kilitli** işaretlenir.
   - Kilitli bir dosyaya dokunulduğunda dosya ve ata dizinleri için grant denenir; başarılı olursa dosya açılır, yazma denemesi başarısız olursa aynı yol yazma için tekrar denenir.

## Gereksinimler

| Bileşen | Gereksinim |
|---|---|
| Xcode | 16+ |
| Deployment target | iOS 17.0 |
| Proje üretimi | [XcodeGen](https://github.com/yonaskolb/XcodeGen) |
| Test cihazı | iPhone 15 Pro, iOS 27.3 |

> Not: Sandbox escape kodu iOS 15.0 – 27.3 aralığını hedefler; uygulamanın kendi deployment target'ı iOS 17.0'dır.

## Kurulum

### Kaynaktan derleme (önerilen)

```bash
brew install xcodegen
git clone https://github.com/aliyabuz25/BoringFS.git
cd BoringFS
xcodegen generate
open BoringFS.xcodeproj
```

Xcode'da **Signing & Capabilities** bölümünden kendi Team'inizi seçin ve cihaza Run edin.

Komut satırından:

```bash
xcodegen generate
xcodebuild -project BoringFS.xcodeproj -scheme BoringFS \
  -destination 'generic/platform=iOS' -derivedDataPath build \
  DEVELOPMENT_TEAM=XXXXXXXXXX CODE_SIGN_STYLE=Automatic build
```

### IPA

`BoringFS.ipa` geliştirici imzasıyla imzalanmıştır ve **yalnızca imzalandığı cihazda** çalışır. Başka bir cihaza kurmak için IPA'yı kendi imza kimliğinizle yeniden imzalamanız (Xcode ile derlemeniz) gerekir; ücretsiz Apple ID ile 7 günlük imza yeterlidir.

## Kullanım

- Üst bardaki folder ikonu yeni klasör, doc ikonu yeni dosya oluşturur; büyüteç aramayı açar, dişli ayarları açar.
- Bir öğeye uzun basın: Get Info, Rename, Duplicate, Share, Delete.
- Kilitli bir dosyaya dokunduğunuzda tam ekran **Unlocking…** konsolu açılır ve grant denemeleri anlık akar.
- Listeden aşağı çekerek erişimi reddedilmiş yolları yeniden deneyebilirsiniz.

### Ayarlar

- Başlangıç yolu: **Root (/)** veya **Documents**
- Izgara / liste görünümü, sıralama ölçütü, klasörler üstte, artan/azalan sıralama
- Gizli dosyalar, POSIX izinleri, boyut/tarih gösterimi
- Silme onayı, kenardan geri kaydırma

### Log ve tanılama

- Tüm escape adımları `Documents/escape.log` dosyasına yazılır ve cihaz konsolunda `[esc]` etiketiyle görünür.
- Açılışta otomatik grant denemeleri için launch environment'a `BORINGFS_SELFTEST=1` ekleyin.

## Proje yapısı

```
BoringFS/
├── BoringFSApp.swift
├── Info.plist
├── BoringFS-Bridging-Header.h
├── Models/
│   ├── EscapeBridge.swift        # EscapeShim için Swift köprüsü + canlı log yayını
│   ├── FileItem.swift            # Dosya öğesi modeli, izin biçimleme
│   └── AppSettings.swift         # Ayarlar (AppStorage)
├── Escape/
│   ├── EscapeShim.h              # Sandbox escape C arayüzü (bfs_*)
│   └── EscapeShim.m              # VoiceShortcuts XPC, PhotosFileProvider, LocalStorage, inode sweep
├── ViewModels/
│   └── FileBrowserViewModel.swift
└── Views/
    ├── FileBrowserView.swift     # Tarayıcı + tam ekran Unlocking konsolu
    ├── FileRowView.swift
    ├── FileInfoSheet.swift
    ├── FileViewerSheet.swift     # Metin düzenleyici + QuickLook
    ├── SettingsSheet.swift
    ├── SupportSheet.swift        # Açılış destek ekranı
    └── Theme.swift
```

## SSS

**Jailbreak gerekli mi?**
Hayır. Uygulama tamamen sandbox içinden çalışır ve sandbox escape rotalarını kullanarak erişim elde eder.

**Her dosyaya erişebiliyor muyum?**
Hayır. Grant alınabilen yollarda gerçek okuma/yazma vardır; alınamayan dizinler isimleri görünen ama içerikleri kilitli öğeler olarak listelenir.

**Neden bazı container'lar "kilitli"?**
Cihazdaki her container'a sandbox extension verilmez. Kilitli liste, inode haritasından türetilen bir tabla olduğu için isimler görünür ama içerik açılmaz.

**Yazma işlemi başarısız olursa ne olur?**
Metin düzenleyici yazma hatasında dosya ve ata dizinleri için grant dener, başarılıysa yazmayı tekrar eder.

## Lisans

Bu proje **GPL-3.0** lisansı ile dağıtılır. Ayrıntılar için [`LICENSE`](LICENSE) dosyasına bakın. `Escape/EscapeShim.{h,m}` dosyaları türetilmiş çalışma olup telif ve lisans bildirimlerini başlarında taşır.

## Sorumluluk reddi

Bu araç yalnızca sahip olduğunuz cihazlarda ve yetkili olduğunuz güvenlik araştırmalarında kullanılmak üzere geliştirilmiştir. Kök dosya sisteminde yapacağınız değişiklikler cihazı geri dönüşü olmayacak şekilde bozabilir; sorumluluk kullanıcıya aittir.

---

**Geliştirici:** [@ali.yabuz](https://instagram.com/ali.yabuz) · [github.com/aliyabuz25](https://github.com/aliyabuz25)
