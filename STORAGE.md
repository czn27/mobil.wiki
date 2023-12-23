Storage Units

HDD

Veriler manyetik ortamda saklanır
Toz geçirmez metal içindeki plakalar ve üzerinde hareket eden okuma yazma kafaları vardır. Ayrıca plakalar ile kafaları kontrol eden elektronik karttan oluşur
Dakikada 5400/7200/10000/15000 devire ulaşabilir, bu hıza RPM(Revolutionas Per Minute) denir
3.5/2.5/1.8 inç boyutları vardır

Okuma yazma kafaları plakalara temas etmez, kafalar veriyi sırayla değil rastgele yazarlar, yazılı veriye ulaşmak istediğinde Disk yerleşim tablosu ile erişir.

Plaka yüzeyleri 3 şekilde adreslenir;

İz(Track)
Sektör(Sector)
Küme(Cluster)

HDD'ler pc ile haberleşirken arayüze ihtiyaç duyarlar ve 2 tip arayüz vardır;

IDE(INTEGRATED DRIVE ELECTRONICS): IBM tarafından geliştirilen ATA teknolojisidir. Her IDE portuna 2 HDD veya CD-ROM bağlanabilir.

SATA(SERIAL ATA): PATA'dan sonra geliştirilmiştir. Günümüzde standarttır.

SOLID STATE DRIVE (SSD)

Isı, ses ve mekanik yoktur.
Dijital olarak çalışır
RAM ile aynı prensipte çalışır
Veri yolları her mikroçipe paralel bağlıdır
Hücrelerde silerek yazma işlemi yapıldığından izalatörde hasar oluşur KISA ömürlüdür.


ARAYÜZLER

SCSI(Small Computer System Interface)

Çevre birimi aygıtlar arasında ki iletişimi sağlar
Yazıcı tarayıcı disk ve yedekleme ünitleri içinde kullanılır
8/16 adet aygıt bağlanabilir
15RPM'e kadar çalışır
Daha düşük arama süresine ve daha hızlı aktarım süresine sahip
Aynı anda birden fazla transaction (birden fazla işlemi işleyebiliyor)
Hot Plug (Sunucuyu kapatmadan değişim yapılabilir)
Sıcaklığa dayanıklıdır

SAS (Serial Attached SCSI)

Her aygıtın kendi portu vardır
Stabil ve güvenirlik açısından iyidir
Sinyal düşüşleri yaşanmaz(seri bağlıdır)
SATA ile çalışabilir
8M uzunluğa kadar kablo kullabilir
Expander ile 64 adet aygıta kadar genişleyebilir

Fibre Channel

Veri daha hızlı ve uzak mesafelere taşınması içindir
Aygıt değildir, iletim protokolüdür
Depolama network'lerinde kullanılır
SCSI/SAS komutlarının FC network'ler için dönüşümünü yapar
FC HBA(Host Bus Adapter) kartı ve ona takılı SFP ile kullanılır
 
iSCSI

Aygıt değil uzak iletim protokolüdür
SCSI verilerinin TCP/IP ile uzak sistemlere taşıma yapar
Iniator ve target isimli noktalar arasında oturum gerçekleştirir
Veriyi PDU ile enkapsüle eder
Uzaklık limiti yoktur
Ethernet ile kurulabilir
FC ye göre ucuz kurulumu kolay ve erişilebilir

Array

Bir grup diskin tek bir disk gibi algılanmasını ve davranmasını sağlayan mantıksal bir yapılabilir
Veriler tüm disklere ayrı ayrı yazılır. Bunu ARRAY CONTROLLER  kartı yapar (RAID CONTROLLER)
Disk eklendikçe veri transfer hızı artar
Veriler bölünerek sıralı halde tüm disklere dağılmasına Data Striping denir
Küçük kapasiteli çok sayıda disk kullanılması performansı arttırı
Sistem de kullanılmak istenen disk ve array tercihi array controller kartı tarafından desteklenmelidira

RAID

İki veya daha fazla diskin özel bir yazılım veya donanım ile tek mantıksal sürücü şekline dönüşmesidir
RAID yapılmış disk bozuk sistemden alınıp başka sistemde çalıştırılabilir
Aynı marka model ve boyutta diskler kullanmaya özen gösterilmeli
Disk hatalarını mail atan üretici uygulamalarını veya 3. parti mönitöring uygulaması kullanılmalı
Strip Size performans ve disk sağlığı için önemlidir. Sunucu rolüne göre bunu en baştan yaratın Array controller'ın verileri hangi boyutlara bölerek diske yazacağı anlamına gelir.
Arızalı disk sistem tarafından tolere edilirken rebuilding sistem uzun bir süre yavaşlar
7/24 çalışma koşulunda SATA ve SAS disklerin ömrü ortalama 2 yıldır
Performans ve disk sağlığı için Cache boyutu yüksek bir Array Controller tercih edilmeli
İlk kurulumda RAID bitmeden sunucuyu hizmete vermemeliyiz
Yazılımsal RAID güvenli değildir, donanımsal RAID ve RAID5 tercih etmeye çalışmalıyız
RAID yapısında küçük kapasiteli disklerin aynı RPM de büyük kapasiteli disklerden daha hızlı çalışır



Mirroring; Bir verinin birden fazla diskte olması
Striping; Bir verinin birden fazla diske yazılması
Error-Correction; Arıza halinde arızalı diskin verilerinin diğer disklerden elde edilmesi işlemi

Yazılımsal RAID: işletim sistemi tarafından yapılır, Parity bilgileri CPU tarafından işlenir performansı düşüktür.
Donanımsal RAID: Array controller tarafından yapılır. Performansı daha yüksektir.

RAID 0

Hata Tolerasyonu yoktur. Disk arızasında tüm veriler kaybolur.
En hızlı RAID seviyesidir.
En az 2 diskle çalışır
Performans ve kapasitenin veri bütünlüğünden daha önemli olduğu durumlarda kullanılır.

RAID 1 

Disk Mirroring olarak bilinir.
Hata Tolerasyonu vardır. Disk arızasında veriler kaybolmaz
Veri bütünlüğünün önemli olduğu durumlarda kullanılır
Her diskte aynı veriler vardır
Okuma işleminde performans sağlar çünkü veriye yakın olan kafa çalışır
En az 2 disk gereklidir

RAID 5 

Distributed Data Guarding
En sık kullanılan türdür
1 disk arızası tolere edilebilir 2 disk arızası tolere edilemez
Dengeli olarak veri bütünlüğü ve Performans odaklıdır
RAID 5 için en az 3 disk gereklidi
Toplam alan hesabı yaparken disk boyutundan 1 adet disk eksik hesaplanılır çünkü bir diski parite bilgilerini tutmayı sağlar
Okuma işleminin yoğun olduğu sunucularda kullanılır


İşletim sistemi kurulmadan firmware update/diagnostic(donanımları tarar)


Uzaktan browser ile bağlanmak için IP verdikten sonra login olup yönetim sağlanabilir.

HP > ILO
DELL > IDRAC
LENOVO > XCLARITY

ILO girildikten sonra Lisans girilir

Storage Units

Direc-attached storage (DAS)

LAN üzerinde çalışır doğrudan erişim vardır.
DAS yapısında uygulama ve yazılımlar dosya sunucuları storage ile çalışır


Network-attached storage (NAS)(QNAP,WD,Synlogy)

Networkle yazılımlar disklere erişir
IP'si vardır oradan yönetilir
Erişimler izinle uygulanabilir
Yedek alımı ve ortak alan kullanımı için kullanılır
Birden fazla diskle çalışır ve RAID yapılabilir
NIC Teaming ve Load Balancing destekler
CIFS,SMB(windows),Samba ve NFS(linux) dosya sistemlerini destekler
Serverlera göre dayanıksızdırlar, yedek alımı harici kullanımı önerilmez
Disk bölümlerine BAY denir. 4 Disk 4 Bay gibi
Performans odaklı değildir
Bildirimleri açmayı unutmamak gerekir
Fİrmware updatelerini geçmek gerekir
Kendi adaptörüyle çalıştırılmalıdır



Storage area network (SAN)(3PAR)

FC/Gbe ile bağlantı yapılır 
Maliyetlidir







