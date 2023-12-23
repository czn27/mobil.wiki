Network

Ağ bileşenleri 

Yazılım(İşletim Sistemleri,iletişim protokolleri,ağ programları) ve donanımlardan(hub,switch,router,kablo,fw,NIC) oluşur

NIC(Network Interface Card)

Ağa bağlanmmak için zorunlu bir donanımdır
Ağa gönderilcek olan veriyi elektrik sinyaline dönüştürür ve koblo veya antene iletir
ISA / PCI slotlarına takılırlar
Günümüzde anakarta gömülü de üretirler
10Mbps(Ethernet)/100Mbps(FastEthernet)/1Gbps(Gigabit Ethernet) 10Gbps(10GbpsEthernet) olarak 4 seviyeye ayrılır(En yaygını 1Gbps)
Ethernet ile NIC ayrı terimlerdir. NIC etherneti kapsar.

BNC NIC > Coaksiyel kablo takılır en fazla 10Mbps hızdadır
Combo NIC > Coaksiyel ve UTP kablo takılır en fazla 10Mbps hızdadır
RJ45 NIC > UTP kablo takılır en fazla 1Gbps hızdadır
Wireless NIC > Kablosuzdur en fazla 1Gbps hızdadır

Repeater / Hub

UTP kablo sinyali max 100M mesafeye taşınır. Daha uzak mesafeye çalışabilmesi için araya repeater veya hub konulması gerekmektedir.
Sinyalin azalan gücünü yükselterek daha uzak mesafeye veri iletimi sağlar

Repeater tek portlu
Hub çok portlu

Network Switch

Bilgisayar ve diğer ağ donanımlarını birbirine bağlar
Hub ve Repeater dan farklı olarak kendisine bağlı olan cihazların MAC adreslerini bilmesi ve iletişimi MAC adreslerine göre adreslerin
Gelen verileri hedefe tablosuna MAC ARP table bakarak gönderir. Tablosunda yoksa broadcat(tüm ağa yollar) yapar.
OSI ve TCP/IP katmanlarının 2 ve 3 te çalışır
L3 switchlerde IP routing Port mirroring VLA Port-MAC Matching(Yabancı bir kablo/cihaz takıldığında o cihazın MAC adresi yabancı olduğundan networke dahil olmamasını sağlar.) gibi teknolojiler bulunmaktadır.
Switchler CLI veya Web arayüzü üzerinden config edilirler
Birbirlerine de bağlabilirler birbirine bağlı oldukları porta Uplink Port denir.
8/16/24/48/Backbone Switch(Modülerdir/Port sayısı arttırılabilir/Performans odaklıdır/L3 te çalışır)
GBIC(Gigabit Interface Converter) / SFP(Small Form - Factor Pluggable) modülü takılabilir

Router

WAN ve LAN arasında haberleşmeyi sağlar
MAC adreslerine göre değil IP adreslerine göre yönlendirme yapar
Veriyi en kısa yoldan eriştirmeye çalışır ulaşırken uğradığı her adrese HOP denir
L3 Switch, FW ve Modem router görevi görürler

Modem

Analog-Dijital ve Dijital-Dijital dönüşümü yapar


Firewall

Yazılımsal ve donanımsal olarak iki tiptir
Local ve WAN arasında gelen giden paketlerin kontrolünü yapar. Siber tehditleri bloklar
WEB veya CLI olarak config edilir
UTM(antivirüs/DLP/IPS/IDS) birden çok güvenlik özelliği olan FWdir
Router özelliği vardır

Twisted-Pair Kablo

Birbirlerine ikili bağlıdır
LAN,switch ve pcler arasında kullanılır
100m kadar sinyal taşır
RJ45 jack kullanırlar
UTP VE STP türleri vardır 

Fiber Optik Kablo

Fotonlar ile iletim yapar

Single ve Multi Mod olmak üzere ikiye ayrılır

Topolojiler

Cihazların kablo ve bağlantı haritasıdır.

Bus Topoloji: Cihazlar birbirine doğrusal bir kablo ile bağlıdır

Star Topoloji: Switch,router gibi cihazlarla bağlantı vardır

Ring Topoloji: Fiziksel olarak stara benzer ama mantıksal olarak ringtir veriler ağ üzerinde halka şeklinde bir döngüye sahiptir

LAN: Local Area Network: Yüksek hızlı güvenilir
Wide Area Network: Coğrafi bağımsız farklı networklerin birleşmesi (İnternet)

Toll Network: Servis sağlayıcısna ait ağ bulutudur
POP: Servis sağlayıcısının bulunduğu noktadır
CPE: Servis sağlayıcısının müşteri binalarında bulunduğu cihaz
Local Loop: POP'tan ISP ye yapılan kablo
CO switch: Kullanıcıya hizmet veren en yakın switch
Demorcation: CPE nin bittiği ve Local Loop'un başladığı noktadır
ISP: İnternet servis sağlayıcı(Turkcell/TTNET/Vodafone)


OSI MODELİ

Application 

E-posta dosya web erişimi hizmetlerini sağlar
Presentation gelen ve giden paketin iletişimini sağlar
DNS,WWW,HTTP,P2P,E-MAIL-POP-SMTP,Telnet,FTP protokollerini kullanır

Presentation

Application dan gelen istekleri yorumlar alt katmanlara iletir
Encription - Deencription işlemelerini yapar sıkıştırma işlemini yapar
HTML DOC JPEG MP3 burada çalışır

Session

Uygulamalar arası oturum açar
Oturumun kopmaması çakışmaması senkranizasyonu görevi vardır
TCP RPC burada çalışır

Transport

Paketi alıcıya iletir
Parçaları böler ve paketlere ayırır
Webde gezerken aynı anda download yapabilmeyi sağlayan katmandır
TCP UDP SSL TLS burada çalışır

Network

Paketleri yönlendirir
QoS çalışır
Paketler segmentlere ayrılır
IP ARP IPSec ICMP burada çalışır

Data-Link

Veri elektrik sinyaline dönüşüp kabloya iletilir.
MAC adresinin kullanıldığı katmandır
Segmentleri framelere böler
Framelere CRC bilgisi ekler bozulmaya karşı bu bilgi kontrol edilir
Ethernet 802.11 MAC FC Token Ring burada çalışır

Physical

Elektriksel optik veya wireless gelen sinyalleri iletir
Frameler bitlere dönüşür
Sadece iletim yapar
Kablo RS232 RJ45 burada çalışır


TCP/IP 

Bağlantı güvenlidir
Three Way Handshake prensibi vardır
SYN-ACK bilgileri ile verinin iletimini kontrol eder
UDP'den yavaştır

UDP(User Datagram Protocol)

Bağlantı temelli değildir
TCP'den hızlıdır
Önemli olan hızdır (online görüşme,canlı yayın vs.)

Port bir apartman gibidir. Protokol ise bir yol gibidir.
Protokolün portu olmaz, Portun protokolü olur.

Bilgisayarlarda 65536 port bulunur
Portlar bilgisayarların giriş kapılarıdır

Ağ cihazlarının 2 adresi vardır.

MAC

Fiziksel adresdir
48 bittir
Ağ kartının ROM belleğine yazılır

IP

Mantıksal adrestir
Cihazlara yöneticiler tarafından verilir
APIPA veya DHCP ile IP alır

ICMP(Internet Control Message Protocol)

Ping: Kaynaktan hedef IP adresine 32 bitlik gönderilen küçük mesajdır. 
Mesajı alan pc cevap verir
Mesajın hedefe ulaşması zamanlarınıda gösterir.


Tracert: Kaynaktan hedef IP ye giden süreyi ve giderken uğradığı cihazların IP bilgilerini verir.

IP adreslerinin Network ID ve Host ID sini belirleyen faktör Subnet Mask
Her IP nin Subnet Mask ve sınıfı vardır

A 1-126   / 255.0.0.0
B 128-191 / 255.255.0.0
C 192-223 / 255.255.255.0
D 224-239 / Multicast için ayrılmıştır
E 240-254 / Deneme ve test amaçlı kullanılır

Bir networke ki IP'lerin Network ID'si aynı; Host ID'si farklı olmak zorundadır
Bir IP adresinde 255'ten büyük rakam olamaz
Her IP'nin subneti dahil olmak zorundadır
127.0.0.1 IP'sinide kullanamayız. Bu IP bilgisayarın kendisine aittir. Networkte ki yerinden bağımsız olarak her bilgisayarın kendisini temsil eder.(Loopback IP)
223'ten büyük rakamlı IP'leri kullanamayız, 224-255 arasında ki bu aralık networksel işlemler ve otomatik iletişimler içindir(Broadcast yapmak gibi)

npca.cpl > ile network paneli açar


Unicast > Bir cihazdan bir cihaza iletim yapılmasıdır
Multicast > Bir cihazdan sadece belirli bir gruba yapılan iletimdir
Broadcast > Bir cihazdan tüm cihazlara yapılan iletimdir

DNS

Bilgisayarlar IP ile haberleşirler (google.com'u bilgisayar bilmez ama bu adresin IP adresini bilir) bu çevrimi DNS yapar
LAN ve WAN'da kullanılır
Bilgisayarlar isim çözerken DNS'ten önce sırasıyla;

HOST dosyası: Sabit bir dosyadır host isimlerini çözer manuel doldurulur (c>windows>system32>drivers>etc)
Cache: Öğrenilen IP leri tekrar istendiğinde geçici süre saklar buna TTL değeri denir
DNS Sunucu: Veritabanında host ve IP adreslerini tutan sunucudur, clientın DNS Serveri ortamda tanıması gerekir
Broadcast: Bilgisayarların isimlerini çözmek için tüm ağa çağrı yapar

DNS Resolver: DNS sunuculara sorgu atan clientlarda çalışan servislerdir (Chrome/Edge gibi)

Resource Records: Clientlardan gelen sorguları yanıtlar, DNS veritabanında ki bilgilerdir. Her DNS server resource records'a sahiptir

Query: Clientların  DNS Servera(Recursive) veya DNS Serverın diğer bir DNS servera(Iterative) gönderdiği isim çözümleme istekleridir.

ipconfig /displaydns > kaydedilmiş sorguları gösterir

ipconfig /flushdns > kaydedilmiş sorguları temizler

DHCP

IP'lerin çakışmasını önler
Belli bir süre IP verir
Verilen IP aralığının içinden istenmeyen bir aralık dağıtımdan dışlanabilir buna Exclusion Range denir
Farklı IP istemeyen sürekli aynı IP kullanması gereken clientlara MAC adresiyle rezervasyon yapar

APIPA > 169.254.X.X ile IP alır diğer APIPA alan clientlarla görüşebilir

NAT

Public ve Private networkler arasında çevirim yaparak haberleşmeyi sağlar. (LAN>WAN)

Firewall

nslookup www.sahibinden.com > site ip verir 
gelişmiş firewall'larda *sahibinden.com* ile sub domainlerde engellenir

DNS

!)SAO (Start of Authority): Bulunduğu zone’da yetkili sunucunun kim olduğunu belirtir.
2) NS (Name Server): Domaindeki DNS sunucularını belirtir.
3) A (ya da HOST): Host’ların IP bilgilerini belirtir. Host adlarını IP’lere eşler.
4) PTR (Pointer): A kaydının tersini yapar. IP’leri Host adlarına eşler. Ters görünür.
FQDN’leri IP dizilimine uydurmak için kullanılır.
5) CNAME (ya da ALIAS): A kaydı bulunan bir host için birden fazla kayıt girilebilmesini sağlar.
A kayıtlarına yönlendirme yapar.
6) MX (Mail Exchanger): Domain’deki mail sunucularını belirtir.
Birden fazla mail sunucusu varsa, priority vererek öncelik belirleyebilir.
7) SRV (Service): Domaindeki servisler gibi, DC’leri de belirtir.
Kaydında LDAP ve Kerberos gibi hizmetlerin bilgilerini tutar

1) Primary Zone: Okunabilir ve yazılabilir kayıtlar buradadır.
Birincil zone’dur.
2) Secondary Zone: Sadece okunabilir kayıtları tutar.
Hata anında Primary Zone için yedeklilik sağlar.
3) Stub Zone: En çok aranan kayıtları tutar.
Diğer zone’lara sık başvurulan kayıtlar için yük üstlenir.
Bulunamayan kayıtlar için diğer zone’lara bakılmasını belirtir.

dcdiag > dc ve dns için bağlantı testleri yapar

netsh dhcp show server > ad üzerinde yetkili ip bilgisi verir

PoE Switch: Power Over Ethernet teknolojisi, ethernet kablosu aracılığıyla veriyi ve elektriksel gücü güvenli bir biçimde taşıyan sistemler olarak açıklanabilmektedir.

NVRAM: Startup confingration dosyasını kalıcı olarak tutar
RAM: Running configration dosyasını geçici olarak tutar
Flash bellek: IOS yazılımı ve yedek yapılandırmalar

Switch> (user mode): Burada show komutları çalışır
Switch# (admin mode): Tüm komutlar çalışır
show?: show komutunun parametlerini verir
enable: user moddan admin mode geçirir
configure terminal: yapılandırma komutları için ilk girilmesi gereken komut
reload: switchi restart eder
confiği kaydeder: copy runnig-config startup-config
show clock: tarih saat bilgisini gösterir
clock set 14:50:00 13 December 2023 > tarih bilgisini değiştirir

transport katmanı port bilgiler eklenir
paketleri segmenlere ayırır ve birleştirir
tcp udp burada çalışır

DHCP DORA, DHCP (Dynamic Host Configuration Protocol) sürecinin dört ana adımını temsil eden bir kısaltmadır. Bu adımlar şunlardır:

Discover (Keşfetme): İstemci (client), ağa katıldığında otomatik olarak bir IP adresi almak için DHCP sunucusunu bulmaya çalışır. İstemci, DHCP sunucusunu bulmak için bir "Discover" mesajı gönderir.

Offer (Teklif): DHCP sunucusu, ağa yeni katılan istemciye bir IP adresi teklif eder. Bu teklif, DHCP sunucusunun istemciye belirli bir IP adresini tahsis etmeyi önerdiği aşamadır.

Request (İstek): İstemci, DHCP sunucusunun teklif ettiği IP adresini kabul eder ve bu IP adresini kullanmak istediğini belirten bir "Request" mesajı gönderir.

Acknowledge (Onay): DHCP sunucusu, istemcinin talebini onaylar ve istemciye belirtilen IP adresini kullanma izni veren bir "Acknowledge" mesajı gönderir.

Bu süreç, DHCP'nin dinamik IP adresi tahsis etme ve ağ yapılandırma işlemlerini otomatikleştiren temel adımları içerir. DORA, bu adımların baş harflerinden oluşan bir akronimdir.