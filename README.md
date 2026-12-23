# Pixel 10 Launcher (Android / Kotlin + Jetpack Compose)

Pixel 10 Pro XL uyumlu, **uygulama çekmecesiz (drawerless)**, Material 3 / Material You ve blur (glassmorphism) tasarımlı Android Launcher projesi.

## Özellikler
- **Çekmecesiz Ana Ekran**: Yüklü tüm uygulamalar doğrudan ana ekranda listelenir (`Tüm Simgeler Açık` veya `Klasörlü Özet`).
- **Satır İçi Arama**: Alt arama çubuğu yeni ekran açmadan ana ekran simgelerini anlık filtreler.
- **5 Simge Şekli**: `Squircle`, `Daire`, `Kare`, `Damla`, `Yaprak`.
- **Temalı Uygulama Simgeleri**: `Renkli`, `Temalı (Material You)` ve `Blur Cam`.
- **Launcher Genelinde Blur**: Android 12+ (`API 31+`) cihazlarda donanım hızlandırmalı blur; `0–28 dp` yoğunluk ayarı ve açma/kapama.
- **Yerleşik Widget Sistemi**: Saat, Hava Durumu, Müzik Çalar, Hızlı Görevler ve canlı **Pil & Depolama** widget'ları; **Blur (Cam)** veya **Opak (Düz)** stil tercihi.
- **Tek Elle Kullanım & Hareketler**: Yukarı kaydır (tek el), aşağı kaydır (bildirim paneli veya arama), çift dokun (AOD uyku önizleme), uzun bas (ayarlar).
- **Kalıcı Ayarlar**: Tüm tercihler `DataStore Preferences` ile saklanır.

## Android Studio'da Açma ve Derleme
1. ZIP arşivini çıkarıp **Android Studio** ile `Pixel10Launcher` klasörünü açın.
2. Gradle senkronizasyonu tamamlandıktan sonra (`compileSdk = 36`, `targetSdk = 36`, `minSdk = 29`) uygulamayı Pixel 10 Pro XL cihazına veya emülatöre yükleyin.
3. **Ayarlar → Uygulamalar → Varsayılan Uygulamalar → Ana Ekran Uygulaması** bölümünden `Pixel 10 Launcher` seçeneğini aktif edin.

## GitHub Actions ile Otomatik APK Alma (Android Studio Olmadan)
1. GitHub'da yeni (ücretsiz) bir repo oluşturun.
2. ZIP arşivindeki `Pixel10Launcher` klasörünün **içindeki** tüm dosya ve klasörleri (`.github` klasörü dahil) repoya yükleyin.
3. Repo sayfasında **Actions → Build Debug APK → Run workflow** butonuna tıklayın (veya `main` dalına push yapın).
4. İşlem tamamlandığında **Artifacts** bölümünden `Pixel10Launcher-debug-apk` dosyasını indirip ZIP içindeki `app-debug.apk` dosyasını Pixel 10 Pro XL telefonunuza kurun.
