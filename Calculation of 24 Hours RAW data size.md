## *Saniyede 1000 Gyro (6DOF) verisinin (14byte \* 1000 / sn.) kayıt büyüklüğü*

🔢 **1. Veri yapısı**

Her satır:

t, gx, gy, gz, ax, ay, az → 7 değer

**1. Satır sayısı**

-   Saniyede **1000 satır**
-   1 gün = **86400 saniye**

Toplam satır:

1000 × 86400 = 86,400,000 satır

**2. Bir satırın boyutu (ortalama)**

Verdiğin örnek satırlardan birini inceleyelim:

0,39,86,183,-1137,-15689,-2986

Bu satır yaklaşık:

-   \~35–45 karakter (virgüller dahil)
-   \+1 newline (\\n)

Ortalama ≈ **40–50 byte** diyebiliriz.

Orta değer alalım: **45 byte/satır**

**3. Toplam boyut**

86,400,000 × 45 byte ≈ 3,888,000,000 byte

**4. MB / GB cinsinden**

-   MB (1 MB ≈ 1,000,000 byte): ≈ 3888 MB
-   GB: ≈ 3.9 GB

**✅ Sonuç**

**24 saatte yaklaşık:**  
👉 **3.5 – 4.5 GB arası**  
👉 Ortalama: **\~3.9 GB text dosyası**

## *Diğer veri tipleriyle kayıt karşılaştırılması*

**📦 1. Genel Heksadesimal senaryo**

**🔹 TEXT (metin olarak, virgüllü)** 👉 **\~3.0 – 3.2 GB**

**🔹 HEX (metin olarak, virgüllü)** 👉 **\~3.0 – 3.2 GB**

**🔹 HEX (sıkı format, ayraçsız)** 👉 **\~2.4 GB**

**📦 2. En yaygın binary senaryo**

**✅ Senaryo A: 16-bit (int16) kullanırsan**

Her değer = **2 byte**

$$
7 \times 2 = 1 4 \text{ byte per row}
$$

Toplam satır:

86,400,000 satır

Toplam boyut:

86,400,000 × 14 = 1,209,600,000 byte

👉 **≈ 1.21 GB**

**📦 3. Alternatif senaryolar**

**🔹 Senaryo B: 32-bit (int32 / float)**

Her değer = **4 byte**

7 × 4 = 28 byte/satır

Toplam:

86,400,000 × 28 ≈ 2.42 GB

👉 **≈ 2.4 GB**

**✅ Özet**

| **Format**     | **Boyut**      |
|----------------|----------------|
| CSV (text)     | \~ 3.9 GB      |
| HEX (text)     | \~ 2.4–3.2 GB  |
| Binary (int16) | **\~ 1.21 GB** |
| Binary (mixed) | **\~ 1.38 GB** |
| Binary (int32) | \~ 2.4 GB      |
