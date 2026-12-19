# ELİT ROYAL HOTEL PMS — Android PWA

Bu paket, mevcut HTML programını GitHub Pages üzerinden Android telefona kurulabilir bir web uygulaması (PWA) olarak yayınlamak içindir.

## GitHub Pages ile yayınlama
1. GitHub'da yeni bir repository oluşturun (ör. `elit-royal-hotel`).
2. Bu ZIP dosyasının içindeki `index.html`, `manifest.webmanifest`, `sw.js` ve `icons` klasörünü repository'nin ana dizinine yükleyin.
3. Repository → Settings → Pages bölümüne gidin.
4. Build and deployment altında `Deploy from a branch` seçin; Branch `main`, folder `/(root)` seçip Save'e basın.
5. GitHub Pages adresi hazır olunca Android telefonda Chrome ile açın.
6. Chrome menüsünden `Uygulamayı yükle` veya `Ana ekrana ekle` seçin.

## Önemli veri güvenliği notu
- Bu paket PWA olarak çevrimdışı açılmayı destekler; ilk kurulum/yükleme ve ilk dosya indirme için internet gerekir.
- Otel kayıtları mevcut uygulamadaki gibi cihazın tarayıcı depolamasında tutulur. Başka telefona otomatik eşitlenmez.
- Chrome verileri temizlenirse veya cihaz kaybolursa kayıtlar kaybolabilir. Uygulama içindeki yedekleme özelliğiyle düzenli JSON yedeği alın ve güvenli yerde saklayın.
- GitHub repository'si herkese açık olabilir; bu nedenle misafir verilerini GitHub'a, kaynak koduna veya issue'lara yüklemeyin. Yalnızca uygulama dosyalarını yayınlayın.
- PIN kilidi, uygulamaya erişimi sınırlar; tek başına misafir veritabanını şifrelemez.
- Bu paket APK değildir. Android'e Chrome üzerinden kurulabilen PWA'dır. Gerçek APK/AAB için ayrıca Android WebView/Capacitor sarmalayıcısı ve imzalama gerekir.
