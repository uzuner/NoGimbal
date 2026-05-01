NodeMCU V3 (LoLin), popüler ESP8266 tabanlı bir IoT geliştirme kartıdır ve genellikle CH340G USB-to-Serial dönüştürücü ile donatılmıştır. Bu versiyon, "Amica" gibi diğer versiyonlara kıyasla daha geniş bir pin aralığına (1.1 inç) sahip olmasıyla bilinir. 



Teknik Özellikler

Mikrokontrolcü: ESP8266 (ESP-12E veya ESP-12F modülü).

İşlemci: Tensilica L106 32-bit RISC, 80 MHz (160 MHz'e kadar çıkarılabilir).

Bellek: 4 MB (32 MBit) Flash bellek.

USB Arayüzü: CH340G USB-to-TTL dönüştürücü (Bilgisayar bağlantısı ve programlama için).

Çalışma Gerilimi: 3.3V (Dahili regülatör ile USB'den 5V beslenebilir).

Giriş Gerilimi (VIN): Tavsiye edilen 7-12V, maksimum 20V.

Bağlantı: 802.11 b/g/n Wi-Fi, entegre PCB anten. 



Pin Yapısı ve Fonksiyonlar

Kart üzerinde 30 pin bulunur ve bunların çoğu çok fonksiyonludur: 



GPIO: 11 adet dijital pin (PWM, I2C, SPI desteği ile).

ADC: 1 adet analog giriş (Maksimum 1.0V veya dahili bölücü ile 3.3V).

İletişim: UART, SPI ve yazılımsal I2C desteği. 



CH340G USB-Serial Dönüştürücü

Bu kartta bulunan CH340G çipi, bilgisayarın USB portunu standart bir UART arayüzüne dönüştürür: 



Hız: 50bps ile 2Mbps arası baud hızı desteği.

Sürücü: Genellikle Windows 10/11 tarafından otomatik tanınır, aksi halde WCH resmi sitesinden CH341SER sürücüsü indirilmelidir.

Kristal: Harici bir 12MHz kristal ile çalışır. 



Programlama Seçenekleri

Lua: Orijinal NodeMCU firmware'i ile Lua scriptleri yazılabilir.

Arduino IDE: C++ ile programlama yapmak için en yaygın kullanılan yöntemdir.

MicroPython: Python dili ile IoT projeleri geliştirmek için uygundur.

