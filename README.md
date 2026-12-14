# zikirmo
Zikir Matik
## Yerel Firebase kurulumu

Kaynak kopyası kendi Firebase geliştirme projenizle çalışacak şekilde hazırlanmıştır.

1. Flutter ve Firebase CLI araçlarını kurup flutter pub get komutunu çalıştırın.
2. Firebase CLI üzerinden kendi hesabınıza giriş yapın.
3. dart pub global activate flutterfire_cli komutuyla aracı kurun. Proje dizininde flutterfire configure komutunu çalıştırıp kendi geliştirme projenizi ve hedef platformları seçin. Dart seçeneklerinin lib/firebase_options.dart ve Android seçeneklerinin android/app/google-services.json dosyasına üretildiğini doğrulayın.
4. Kullanacağınız özellikler için Firebase Authentication ve Cloud Firestore'u kendi geliştirme projenizde yapılandırın. Android'de Google ile oturum açma için geliştirme imzanızın SHA-1 değerini kaydedin.
5. flutter run komutuyla yerel kurulumunuzu test edin.

Üretilen proje ayarlarını yerel tutun.
