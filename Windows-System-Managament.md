# Windows System Managament

Windows Özellikleri

Continuum > Windows mobile işletim sistemi olan telefonlara windowsu bağlamaya yarar
Cortana > Windows sesli asistan
Hardware Device Encyripton > Şifreleme yapar donanım tabanlı
Edge > Web Browser
Microsoft Account > Mail hesabıyla işletim sistemini eşler farklı cihazlarda senkron olur
Mobile device managament > Grup Policy mobil cihazlara uygular
Virtual Desktop > İstenilen heryerden masaüstü erişimi sağlar
Windows Hello > PC yi biyometrik güvenlikle açar
Assign Access > Kiosk Bilgisayar özelliği verir
Bitlocker & EFS > Disk ve flash bellekleri şifreler
Business Store > MS store
Current Branch for Business > Stabil güncellemeleri alır 
Domain Join & G.P. Managament > Domaine katılma özelliği
Enterprise Mode IE > IE uyumluluk modu eşler
Hyper-V > VM
Azure Domain Join > MS bulut domain ortamı
RDP > Uzak masaüstü
Windows Update for Business > Windows Update yönetimi 
AppLocker > Belli uygumaları kilitler
BranchCache > Bir download'ın diğer pc lere dağıtılmasını sağlar
Credential Guard > Hyper-V ile çalışır sanal katmanda credantial şifrelerini orada tutar 
Device Guard > Hyper-V ile çalışır sanal katmanda credantial şifrelerini orada tutar 
DirectAccess > VPN özelliği katar
Start Screen Control > Başlat menüsünü düzenler
Windows To Go > Windows'u USB den çalışmasını sağlar
Long Term Servicing Branch > İşletim sistemi stabilizasyon sağlar, sade işletim sistemidir. Her güncellemeyi almaz

dxdiag ile makine sanal mı fiziksel mi görebilirsin

işletim sistemini bitlocker ile kilitlersen insert a usb diyerek sadece usb takıldığında işletim sistemi çalışır usb olmazsada recovery key ile çalışır

Get-FileHash "dosyanın pathi" > ilgili dosyanın hash kodunu verir
Get-FileHash "dosyanın pathi" -Algorithm MD5/SHA1 > diyerek ilgili formatta ki hash kodunu verir

chkdsk :c /r /f /v
sfc /scannow > windows sistem dosyalarını onarır
DISM /Online /Cleanup-Image /CheckHealth > dosya bütünlüğü sağlar
DISM /Online /Cleanup-Image /ScanHealth > gelişmiş tarama
DISM /Online /Cleanup-Image /RestoreHealth > onarım yapar
bcdedit > bootmanager bilgilerini getirir
bcdedit /set path > devamında path yazarak windowsu ilgili path üzerinden başlatır

server'da max bağlantı sayısı 2 client'tır lisans alınarak bu sayı arttırılabilir

admin yetkisi verdiğin user otomatik rpd yetkisi tanımlanır

mstsc > rdp komutu

ipconfig /flushdns > dns cache siler

ipconfig /displaydns > dns cache bilgilerini getirir

nslookup google.com > ip adresini verir

NetBIOS: PC'lerin local netwrokte birbirlerini tanımasını sağlar, isimle cihazların birbirini tanımasını sağlar. 445 portu ile haberleişir (SMB)

WINS: NetBIOS isimlerini ve IP adreslerini saklar TCP/IP protokolünü kullanır.

nbtstat -n > kayıtlı netbios bilgilerini getirir

net view > file servisi açık olan hedef bilgisi paylaşır

iis http > 80 https > 443 portunu kullanır

netstat -ano > açık portların bilgisini verir
netstat -anob > açık portu hangi servisin kullandığını verir

iisreset> iis reset komutu

ipconfig /flushdns > browser cache siler (browser kapalıken çalıştır)

.com / .net gibi uzantıların çalışması için dns > forward lookup zone > new zone oluşturup ilgili zone içinde A kaydı oluştur

wsus server

Microsoft ürünleri ile çalışan makinelere, en son driver güncellemelerinin kontrollü bir biçimde yüklenmesini sağlayan ücretsiz bir servistir. 
WSUS güncellemeleri kaydetmek için, kendi üzerinde boş bir disk alanına ihtiyaç duyar. Bunun için en az 10GB ve üzeri bi alan yeterli olacaktır. 

ipconfig /release > mevcut ip adresini bırakır
ipconfig /renew > yeni ip adresi alır

switchlerin her bacağı collosion domain yani çarpışma alanıdır eş zamanlı veri aktarımlarının birbiriyle çarpışmasıdır

cross kablolar aynı tür cihazlar arasında kullanılırken farklı cihazlar düz kablo ile bağlanır

utp kablo 100m den fazla iletim yapamaz araya switch konularak menzil arttırılır

mac adresi hardware address ve physical address olarak ta tanımlanır.

ip > paketleri medya bağımsız taşır, bağlantı temelli değildir, kaybolan paketleri telafi edemez

dns bilgileri önce cache bellekten sonra dns serverdan bilgi çeker

subnet işlemi ile network trafiği azaltılır ve yönetim kolaylığı sağlar

her subnette bir network id bir broadcast ip adresi ayrılır

show cdp neighbors > komutu switche hangi cihazların bağlı olduğunu gösterir

komutları iptal ederken no komutu gelir örn "no cpd run"

cdp: cisco discovery protocol / lldp: networkte ki diğer cihazlara kendini tanıtır

arp lan'da ip'si bilinen cihazın mac adresini tutar

arp -a > arp tablosunu verir

broadcast trafiği vlan ve subnet ayırarak önlenir

default gateway bir network ün çıkış kapısıdır diğer ağlara ulaşmayı sağlar ve arp protokolü kullanır

Simetrik (veya şifreleme) algoritmaları ve asimetrik (veya açık anahtarlı) algoritmaları, kriptografi dünyasında kullanılan iki temel şifreleme türünü temsil eder.

Simetrik Algoritmalar:

Simetrik algoritmalar, aynı anahtarın hem şifreleme hem de şifre çözme işlemlerinde kullanıldığı şifreleme yöntemleridir.
İki tarafın, iletişim kurmak için aynı gizli anahtarı paylaşması gerekir. Bu anahtar, mesajın şifrelenmesi ve şifresinin çözülmesi için kullanılır.
Örnek olarak, DES (Data Encryption Standard), AES (Advanced Encryption Standard) gibi algoritmalar simetrik şifreleme örnekleridir.
Asimetrik Algoritmalar:

Asimetrik algoritmalar ise iki farklı anahtar kullanır: genel anahtar (public key) ve özel anahtar (private key).
Genel anahtar, herkes tarafından bilinebilir ve mesajın şifrelenmesinde kullanılır. Ancak, şifreyi çözmek için özel anahtara ihtiyaç vardır, ve bu özel anahtar sadece alıcının bilgisinde saklanır.
Bu tür algoritmalar, güvenli anahtar değişimi ve dijital imza gibi uygulamalarda kullanılır. RSA (Rivest-Shamir-Adleman) ve ECC (Elliptic Curve Cryptography) bu tür algoritmaların örneklerindendir.
Farklar:

Simetrik algoritmalar daha hızlıdır ancak anahtar paylaşımı zorlu bir konudur. İki tarafın aynı anahtarı güvenli bir şekilde paylaşması gereklidir.
Asimetrik algoritmalar, anahtar yönetimi konusunda daha esnek bir çözüm sunar. Ancak, simetrik algoritmalar kadar hızlı olmayabilirler.
Birçok güvenlik protokolü, simetrik ve asimetrik algoritmaları bir arada kullanarak hem hız hem de güvenlik avantajlarından yararlanmaya çalışır.

show interfaces > komutu mevcut interface'leri gösterir
show arp

her vlan bir broadcast domaindir ve bir subnettir vlanlar ağda esneklik ve güvenlik oluşturur vlanlar ağları ayırarak broadcast trafiğini de azaltır

file serverda hangi dosya hangi kullanıcıda açık olduğunu görmek için; computer management > shared folder > open files

VLAN (Virtual LAN) yapılandırması sırasında, bazı portlar "tagged", bazıları "untagged" ve bazıları da "trunk" olarak etiketlenir. Bu etiketlemelerin yerel networklerin erişimlerini kontrol ederek bir paketin hangi VLAN’a ait olduğunu anlamlandırmak için kullanılır.

Tagged portlar, VLAN etiketi taşıyan trafik için kullanılır. Bu portlar VLAN'lar arasında trafik akışını sağlar ve bu nedenle VLAN üyeliğini belirler.

Untagged portlar, VLAN etiketi taşımayan trafik için kullanılır. Bu portlar genellikle access olarak adlandırılır ve sadece bir VLAN üyesi olabilir.

Trunk portlar, tagged ve untagged trafik için kullanılır. Bu portlar birden fazla VLAN üyesi olabilir ve VLAN'lar arasında trafik akışını sağlar. Trunk portlar VLAN tagging kullanarak da trafikleri ayrıştırır.

Bu terimler VLAN yapılandırması sırasında portların hangi VLAN'lar için kullanılacağını belirlemek için kullanılır.