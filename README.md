# Expense Tracker

Flutter ile yazılmış kişisel gelir–gider takip uygulaması. Harcamalarınızı, birikim hedeflerinizi ve aboneliklerinizi tek yerde toplar. Hesap açmanız gerekmez; veriler cihazda saklanır ve uygulama hiçbir sunucuya veri göndermez.

## Özellikler

- **İşlemler:** Gelir, gider ve transfer ekleyin, düzenleyin, silin. Tuş takımı dört işlem yapar; tutar alanına `12+8×2` yazıp doğrudan kaydedebilirsiniz.
- **Defterler:** Ev, iş, tatil gibi ayrı defterler açın. Ana ekrandaki bakiye ve işlem listesi seçili deftere göre değişir.
- **Arama ve filtreler:** İşlemleri metin, tür, kategori, defter ve tarih aralığına göre süzün.
- **Takvim:** Her günün net tutarını ve ayın gelir–gider özetini görün, bir gün seçip o günün işlemlerini listeleyin.
- **Grafikler:** Haftalık, aylık ve yıllık görünümde kategori dağılımı, harcama grafiği ve en yüksek 10 harcama. Geçmiş dönemlere yana kaydırarak ulaşırsınız.
- **Hedefler:** Birikim hedefi belirleyin, biriken tutarı güncelleyin, ilerlemeyi izleyin.
- **Abonelikler:** Günlük, haftalık, aylık ve yıllık ödemeleri ekleyin, aylık toplam maliyeti görün.
- **Kategoriler:** 10 hazır kategori gelir; emoji ikonlu kendi kategorilerinizi ekleyebilirsiniz.
- **Görünüm:** Türkçe ve İngilizce arayüz, açık ve koyu tema, para birimi simgesi seçimi (₺, $, €, £). Dil ve tema varsayılan olarak cihaz ayarını izler.

## Kurulum

Flutter 3.38 veya üzeri (Dart 3.10+) gerekir.

```bash
git clone https://github.com/bburaakk/Expense-Tracker.git
cd Expense-Tracker
flutter pub get
flutter run
```

> **Flutter 3.44 ve üzeri kullanıyorsanız:** `pubspec.lock` içindeki `material_symbols_icons` sürümü derlenmez ve `The class 'IconData' can't be extended` hatası verir. `flutter run` öncesinde paketi yükseltin:
>
> ```bash
> flutter pub upgrade material_symbols_icons
> ```

## Derleme

```bash
flutter build apk --no-tree-shake-icons      # Android
flutter build ios --no-tree-shake-icons      # iOS (macOS gerekir)
flutter build linux --no-tree-shake-icons    # Linux
flutter build web                            # Web
```

Bazı ikonlar çalışma anında oluşturulduğu için Flutter, web dışındaki release derlemelerini `--no-tree-shake-icons` olmadan durdurur. macOS ve Windows proje dosyaları da depoda bulunur; aynı bayrakla derlenir.

Android sürümünü yayımlamadan önce `android/app/build.gradle.kts` içindeki `com.example.harcama_app` kimliğini ve debug anahtarıyla imzalama ayarını değiştirin.

## Proje yapısı

Dart paketinin adı `harcama_app`.

```
lib/
├── main.dart              # Hive kurulumu ve Provider bağlantıları
├── domain/
│   ├── entities/          # Veri modelleri ve üretilen Hive adaptörleri (*.g.dart)
│   ├── repositories/      # Repository arayüzleri
│   ├── usecases/          # Ortak CRUD use case'leri
│   └── utility/           # Tutar biçimlendirme ve hesaplama
├── data/
│   └── repositories/      # Repository'lerin Hive uygulamaları
├── presentation/
│   ├── notifiers/         # Durum yönetimi (ChangeNotifier)
│   ├── pages/             # Ekranlar
│   ├── widgets/           # Arayüz bileşenleri
│   ├── viewmodels/        # Alt gezinme çubuğunun modeli
│   └── theme/             # Renkler
└── l10n/                  # Çeviriler (app_tr.arb, app_en.arb) ve üretilen sınıflar
```

Veri şu yolu izler: ekran → notifier → use case → repository → Hive kutusu. Ekleme, okuma, güncelleme ve silme işlemleri `BaseNotifier<T>` ile `BaseRepositoryImpl<T>` içinde ortaktır; alt sınıflar yalnızca kendi farklarını ekler.

### Kullanılan paketler

| Paket | Görevi |
|---|---|
| `provider` | Durum yönetimi |
| `hive`, `hive_flutter` | Yerel veritabanı |
| `fl_chart` | Grafikler |
| `math_expressions` | Tuş takımındaki hesaplama |
| `intl`, `flutter_localizations` | Çeviri, tarih ve sayı biçimleri |
| `material_symbols_icons` | İkonlar |
| `equatable` | Modellerde değer eşitliği |

### Veri saklama

| Hive kutusu | İçerik | `typeId` |
|---|---|---|
| `transactions` | `Transaction`, `TransactionType` | 1, 0 |
| `categories` | `Category` | 2 |
| `accounts` | `Account` | 3 |
| `ledgers` | `Ledger` | 4 |
| `goals` | `Goal`, `GoalStatus` | 6, 5 |
| `subscriptions` | `Subscription`, `SubscriptionFrequency`, `SubscriptionStatus` | 9, 7, 8 |
| `settings` | Tema, dil ve para birimi tercihleri | – |

Yeni bir model eklerken boştaki ilk `typeId` 10'dur. Mevcut `typeId` ve `HiveField` numaralarını değiştirmeyin; kullanıcıların kayıtlı verisi okunamaz hale gelir.

Ayarlardaki **Yerel Veriyi Sil** işlemleri, hedefleri ve abonelikleri siler. Defterler, özel kategoriler ve tercihler kalır.

## Geliştirme

| Durum | Komut |
|---|---|
| `entities/` altındaki bir modeli değiştirdiğinizde | `dart run build_runner build --delete-conflicting-outputs` |
| `.arb` çeviri dosyalarını değiştirdiğinizde | `flutter gen-l10n` |
| Statik analiz | `flutter analyze` |

`*.g.dart` ve `lib/l10n/app_localizations*.dart` dosyaları otomatik üretilir, elle düzenlemeyin.
