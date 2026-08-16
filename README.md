# Yankı — Android Studio'suz APK oluşturma

Bu sürüm GitHub Actions ile bulutta APK derlemek için hazırlanmıştır.

## En kolay kullanım

1. GitHub.com'da yeni bir repository oluştur.
2. Bu ZIP'i aç ve içindeki dosyaları repository'ye yükle.
3. Repository'de **Actions** sekmesine gir.
4. **Build Yankı APK** iş akışını seç.
5. **Run workflow** ile başlat.
6. İşlem bitince workflow sayfasındaki **Artifacts** bölümünden `Yanki-debug-apk` dosyasını indir.
7. ZIP'i açıp `app-debug.apk` dosyasını telefona gönder ve kur.

Android Studio kurulması gerekmez.

Not: Bu APK demo sürümüdür. Mesajlar yerel olarak çalışır; gerçek kullanıcılar arası internet mesajlaşması için Firebase gibi bir backend eklenmelidir.
