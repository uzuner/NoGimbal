*GyroFlow Stabilizör Projesi*

## **Hedefler;**

1.  HotShoe ve ColdShoe üzerinden monte edilen “Cyro Modül” verilerini kaydetmek
2.  Elde edilen “Cyro Modül” verilerini “.gcsv” formatında oluşturabilmek
3.  Kamera SDCard’ını okuyup yazabilmeli
4.  Video dosyasına uygun “.gcsv” formatında dosyayı otomatik olarak oluşturabilmek
5.  Ürünün minimum boyut ve ağırlıkta olması
6.  Maksimum batarya verimliliği ile çalışması
7.  Kolay temin edilebilen ve düşük maliyetli bileşenlerle ürünü üretebilmek
8.  Kullanılacak bileşenlerin minimum büyüklükte tek bir PCB üzerinde olabilmesi

## **Projenin merkezinde bulunan GyroFlow “.gcvs” dosya formatı**

Gyroflow'da kullanılan **.GCSV** (Gyroflow Comma Separated Values) formatı, kamera hareketlerini (titreşimleri) stabilize etmek için gerekli olan ham sensör verilerini içeren bir metin dosyasıdır.

-   **d**

**2. Sütun Tanımlamaları (Header Row)**

Veri tablosunun hangi sütununun ne anlama geldiğini gösterir:

**Sütun  Açıklama**

**t**  Timestamp : Kaydın alındığı zaman (tscale ile çarpılmalıdır).

**gx, gy, gz** Gyroscope : X, Y ve Z eksenlerindeki dönüş hızı (açısal hız).

**ax, ay, az** Accelerometer: X, Y ve Z eksenlerindeki ivmelenme (sarsıntı ve yerçekimi).

**mx, my, mz** Magnetometer: X, Y ve Z eksenlerindeki manyetik alan (pusula verisi).

**3. Veri Satırları (Data Rows)**

Buradaki sayılar doğrudan sensörden okunan "ham" değerlerdir. Gyroflow bu değerleri yukarıdaki scale değerleriyle çarparak anlamlandırır.

Örnek GCSV Dosyası:

![](media/5e805c60ca4e5fcb4f872162293c772d.png)

## **Donanım Kabiliyet Gereksinimleri**

1.  **SDCard Okuyucu**: Kamera SD kartları, kartın kapasitesine bağlı olarak farklı **FAT** (File Allocation Table) formatları kullandığından donanımın bu **FAT** yapılarının hepsini desteklemeli.

| **Kart Tipi** | **Kapasite Aralığı** | **Varsayılan Format** |
|---------------|----------------------|-----------------------|
| SD            | 128MB - 2GB          | FAT16                 |
| SDHC          | 4GB - 32GB           | FAT32                 |
| SDXC          | 64GB - 2TB           | exFAT                 |
| SDUC          | 2TB - 128TB          | exFAT                 |

2.  **Cyro Modül**: İdeal stabilizasyon için saniyede 1000 sensör verisi (1000 Hz / 1ms) okunabilmeli ve kaydedilebilmeli.

    Saniyede 1000 veri (1kHz) gibi yüksek hızlara çıkmak istediğinde, sensörün kendi FIFO (First-In-First-Out) belleğinin olması şart.

    FIFO bellek, sensörün okuduğu verileri işlemci gelip alana kadar kendi içinde (donanımsal bir tamponda) biriktirmesini sağlar. Bu sayede mikroişlemci, SD karta yazmakla meşgulken (birkaç milisaniyelik gecikmelerde) sensör verileri kaybolmaz; işlemci boşaldığında FIFO'dan topluca "paket" halinde veriyi çeker.

    Kullanılacak sensör 6DOF (3 eksen jiroskop ve 3 eksen akselerometre) veya 9DOF (3 eksen jiroskop, 3 eksen akselerometre ve 3 eksen manyetometre) olabilir, 6 DOF stabilizasyon için yeterli. 9DOF kullanıldığında 1000Hz (1ms) veri kaydederken manyetometre verisi her satırda değişmeyecektir (çünkü manyetometreler genelde max 100Hz olur.

3.  **Mikro İşlemci**: Veri yazma işlemi işlemciyi bekletir (blocking)bu nedenle en az çift çekirdekli olmalı ve tampon belleği yeterince büyük olmalı ki veri kaybı yaşanmasın.
-   **Core 0**: Sensörden gyro verilerini kesintisiz okur ve kuyruğa (Queue) atar.
-   **Core 1**: Kuyruktaki verileri alır ve SD karta yazar.

    Bu sayede, SD kart yazma yaparken o anki gyro verilerini kaybedilmez.

    **Strateji:** Çift Çekirdekli Mimari

-   **Çekirdek 0 (Sensör İşlemcisi):** Sadece sensörü okur ve veriyi bir "kuyruğa" (FreeRTOS Queue) atar. SD kartın hızıyla ilgilenmez.
-   **Çekirdek 1 (Yazıcı İşlemci):** Kuyrukta veri biriktikçe bunları 512 byte'lık bloklar (SD kartın doğal blok boyutu) halinde SD karta topluca yazar.
-   **Kesintileri Kapat:** WiFi ve Bluetooth işlemciyi çok meşgul eder. 1kHz loglama sırasında eğer ihtiyaç yoksa WiFi.mode(WIFI_OFF); komutuyla bunları kapatmak kararlılığı artırır.
4.  **SDKart Okuyucu**: SD Kart okuyucunun hızı kendinden değil takılan kartın modeli ile alakalıdır.

    Mikro işlemci ile bağlantısı için SD kartlar için iki farklı yöntem sunar:

    **SPI Modu** (Standart) : Herhangi bir boş pine bağlanabilir. Yavaştır ama esnektir. Genelde hazır modüllerle bu yöntem kullanılır.

    **SDMMC Modu** (Hızlı) : ESP32'nin donanımsal özel bir birimidir. Veriyi 1-bit veya 4-bit genişliğinde çok daha hızlı aktarır. Ancak bu mod için belirli pinleri (GPIO 2, 4, 12, 13, 14, 15) kullanmanız şarttır.

5.  **RTC Modül** (Gerçek Zamanlı Saat Modülü): Kesin olmamakla birlikte zaman takibi için gerekebilir.

## **Prototip Donanım**

**İşlemci** : ESP32 mikro işlemci

**Cyro Sensörü** : 6DOF MPU6500 / 9DOF

**SD Kart Okuyucu** : 2 Adet (Sonrasında biri SPI NAND Flash olabilir)

**Ekran** : OLED

**Batarya** : 400mah

**Şarj Modülü** : 1S

## **Örnek mikro işlemci ve cyro modülü**

![](media/04858050f8f9a4de83cecf6576bd3a91.png) ![](media/b420d3355570c09a06464f6e49043e9f.png)

## **Alternatif daha verimli mikro işlemciler**

| **Özellik**             | **ESP32 (Klasik)** | **ESP32-C3**       | **nRF52840 (XIAO)**   | **STM32F411<br>(Black Pill)** | **RP2040 (Zero/Pico)** |
|-------------------------|--------------------|--------------------|-----------------------|-------------------------------|------------------------|
| **Mimari**              | Xtensa Dual-Core   | RISC-V Single-Core | **ARM Cortex-M4F**    | **ARM Cortex-M4**             | ARM Cortex-M0+         |
| **Aktif Akım (Ort.)**   | 80 - 100 mA        | 15 - 25 mA         | **3 - 6 mA**          | 10 - 20 mA (Düşük hızda)      | 18 - 25 mA             |
| **250mAh ile Süre**     | \~1.5 Saat         | \~7 Saat           | **\~30+ Saat**        | \~12 - 15 Saat                | \~6 - 8 Saat           |
| **DMA Desteği**         | Var                | Var                | **Çok Gelişmiş**      | **Mükemmel (Donanımsal)**     | Var                    |
| **SD Kart Arayüzü**     | SPI                | SPI                | SPI                   | **SDIO (Çok Hızlı)**          | SPI                    |
| **Dahili Şarj Devresi** | Yok                | Yok                | **Var (XIAO Modeli)** | Yok                           | Yok                    |
| **Boyut (En Küçük)**    | Orta               | Küçük              | **Süper Minik**       | Küçük                         | Küçük                  |
| **Programlama**         | Çok Kolay          | Çok Kolay          | Kolay (Arduino)       | Orta (CubeIDE/Arduino)        | Çok Kolay              |

## **Alternatif daha verimli sensörler**

| **Özellik** | MPU-6050    | MPU-9250 | BMI-160      | **LSM6DS3** | ISM330DHCX      |
|-------------|-------------|----------|--------------|-------------|-----------------|
| Kategori    | Hobi Klasik | 9-Eksen  | Pil Dostu    | Fiyat/Perf. | Endüstriyel Üst |
| Jiroskop    | Var         | Var      | Var          | Var         | Var             |
| Güç Akım    | \~3.8 mA    | \~3.5 mA | **\~0.9 mA** | \~1.0 mA    | \~1.1 mA        |
| Hız (Max)   | 1 kHz       | 8 kHz    | 1.6 kHz      | **6.6 kHz** | **6.6 kHz**     |
| FIFO Buf.   | 1 KB        | 0.5 KB   | 1 KB         | **8 KB**    | 3 KB            |
| Gürültü     | Yüksek      | Orta     | Düşük        | Düşük       | **Çok Düşük**   |
| Stabilite   | Düşük       | Orta     | İyi          | Çok İyi     | **Mükemmel**    |

## **Yapay Zeka Tavsiyeleri**

Saniyede 1000 örnekleme (1kHz) ve toplamda 500 MB veri hacmi, ESP32'nin limitlerini zorlamasa da **yazma gecikmeleri (latency)** nedeniyle veri kaybı yaşatabilecek bir senaryodur. İki SD kartlı bir sistemde, kartlardan birini cihazın içine "sabit/gömülü" (Internal), diğerini ise "taşınabilir" (Removable) olarak tasarlamak en mantıklı yoldur.

İşte bu sistemi kurmanız için profesyonel mimari önerisi:

**1. Donanım ve Bağlantı Yapısı**

ESP32'nin iki farklı birimi (SDMMC ve SPI) aynı anda kullanarak en yüksek performansı alabilirsiniz.

-   **SD Kart 1 (Sabit - Veri Kaydı İçin):** ESP32'nin **SDMMC** pinlerine (GPIO 2, 4, 12, 13, 14, 15) bağlayın. SDMMC birimi, standart SPI'dan çok daha hızlıdır ve işlemciyi daha az yorar.
-   **SD Kart 2 (Taşınabilir - Veri Aktarımı İçin):** Standart **SPI** (VSPI veya HSPI) hattına bağlayın. Bu kart sadece aktarım sırasında takılacağı için hızı kritik değildir.
-   **Sensör (MPU6500):** Kesinlikle **SPI** üzerinden bağlayın. I2C hattı 1000Hz veri akışında (özellikle diğer işlemler varken) darboğaz oluşturabilir.

**2. Yazılım Mimarisi ve Veri Güvenliği**

SD kartlar veriyi yazarken bazen 200-500ms arası meşgul kalabilir. Bu sırada sensörden veri gelmeye devam edeceği için **Double Buffering (Çift Tamponlama)** kullanmalısınız.

**A. Çift Çekirdek (Dual Core) Yönetimi**

-   **Core 1 (Sensör Okuma):** Yüksek öncelikli bir görev (Task) oluşturun. Her 1ms'de bir MPU6500'den 12-16 byte'lık ham binary veriyi okuyup bir **Ring Buffer**'a (halka tampon) atsın.
-   **Core 0 (SD Yazma):** Tampon bellek belirli bir boyuta (örneğin 16KB) ulaştığında, Core 0 bu veri paketini toplu halde Sabit SD Karta yazsın.

**B. Veri Formatı**

500 MB veri için asla CSV veya metin formatı kullanmayın. Veriyi **Binary (.bin)** olarak kaydedin.

-   **Neden?** \* Metin formatı (ASCII) çok daha fazla yer kaplar (500 MB olur 1.5 GB).
    -   fprintf gibi fonksiyonlar işlemciyi çok yorar. Binary yazmak *( file.write((uint8_t \*)&data, sizeof(data)) )* çok daha hızlıdır.

**3. Aktarım Senaryosu (SD1'den SD2'ye)**

İkinci kart takıldığında yapılacak işlem bir "dosya kopyalama" algoritmasıdır:

1.  **Algılama:** İkinci SD kartın takıldığını bir pin üzerinden (Card Detect) veya manuel bir butonla algılayın.
2.  **Kopyalama:** Sabit karttaki dosyayı 32KB'lık bloklar halinde okuyup, ikinci karta yazın.
3.  **Doğrulama:** Aktarım bittiğinde dosya boyutlarını karşılaştırın. 500 MB'lık verinin bir karttan diğerine geçmesi, SD kart hızına bağlı olarak yaklaşık **2-5 dakika** sürecektir.

**4. Kapasite ve Süre Analizi**

-   **Örneklem:** 16 Byte (Zaman damgası + Accel + Gyro).
-   **500 MB Kayıt Süresi:** Yaklaşık **8.5-9 saat** kesintisiz kayıt yapabilirsiniz.
-   **Güç Tüketimi:** SD karta yazma anında ESP32 anlık olarak 150-200mA akım çekebilir. Besleme hattına **470uF'lık bir kapasitör** eklemek, voltaj düşüşünden kaynaklı dosya bozulmalarını engeller.

**Özet Tavsiye**

Eğer sisteminiz fiziksel olarak çok sarsılacak bir ortamdaysa (örneğin bir roket veya yarış arabası), "Sabit SD Kart" yerine **2Gbit SPI NAND Flash** (W25N02 gibi) lehimlemeniz çok daha güvenilir olur. Ancak sarsıntı az ise çift SD kart çözümü yazılım tarafında sizi daha az uğraştıracaktır.
