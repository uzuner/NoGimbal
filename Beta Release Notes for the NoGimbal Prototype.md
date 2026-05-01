**NoGimble Prototip Projesinde Beta Sürüm Notları**

**Hangi Altyapıyı (Firmware/Framework)**

**1. Adafruit nRF52 Core (Arduino IDE)**

-   **Artıları:** Kütüphane desteği devasadır. LSM6DSR, SdFat (SD kart için), Adafruit_SPIFlash (Winbond için) ve Adafruit_GFX (OLED için) hazır kütüphanelerle gelir.
-   **Eksileri:** Arduino'nun yapısı gereği her şeyi sırayla (senkron) yapmak eğilimindedir. 1 kHz hızında veri okurken OLED ekranı güncellemek veya SD karta yazmak, veri kaybına (darboğaz) neden olabilir. Ücretsiz FreeRTOS desteği ile görevleri multithreading şeklinde bölmemiz mümkün.
-   **OTA (Bluetooth Güncelleme):** Adafruit'in bootloader'ı ve kütüphaneleri üzerinden; akıllı telefona yüklenecek “Adafruit Bluefruit” uygulaması ile kablosuz (OTA) kod yüklemesi sağlanabilmekte.

**2. nRF Connect SDK / Zephyr RTOS (Endüstri Standardı)**

-   **Artıları:** Mükemmel güç yönetimi, gerçek zamanlı çoklu görev (RTOS) ve "Direct Memory Access" (DMA) kullanımı. İşlemci uyurken arka planda SPI üzerinden veriler akmaya devam edebilir. Hedef profesyonel bir ürün çıkartmaksa kesinlikle seçmemiz gereken yol bu.
-   **Eksileri:** Öğrenme eğrisi Arduino'ya göre çok daha diktir. C dili ve DeviceTree (donanım ağacı) mantığı ile çalışır.
-   **OTA (Bluetooth Güncelleme):** MCUmgr ve SMP (Server Management Protocol) ile kusursuz ve en güvenli OTA desteğini sunar.

    **Seçim aşamasındaki adımlar**

    Arduino hobi ve hızlı prototipleme dünyasının kralıyken, Zephyr (ve onu kullanan nRF Connect SDK) daha çok endüstriyel ve profesyonel cihazların arka planında çalışan bir sistemdir.

    Bu projede saniyede 1000 veri (1ms'de bir işlem) okuyup aynı anda flash bellek, çift SD kart ve ekran yönetmesi gereken bir sistemde, Arduino IDE'nin nefesi çabuk kesilebilir.

    Zephyr'in bu projede Arduino'nun yapamadığı (veya çok zorlandığı) noktaları nasıl çözüyor:

    **1. "Sırayla Yapmak" Yerine "Aynı Anda Yapmak" (RTOS Mantığı)**

    Arduino IDE'nin temelinde **"Super-Loop"** (Sonsuz Döngü) yatar. İşlemler loop() içinde yukarıdan aşağıya sırayla çalışır.

1.  **Arduino'daki Sorun:** SD karta veri yazma işlemi bazen 20-30 milisaniye sürer. Arduino bu yazma işlemi bitene kadar donar. Bu donma sırasında LSM6DSR'den gelen 1 milisaniyelik 20-30 adet veriyi tamamen kaçırılabilir.
2.  **Zephyr'in Çözümü:** Zephyr bir **RTOS**'tur (Gerçek Zamanlı İşletim Sistemi). İşlemleri "Thread" (iş parçacığı) adı verilen parçalara böler. SD karta yazma işlemi arka planda devam ederken, sistem 1ms'de bir sensörden veri okumayı asla aksatmaz. Ekran güncellemesi bu sırada başka bir thread olarak çalışır. Bir işlem diğerini asla bloke etmez.

    **2. Kusursuz ve Otomatik Güç Yönetimi** (Minimum pil tüketimi hedefimiz var)

-   **Arduino'daki Sorun:** Düşük güç tüketimi için işlemciyi uyutmak ( sleep() ) ve uyandırmak kod içinde manuel olarak yönetmek gereken ve bazen sensör kütüphaneleriyle çakışan karmaşık bir iştir. Bekletme işlemlerinde delay() kullandığında bile işlemci boş yere çalışıp pil tüketmeye devam eder.
-   **Zephyr'in Çözümü:** Zephyr'de sistem uyku modunu kendi kendine yönetir. Eğer o an çalışan aktif bir görev (Thread) yoksa, sistem çipi mikrosaniyeler içinde en düşük güç moduna alır. Sensörden veri geldiğinde uyanır, işini halleder ve sen hiçbir kod yazılmasına gerek kalmadan tekrar uykuya geçer.

    **3. Donanım Ağacı (DeviceTree) ile Çakışma Sorunları Çözümü**

    Bu projende 4 farklı donanım (Sensör, Winbond, 2 adet SD Kart) ve bir de I2C ekran var.

-   **Arduino'daki Sorun:** Kod içinde pinleri tanımlarsın. İki farklı kütüphane aynı SPI veri yolunu farklı hızlarda kullanmaya çalışırsa çakışmalar başlar, veriler bozulur.
-   **Zephyr'in Çözümü:** Zephyr'de DeviceTree (.dts) adında donanıma özel bir yapılandırma dosyası vardır. Kod yazmaya başlamadan önce hangi pinin hangi donanıma bağlandığını, hangi SPI yolunun kime ait olduğunu işletim sistemine "tanıtırsın". Bu sayede donanım çakışması yaşanması imkânsız hale gelir.

    **4. Güvenli "Rollback" Özellikli OTA (Kablosuz Güncelleme)**

    İşlemciye Bluetooth üzerinden yazılım atacağını belirttin.

-   **Arduino'daki Sorun:** OTA üzerinden yeni yazılımı atarken bağlantı koparsa veya güncellenmiş yazılımda bir kod hatası varsa, kart çöker (brick olur). Tekrar kabloyla bağlanıp sıfırdan yazılım atmak gerekir.
-   **Zephyr'in Çözümü:** Zephyr, MCUboot adında endüstri standardı bir bootloader kullanır. Yeni yazılımı atarsın, sistem yeniden başlar. Eğer yeni yazılımda bir çökme olursa veya düzgün çalışmazsa, cihaz bunu anlar ve otomatik olarak bir önceki çalışan eski yazılıma geri döner.

    **Zephyr'in Öğrenme Eğrisi**

    Tüm bu profesyonel özelliklerin bir bedeli var: **Zorluk**. Arduino'da ekrana yazı yazdırmak için kütüphaneyi indirip display.print("Merhaba") yazmak yeterlidir. Zephyr'de aynı işlem için DeviceTree konfigürasyonu yapman, proje derleme ayarlarını (CMakeLists.txt) düzenlemen ve donanım kayıtçılarını (registers) bilmek gerekir. Zephyr öğrenmek, mimarisi tamamen farklı, yeni bir dil öğrenmek gibidir ve başlangıçta bolca baş ağrısı yapabilir.

**PCB ve Hızlı Prototipleme Çözümü**

Donanım (PCB) ve yazılım (Arduino veya Zephyr) birbirinden bağımsız katmanlar. Bu nedenle mikrodenetleyici, içine yüklediğin kodun hangi platformda yazıldığını bilmez; o sadece voltaj seviyelerini okur ve yazar. Dolayısıyla, prototipi hızlıca ayağa kaldırmak için Arduino IDE ile başlayıp, sistemin limitlerine ulaştığında (veya daha profesyonel bir yapıya geçmek istediğinde) **aynı PCB'yi çöpe atmadan Zephyr RTOS ile sıfırdan programlayabiliriz.**

Hatta nRF52840 bu konuda bize devasa bir esneklik sunuyor: Çipte donanımsal bir özellik olan **Pin Multiplexing** (Pin Çoklama) bulunuyor. Bu sayede I2C, SPI veya UART gibi donanım yollarını çip üzerindeki *neredeyse her dijital pine* yazılımla atayabilme özelliği sunuyor. Yani Arduino'da "MISO" olarak kullandığın bir pini, Zephyr'in DeviceTree dosyasında sadece bir satır kod değiştirerek yine "MISO" olarak kullanmaya devam edebiliyorsun.

Ancak, gelecekte bu geçişi sorunsuz yapabilmek için **PCB tasarımını yaparken şu 3 altın kurala dikkat etmek hayati önem taşıyor**

1.  **SWD Pinlerini (Programlama Arayüzü) Kesinlikle Dışarı Çıkarılmalı**

Arduino IDE'den Zephyr ortamına geçerken, kartın içindeki Adafruit Bootloader'ı silmek ve yerine Zephyr'in MCUboot'unu yüklemek gerekecek. Bu işlemi USB üzerinden yapamayız.

-   PCB'ni çizerken nRF52840'ın **SWDIO**, **SWDCLK**, **RESET**, **3.3V** ve **GND** pinlerini mutlaka bir header (pin yuvası) veya pogo-pin test noktası olarak tasarıma eklemek gerekecek. Gelecekte bir J-Link veya ST-Link cihazını buraya bağlayıp çipin beynini tamamen baştan yazabileceğiz.
2.  **Harici 32.768 kHz Kristal (LFXO) Eklenmeli**

Düşük güç tüketimi ve Bluetooth bağlantısı için nRF52840'ın zamanlamayı çok hassas tutması gerekir.

-   Arduino bazen çipin içindeki dahili osilatörü kullanarak idare edebilir ancak Zephyr ve Nordic'in Bluetooth yığını (SoftDevice) harici bir **32.768 kHz kristale** ihtiyaç duyar. Tasarımında bu kristal ve kapasitörleri olmazsa Zephyr'i çalıştırırken çok ciddi sorunlar (çökme veya aşırı pil tüketimi) yaşanabilir.
3.  **Anten Çevresine Yüksek Hızlı Hat Çekme**

Saniyede 1000 veri demek, SPI hatlarında sürekli ve çok hızlı bir veri akışı (Megahertz seviyesinde kare dalgalar) olması demektir.

-   PCB tasarımında SPI pinlerini (Sensör, SD Kart ve Flash bellek için) çipin Bluetooth antenine (veya anten çıkış pinine) çok yakın tutmamak gerekir. Hızlı sinyaller antende parazit yaratır ve Bluetooth güncellemeleri (OTA) sırasında bağlantının kopmasına neden olabilir.

Özetle; bu 3 donanımsal detaya dikkat ederek çizilecek bir PCB, bugün Arduino ile "hızlı prototip" kartının, yarın ise Zephyr ile çalışan "endüstriyel kalitede" bir son ürün olmasını sağlayacaktır.

**Proje Mimarisi İçin Kritik Konular**

1.  **Veri Yolu (SPI) Yönetimi ve DMA**
-   nRF52840'ın en büyük avantajı **4 adet bağımsız donanımsal SPI (SPIM)** modülüne sahip olmasıdır. Bu cihazların hepsini aynı SPI hattına (aynı SCK, MISO, MOSI pinlerine) bağlarsak, 1000 Hz hızında korkunç bir trafik sıkışıklığı yaşanır. nRF52840 kullanarak, 4 farklı donanımsal SPI ve I2C veri yolunu kullanabilir ve hem enerji verimliliği hem de yüksek performans sağlamış oluruz.
    -   SPIM0 -\> Sadece LSM6DSR'a (6DOF İvme Sensörü) tahsis edilecek.
    -   SPIM1 -\> W25Q128 (Flash Bellek) için kullanılacak.
    -   SPIM2 -\> 1. SD Kart için kullanılacak.
    -   SPIM3 -\> 2. SD Kart için kullanılacak.
    -   I2C -\> SSD1306 OLED Ekranı için kullanılacak.
-   Böylece modüller birbirini beklemek zorunda kalmaz
-   İşlemci üzerinde bulunan EasyDMA donanımı, verileri, işlemciyi hiç yormadan (ve pil harcamadan) doğrudan belleğe aktarır.
2.  **LSM6DSR FIFO Buffer ve Uyku Modu (Düşük Güç)**
-   Modülün kendi donanımsal 9KB’lık FIFO bufferı olması, verileri buffer dolana kadar kendi üzerinde tutacağı için en performanslı sonucu verecektir.
-   nRF52840 (işlemci) sürekli uykuda kalmalı. LSM6DSR (sensör) kendi içinde 1 kHz (1000 veri/sn.) ile verileri toplayıp buffer'ı dolmaya yaklaştığında nRF52840'a bir "İnterrupt (Kesme)" pini üzerinden sinyal göndermeli. Bu interrupt sinyali ile işlemci uyandırılmalı ve DMA ile tüm buffer'ı milisaniyeler içinde çekip Winbond flash'a yazmalı ve tekrar uykuya dalmalı. Düşük güç tüketiminin sırrı bu noktada ortaya çıkıyor.
3.  **Çift SD Kart ve Winbond Döngüsü**
-   SD kartlar veri yazarken (özellikle yeni bir sektör açarken) bazen 10-50 milisaniye arası "meşgul" duruma düşebilirler (SD Card Write Latency).
-   Eğer veriyi doğrudan SD karta yazmaya çalışsaydık 1 kHz'lik veri akışını kaçırabilirdik. Ancak araya 16 MB'lık (128M-bit) Winbond Flash belleği tampon olarak kullanmak mimari açıdan veri kaybını önleyecektir. Flash bellekler gecikmesiz çalışır bu nedenle Winbond dolduğunda büyük bir blok halinde SD karta aktarmak sistemi inanılmaz rahatlatacaktır.
4.  **Bluetooth üzerinden Yazılım Güncellenmesi (OTA - DFU)**
-   nRF52840 bu konuda gerçekten rakipsiz diyebilirim. Arduino IDE kullanırsak koda Bluefruit.OTA.begin() fonksiyonunu eklememiz yeterli olacaktır. Kart enerji aldığında arka planda bir Bluetooth servisi yayınlar. Yeni yazılımını derleyip .zip dosyası olarak telefonuna atarsın ve “Adafruit Bluefruit” uygulaması üzerinden kablosuz olarak karta yeni yazılımı atabilirsin.

    **Donanım Mimarisi ve Pin Dağılım Taslağı**

    Saniyede 1000 örnek (1 kHz) veri okuma ve eş zamanlı çift SD kart/ekran yönetimi için **nRF52840**'ın donanımsal kaynaklarını en verimli şekilde kullanacak taslak pin dağılımı aşağıdaki gibi olabilir:

    nRF52840'ta 4 adet bağımsız SPI (SPIM) modülü bulunur. Bunları görevlerine göre ayırmak, "trafik sıkışıklığını" önler.

| **Donanım**         | **Haberleşme**    | **Önerilen Pin Kullanımı / Strateji**                                                                                          |
|---------------------|-------------------|--------------------------------------------------------------------------------------------------------------------------------|
| **LSM6DSR (IMU)**   | **SPI 0** (Hızlı) | Sadece bu sensöre özel bir SPI hattı kurmalısın. Veri kaçırmamak için en yüksek öncelik burada olmalı.                         |
| **W25Q128 (Flash)** | **SPI 1**         | Flash bellek, IMU buffer'ı dolduğunda çok hızlı yazma yapabilmek için ikinci SPI yolunda olmalı.                               |
| **SD Kart 1 & 2**   | **SPI 2**         | İki SD kartı aynı SPI hattına (aynı MOSI, MISO, SCK) bağlayabilirsin ancak **CS (Chip Select)** pinleri mutlaka farklı olmalı. |
| **\~SD Kart 2**     | **SPI 3**         | Alternatif olarak ikinci farklı SDKartı farklı SPI pinlerine bağlamak da mümkün.                                               |
| **SSD1306 (OLED)**  | **I2C (TWI)**     | Ekran yavaş bileşen. SPI hatlarını meşgul etmemesi için mutlaka I2C üzerinden bağlanmalı.                                      |
| **Butonlar**        | **GPIO**          | Başlat/Durdur butonlarıi vb. için dahili "Pull-up" direnci olan tuş sayısı kadar boş pinler.                                   |

**Kritik Tasarım İpuçları (PCB Çizerken)**

1.  **Kesme (Interrupt) Pini:**

    LSM6DSR'nin **INT1** pininin, nRF52840'ın bir GPIO'suna mutlaka bağlamak gerekiyor. Yazılımda "buffer doldu mu?" diye sormak yerine, sensör "Buffer doldu, gel veriyi al" dediğinde işlemcinin uyanmasını bu pin sağlar.

2.  **SPI Hızları:**

    LSM6DSR ile SPI üzerinden 10 MHz'e kadar çıkılabilmekte. Ancak SD kart modülleri için kablolama uzunsa hızı düşürmek gerekebilir. PCB yollarını mümkün olduğunca kısa ve birbirine paralel tutmaya çalışmak mantıklı olacaktır.

3.  **Güç Katı (LDO):**

    Aynı anda hem Bluetooth, hem SD kart (yazarken anlık yüksek akım çeker), hem de OLED ekran çalışacak. Seçilecek 3.3V regülatörünün (LDO) en az **500mA - 600mA** verebilmeli. Aksi takdirde SD karta yazma anında voltaj düşer ve mikroişlemci reset atabilir.

4.  **Kapasitörler:**

    Winbond Flash ve her bir SD kart yuvasının hemen yanına (mümkünse 1mm mesafeye) **100nF ve 10uF** kapasitörler eklenmeli. Bu, yüksek hızlı veri transferindeki elektriksel gürültüyü süzer.
