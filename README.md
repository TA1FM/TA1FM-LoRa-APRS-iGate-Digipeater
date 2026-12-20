# TA1FM LoRa APRS iGate · Digipeater · Tracker

**TA1FM** amatör telsiz APRS uygulaması, farklı ESP32 kartlarında LoRa APRS iGate, RF Digipeater, GPS Tracker ve **LoRa modülü olmayan kartlarda Wi-Fi üzerinden APRS-IS Tracker** işlevlerini destekleyen bir yazılım ailesidir. Proje, Heltec Wireless Stick Lite V3 üzerinde başlamış, LILYGO T-Beam V1.2 SX127X ve ESP32 DIY NoLoRa kartlarına genişletilmiştir.

[🚀 **Web Flasher — USB ile firmware yükle**](https://ta1fm.github.io/TA1FM-LoRa-APRS-iGate-Digipeater/) · [📦 Firmware dosyaları](https://github.com/TA1FM/TA1FM-LoRa-APRS-iGate-Digipeater) · [🏷️ Releases](https://github.com/TA1FM/TA1FM-LoRa-APRS-iGate-Digipeater/releases)

## V2.1.3 STABLE — 20 Aralık 2026

Heltec WSL V3, LILYGO T-Beam V1.2 SX127X ve ESP32 DIY NoLoRa için V2.1.3 STABLE yayımlandı. Önceki sürümler arşivde ve Web Flasher'da korunuyor. Kararlılık beyanı kullanıcı tarafından test edilen kartlar ve donanımlar içindir.

- BME280/BMP280 otomatik algılama (0x76/0x77), 5 saniyede bir canlı sıcaklık, nem ve basınç. BMP280 ile nem kartı gizlenir.
- Telemetri aralığı 1–240 dakika; APRS gönderimi kapalıyken panelde yerel ölçüm.
- Açılışta seri portta Wi-Fi IP adresi (115200 baud).
- Daha düzenli durum tabloları, küçük beacon düğmeleri, OLED ve pil kalibrasyonu Sistem sekmesinde.
- Ortak variant yapısı; her kart için ayrı derlenmiş BIN dosyaları.

## Güncel firmware dosyaları

| Kart | Donanım | Sürüm | İndirme |
|---|---|---|---|
| **Heltec WSL V3** | ESP32-S3 + SX1262 | **V2.1.3 STABLE** | [USB](heltec/WSL_V3/V2.1.3/TA1FM_V2_1_3_Heltec_WSL_V3.merged.bin) · [OTA](heltec/WSL_V3/V2.1.3/TA1FM_V2_1_3_Heltec_WSL_V3.bin) |
| **LILYGO T-Beam V1.2 SX127X** | ESP32 + SX127X / AXP2101 | **V2.1.3 STABLE** | [USB](lilygo/TBeam_V1.2_SX127X/V2.1.3/TA1FM_V2_1_3_TBeam_V1_2_SX127X.merged.bin) · [OTA](lilygo/TBeam_V1.2_SX127X/V2.1.3/TA1FM_V2_1_3_TBeam_V1_2_SX127X.bin) |
| **ESP32 DIY NoLoRa** | ESP32 WROOM / LoRa yok | **V2.1.3 STABLE** | [USB](esp32diy/Esp32_NoLora/V2.1.3/TA1FM_V2_1_3_ESP32_DIY_NoLoRa.merged.bin) · [OTA](esp32diy/Esp32_NoLora/V2.1.3/TA1FM_V2_1_3_ESP32_DIY_NoLoRa.bin) |

[GitHub Releases](https://github.com/TA1FM/TA1FM-LoRa-APRS-iGate-Digipeater/releases) · [Web Flasher](https://ta1fm.github.io/TA1FM-LoRa-APRS-iGate-Digipeater/)

**Önemli:** Her kartın **kendine ait firmware dosyasını** seçin. Heltec'in ESP32-S3 firmware'i klasik ESP32 kartlara; T-Beam'in SX127X firmware'i SX126x T-Beam kartlara yüklenmemelidir.

## Genel özellikler

### iGate, Digipeater ve Tracker

- **GPS Tracker:** GPS üzerinden konum takibi ve otomatik APRS konum gönderimi.
- **SmartBeaconing:** Hız ve yön değişimine göre akıllı konum gönderimi.
- **APRS Mesajlaşma:** APRS mesajı gönderme, alma ve ACK (onay) takibi.
- **Yenilenen Web Kontrol Paneli:** Daha düzenli menüler, gelişmiş ayarlar ve sistem durumu takibi.
- **Gelişmiş Digipeater:** Otomatik ve manuel çalışma seçenekleri.
- **APRS Telemetri:** Cihaz ve çalışma bilgilerini APRS üzerinden gönderme seçenekleri.
- **OLED Ekran Menüleri:** Cihaz bilgileri, GPS ve bağlantı durumlarını görüntüleme.
- **Fiziksel Buton Kontrolü:** OLED ekran ve Wi-Fi AP modunu cihaz üzerinden yönetme.
- **Ayar Yedekleme ve Geri Yükleme:** Tüm cihaz ayarlarını JSON dosyası olarak saklama ve geri yükleme.
- **Web OTA Güncelleme:** Firmware'i web panelinden güncelleme.

**Desteklenen donanım:** Yukarıdaki kart tablosuna göre seçim yapın.


**NoLoRa farkı:** ESP32 DIY NoLoRa sürümünde **LoRa RF TX/RX, RF iGate ve RF Digi yoktur**. GPS/Wi-Fi üzerinden APRS-IS Tracker, web panel ve desteklenen ekran özellikleri kullanılır.

**LoRa yapılandırması:** Türkiye'deki 433.775 MHz APRS kullanımı için projede SF12, BW125 kHz, CR 4/5 ayarları esas alınır. Doğru anten ve geçerli amatör telsiz yetkisi gereklidir. RF gücü kartın çıkış katına ve mevzuata uygun tutulmalıdır.

## Web Flasher ile USB kurulumu

[**TA1FM Web Flasher'a git**](https://ta1fm.github.io/TA1FM-LoRa-APRS-iGate-Digipeater/)

1. Chrome veya Edge ile Web Flasher'ı açın.
2. **Açılır menüden kartın tam modelini ve sürümünü** seçin.
3. Uygun USB veri kablosunu bağlayın. LoRa kullanan kartta doğru anten takılı olsun.
4. **INSTALL FIRMWARE** düğmesiyle COM portunu ve yüklemeyi onaylayın.
5. İlk açılışta Wi-Fi/APRS ayarlarını yapılandırın.

Web Flasher, seçilen kart için ilgili **`merged.bin`** görüntüsünü **0x0** ofsetiyle yükler. Mevcut ayarlar silinebilir; yüklemeden önce yedek alın. **`merged.bin` dosyasını OTA paneline vermeyin.** OTA için aynı kartın uygun bölümleme düzeniyle üretilmiş **uygulama `.bin`** dosyası kullanılır.

## İlk kurulum ve web paneli

Kaydedilmiş Wi-Fi yoksa kurulum AP'si oluşturulur:

| Alan | Varsayılan |
|---|---|
| Wi-Fi adı | `TA1FM-APRS-SETUP` |
| AP parolası | `1234567890` |
| Kurulum IP | `http://192.168.4.1` |
| Panel kullanıcısı | `admin` |
| Panel parolası | `1234567890` (varsayılan; ilk kurulumda değiştirin) |

Şifreleri ilk kurulumdan sonra değiştirin, yönetim panelini doğrudan internete açmayın. Kendi amatör telsiz çağrı işaretinizi, SSID'nizi, APRS-IS giriş bilgilerini ve koordinatlarınızı kullanın.

## Kaynak dosyaları ve sürüm yönetimi

V2.1.3 için kartlara özel USB ve OTA BIN dosyaları yayımlanır. Eski firmware ve kaynak dosyaları tarihsel sürümleriyle korunur. [Releases](https://github.com/TA1FM/TA1FM-LoRa-APRS-iGate-Digipeater/releases) ve [sürüm notları](RELEASE_NOTES/) üzerinden geçmiş sürümlere ulaşabilirsiniz.

## Dokümantasyon

- [📘 Türkçe kurulum ve kullanım](KURULUM.md)
- [🛠️ Arduino IDE derleme](DERLEME.md)
- [🔌 Donanım bağlantıları](DONANIM_BAGLANTILARI.md)
- [🌍 English installation guide](INSTALLATION_EN.md)
- [📋 STABLE sürüm notları](RELEASE_NOTES/)

## Ekran görüntüleri

![TA1FM Web Panel](images/webpanel1.png)
![APRS Mesajlar](images/webpanel2.png)
![Heltec OLED / GPS / BME bağlantıları](images/oled-gps-bme-baglanti.png)

Proje: **TA1FM — Türkiye** · Lisans: **GPL-3.0** (depo içindeki LICENSE dosyası geçerlidir).

**73 de TA1FM!** 📡

## Web Flasher dosya duzeni

Web Flasher ana girisi `index.html` olarak kok dizinde kalir. Aktif kurulum JSON dosyalari [web-flasher/manifests](web-flasher/manifests/) klasorundedir; eski Heltec firmware kaynaklari ve BIN dosyalari [archive/heltec-legacy](archive/heltec-legacy/) altindadir. Sorunlu eski DEV8 manifesti [archive/legacy-manifests](archive/legacy-manifests/) klasorunde sadece arsiv amaciyla korunur; Web Flasher secim listesinde bulunmaz. V2.1.0, T-Beam ve DIY cihaz firmware dosyalari kendi klasorlerinde kalir.
