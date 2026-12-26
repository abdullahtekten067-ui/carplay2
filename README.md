# Wireless CarPlay Android (v0.1 prototip)

Android 4.1+ (API 16) head unit'ler için Kotlin uygulaması. Hiçbir AndroidX/3. parti bağımlılığı yok.

## Derleme
1. Android Studio (Koala veya yeni) ile klasörü aç; Gradle sync otomatik 8.7'yi indirir (JDK 17).
2. Build > Build APK(s)  veya terminalde: `gradle assembleDebug`
3. APK: app/build/outputs/apk/debug/app-debug.apk -> head unit'e `adb install` ile kur.
(Bu projeyi derleme ortamım olmadığı için derleyip test edemedim; ilk derlemede küçük hata çıkarsa hata metnini bana gönder.)

## Ne çalışıyor (gerçek)
- Ana ekran: Haritalar, Müzik, Telefon, Kişiler, Asistan, CarPlay, Ayarlar, Tanılama. Büyük dokunma alanları, yatay tam ekran, gündüz/gece/otomatik tema.
- Haritalar/Telefon/Kişiler/Asistan: cihazdaki uygulamaları Android intent ile açar (ünitede ilgili uygulama kuruluysa).
- Müzik: çalan uygulamaya önceki/oynat-duraklat/sonraki medya tuşu gönderir.
- Açılışta otomatik başlatma (BootReceiver), ön plan servisi, ana ekran (HOME) olarak seçilebilir.
- USB dongle: cihaz bulma, USB izni, bulk okuma/yazma, USB takılınca uygulamanın açılması.
- H.264 donanım çözme + Surface çizimi, PCM ses çalma, dokunma iletimi altyapısı.
- Dosya tabanlı günlük (filesDir/logs/app.log), çökme kaydı, Tanılama ekranı (USB, izin, bayt sayacı, günlük paylaşma).

## Ne ÇALIŞMIYOR (açıkça)
- **Gerçek CarPlay görüntüsü yok.** Dongle'ın USB protokolü (DongleProtocol) henüz yazılmadı; şu an UnsupportedProtocol yer tutucusu var. Dongle modeli/protokol dokümanı gerekir.
- Siri yok: iPhone'un Siri'si ancak CarPlay oturumu üzerinden gelir. "Asistan" Android'in sesli asistanını açar.
- Müzik ekranında şarkı adı/kapak yok (bildirim erişimi gerekir).
- Uygulama içi harita yok; harici harita uygulamasını açar.
- Android 10+ ROM'larda boot'ta ekranı otomatik açma kısıtlanabilir (servis yine başlar).

## İzinler
- RECEIVE_BOOT_COMPLETED: açılışta başlatma
- FOREGROUND_SERVICE (+CONNECTED_DEVICE): arka planda bağlantıyı koruma
- POST_NOTIFICATIONS: servis bildirimi (Android 13+)
- USB izni: dongle takılınca sistem kullanıcıya sorar (manifest izni değil)
Kişiler/Telefon/Asistan sistem uygulamalarıyla açıldığı için ek izin istenmez.

## Dongle protokolünü eklemek
`DongleProtocol` arayüzünü uygula (onConnected/onData/onTouch/onDisconnected), çözdüğün H.264 ve PCM'i `MediaSink`'e ver,
sonra `App.dongle.protocol = YeniProtokol()` ata. `res/xml/device_filter.xml`'e dongle'ın VID/PID değerini yaz.
