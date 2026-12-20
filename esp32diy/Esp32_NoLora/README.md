# ESP32 DIY — No LoRa (Wi-Fi APRS-IS Tracker)

Bu klasör, **ESP32 DevKit 30-pin / LoRa modülü olmayan** TA1FM Wi-Fi APRS-IS Tracker derlemesine ayrılmıştır.

- Kart: ESP32 DevKit 30-pin (ESP32 WROOM)
- LoRa: **YOK** — radyo üzerinden gönderim/alım yapılmaz
- GPS UART: RX GPIO16, TX GPIO17
- OLED I²C: SDA GPIO21, SCL GPIO22
- Durum: **V2.1.3 STABLE — 20 Aralık 2026.** Bu sürüm **LoRa modülsüz** DIY kart içindir.

## V2.1.3 STABLE firmware dosyaları

- [USB kurulumu için birleşik BIN](V2.1.3/TA1FM_V2_1_3_ESP32_DIY_NoLoRa.merged.bin)
- [OTA güncelleme için uygulama BIN](V2.1.3/TA1FM_V2_1_3_ESP32_DIY_NoLoRa.bin)
- [V2.1.3 sürüm notları](../../RELEASE_NOTES/V2.1.3-STABLE.md)

BME280/BMP280 otomatik algılama, canlı telemetri, 1–240 dakika APRS-IS telemetri aralığı ve açılışta seri portta IP bilgisi. RF yoktur.

## Eski DEV8.3 firmware ve kaynak arşivi

Aşağıdaki dosyalar önceki sürüme aittir. [V2.1.3 BETA](V2.1.3-BETA/) da arşivde korunur:

| Dosya | Amaç |
|---|---|
| `TA1FM_LoRa_APRS_Esp32_Diy_Wifi_Tracker.bin` | Uygulama firmware'i; OTA yalnızca uygun bölüm düzeninde |
| `TA1FM_LoRa_APRS_Esp32_Diy_Wifi_Tracker.bootloader.bin` | Bootloader |
| `TA1FM_LoRa_APRS_Esp32_Diy_Wifi_Tracker.partitions.bin` | Bölüm tablosu |
| `TA1FM_LoRa_APRS_Esp32_Diy_Wifi_Tracker.merged.bin` | USB ile tam flash için birleşik görüntü |
| `TA1FM_LoRa_APRS_Esp32_Diy_Wifi_Tracker.ino` | Arduino ana kaynak kodu |

**Dikkat:** `merged.bin` OTA üzerinden yüklenmez. Flash adresleri ve bölüm düzeni dosyalar doğrulanmadan varsayılmamalıdır.

LoRa modülü takılı ESP32 DIY sürümleri ileride ayrı `esp32diy/Esp32_LoRa/` klasörüne konacaktır. Bu klasörde yalnızca No LoRa dosyaları tutulur.

## Kaynak koddan derleme notu

**`board_config.h` ve kart/radyo `variants/` başlık dosyaları artık bu GitHub klasöründedir.** Kaynak koddan derlerken tüm klasör yapısını indirin; yalnız `.ino` yeterli değildir. `board_config.h` içinde ESP32 DevKit ve `TA1FM_RADIO_NONE` seçili olmalıdır.

## Belgeler

[Türkçe kurulum ve kullanım](../../KURULUM.md) · [Derleme](../../DERLEME.md) · [Donanım bağlantıları](../../DONANIM_BAGLANTILARI.md) · [STABLE sürüm notu](../../RELEASE_NOTES/esp32diy-nolora-dev83-stable.md)
