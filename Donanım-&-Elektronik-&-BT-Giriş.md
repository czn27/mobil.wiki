Donanım & Elektronik & BT Giriş

Bilgisayarlar binary(1,0) sistemi ile çalışırlar.

1 = Elektrik var / veri var
0 = Elektrik yok / veri yok

Bit: 1 veya 0 dan oluşur
Byte: 8 bitten oluşur

1024Byte = 1KB
1024KB = 1MB
1024MB = 1GB
1024GB = 1TB
1024TB = 1PB
1024PB = 1EB

ASCII (AMERICAN STANDART CODE OF INFORMATION INTERCHANGE)

Metin karakterlerinin Binary'de ki değerleridir.

Örn: 0 = (00110000) ASCII değeri

x86(64Bit) veri iletimidir

Kuzey Köprüsüne bağlı donanımlar
Bu birimlerden alınan verileri hızlandırıp işlemciye gönderir
PCI-ex
AGP
RAM
CPU
EKRAN KARTI

Güney Köprüsüne bağlı donanımlar

BIOS
SATA-ATA
USB
PCI


Bilgisayar işlemleri 3 aşamalıdır;

Input (klavye,fare,mikrofon..)
Process (işlemci,bellek,anakart,ağ kartı,ekran kartı)
Output (monitör,yazıcı,hoparlör)

CPU (Central Processing Unit)

İşlemleri parçalara bölerek işler buna döngü denir. Örn 3Ghz hızında çalışan bir işlemci saniyede 3 milyar döngü işler.

Mainboard

Tüm donanımların birbiriyle haberleşmesini sağlar

RAM Slot
İşlemci Soket

PCI_e slot ek ses ve ekran kartı takmaya yarar

USB (Universal Serial Bus)

En uyumlu bağlantı noktasıdır
5 versiyonu vardır. USB 1.0/2.0/3.0/3.1/3.2
USB 3.0 Mavi renkle temsil edilir, diğer versiyonlar Beyaz ile gösterilir.
Tah çalıştır mantığı vardır (Plug in play)
USB portlar 5V çıkış verir
Max 5m kablo uzunluğu vardır

BIOS (Binary Input Output System)

Anakartın işletim sistemidir.
Anakartın üstünde ki kaynakları yönetir
ROM bellektir
Donanım ve OS arasında ki köprüdür.
BIOS bilgileri CMOS üzerinde tutar (BIOS Pili)

Görevleri;

CMOS: Açılışın hangi sürücüden yapılacağı bilgisini verir.
POST: İşlemci bellek ve ekran kartının çalışırlık testini yapar.
Shadowing: İşlemcinin ilk çalışması için gerekli bilgileri diskten alır belleğe koyar.

Bellek (Memory) Türleri

Hızlı erişim
Sabit bilgiler
Açılış süreçleri için kullanılırlar

RAM(Random Access Memory)

İşlemcinin hesapları için kullandığı hızlı veri deposudur.
Diske oranla hızlı olduğu için işlemci tarafından tercih eder.
Veriyi elektriksel ortamda geçici saklar, güç kesildiğinde veri silinir
Yapılarına göre SIMM, DIMM, RIMM olarak ayrılır
Çeşitlerine göre EDO,SDRAM,RDRAM,DDR2,DDR3,DDR4 olmak üzere ayrılır

ROM(Read Only Memory)

Veriyi kalıcı olarak yazar, sadece okunabilir ve değiştirilemez

PROM
EPROM
EEPROM
Flash ROM (Flash Disk) olmak üzere çeşitleri vardır.

Power Supply

Tüm parçaların güç kaynağıdır
Şebekeden gelen akımı doğru akıma dönüştürür 220V > 12V dönüştürür
BIOS tan Voltaj ayarı yapılabilir
Ömürleri 500W ile 1200W arasında güç üretirler
Bilgisarın çalışma saati ile PSU nün ömrü ters orantılıdır.

x86 (32-bit)

32 bitte sayı 1,0 lardan oluşacağı için toplam kombinasyon 2^32 kadardır
32 bitlik işlemci en fazla 4GB RAM destekler.Fiziksel RAM'in fazla olması durumu değiştirmez
PAE teknolojisi ile Windowsta görülen 3GB > 4GB yapabilir
Eski işelmcilerin adı x86 olduğundan böyle anılır

x64 (64-bit)

2^48 = 256 TB veri adresleyebilir
PAE ile bu 2^64 e çıkarılabilir teorisel olarak
x64 bit çalışması için OS x64 desteklemesi gerekmektedir
Bu sebeple Windowsta hem files hemde files(x86) klasörü vardır hem 32 hem 64 bit veri işleyebilir

