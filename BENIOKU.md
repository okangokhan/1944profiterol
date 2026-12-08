# Masa Sipariş — Android projesi

Uygulamanın tamamı `app/src/main/assets/index.html` dosyasındadır; Android tarafı
bu sayfayı açan küçük bir WebView kabuğudur. Veriler (menü, açık masalar, adisyonlar)
telefonun içinde saklanır, internet gerekmez.

## APK'yı üretmek (Android Studio)
1. Zip'i bilgisayarda bir klasöre çıkarın.
2. Android Studio > **Open** > `MasaSiparis` klasörünü seçin. İlk açılışta Gradle
   senkronizasyonu birkaç dakika sürer (Studio eklenti güncellemesi önerirse kabul edebilirsiniz).
3. **Build > Build App Bundle(s) / APK(s) > Build APK(s)**.
4. Bitince çıkan bildirimde **locate**'e basın: `app/build/outputs/apk/debug/app-debug.apk`.
5. APK'yı telefona atın (WhatsApp'ta kendinize, USB, Drive) ve açın; "bilinmeyen kaynaklara izin ver" deyin.

## Menüyü değiştirmek
Uygulamada **Menü > Toplu ekle**: her satıra `Kategori; Ürün; Fiyat`.
