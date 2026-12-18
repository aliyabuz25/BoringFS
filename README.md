# BoringFS

**Jailbreak gerektirmeyen iOS dosya yöneticisi.**

BoringFS, iPhone üzerinde kök dosya sisteminden uygulama container'larına kadar dosya ve dizinleri görüntülemek için geliştirilmiş SwiftUI tabanlı bir dosya yöneticisidir.

Uygulama, erişim izni bulunan konumlarda gerçek dosya işlemleri gerçekleştirir. Erişilemeyen dizinleri ise inode haritasından oluşturulan kilitli listeleme yöntemiyle gösterir.

## Özellikler

- Kök dizin (`/`) ve sistem klasörlerinde gezinme.
- Uygulama container'larını ve App Group dizinlerini görüntüleme.
- Erişilebilir dosyalarda okuma ve yazma.
- Kilitli dizinleri sanal olarak listeleme.
- UUID container'larını uygulama adı ve Bundle ID ile tanımlama.
- Dosya oluşturma, silme, kopyalama, taşıma ve yeniden adlandırma.
- Metin düzenleme ve QuickLook önizleme.
- POSIX izinleri ve dosya bilgilerini görüntüleme.
- Arama, sıralama, liste ve ızgara görünümü.
- Karanlık arayüz ve gizli dosya desteği.

## Teknik Mimari

BoringFS iki ana bileşenden oluşur:

**1. EscapeBridge**

Swift ve Objective-C/C köprüsü üzerinden XPC ve dosya sağlayıcı mekanizmalarını araştırır. PhotosFileProvider, LocalStorage ve bookmark tabanlı erişim senaryolarını değerlendirir.

**2. SwiftUI Dosya Yöneticisi**

Dosya sistemi gezintisini, dosya işlemlerini ve erişim durumlarını yönetir. Erişilemeyen dizinler kilitli olarak gösterilir.

Erişim denemeleri canlı olarak görüntülenir ve `Documents/escape.log` dosyasına kaydedilir.

## Gereksinimler

| Bileşen | Sürüm |
|---|---|
| Xcode | 16+ |
| iOS Deployment Target | 17.0 |
| Test cihazı | iPhone 15 Pro |
| Test edilen iOS | 27.3 |
| Proje yönetimi | XcodeGen |

## Kurulum

```bash
brew install xcodegen
git clone https://github.com/aliyabuz25/BoringFS.git
cd BoringFS
xcodegen generate
open BoringFS.xcodeproj
```

Xcode üzerinden geliştirici hesabınızı seçerek projeyi derleyebilirsiniz.

## Proje Yapısı

```text
BoringFS/
├── Models/
│   ├── EscapeBridge.swift
│   ├── FileItem.swift
│   └── AppSettings.swift
├── Escape/
│   ├── EscapeShim.h
│   └── EscapeShim.m
├── ViewModels/
│   └── FileBrowserViewModel.swift
└── Views/
    ├── FileBrowserView.swift
    ├── FileRowView.swift
    ├── FileInfoSheet.swift
    ├── FileViewerSheet.swift
    ├── SettingsSheet.swift
    ├── SupportSheet.swift
    └── Theme.swift
```

## Önemli Not

BoringFS, tüm iOS dosya sistemine erişim garantisi vermez. Erişim, iOS sandbox politikalarına, süreç yetkilerine ve ilgili servislerin sağladığı izinlere bağlıdır.

**Lisans:** GPL-3.0

**Geliştirici:** Ali Yabuz

- [GitHub](https://github.com/aliyabuz25/BoringFS)
- [Instagram](https://instagram.com/ali.yabuz)
