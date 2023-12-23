SERVER

Donanım ve yazılımsal olarak vardır
Yüksek erişim ve performans odaklıdır
Rack-Mount,Tower,Blade gibi türleri vardır
Darboğazı en aza indirme temel amaçlıdır
Isı,sıvı ve nem kontrollü ortamlarda kabinetlerde tutulurlar.
Yükseklikleri U ile bahsedilir. 1U 2U gibi 1U = 4.4cm

Rack-Mount

Yatay tipli ve kabinette yatay bulunur.
Genellikle 2U olurlar. 1 ve 4 olanlarda vardır

Tower

Dikey tiplidir kabinetlere uygun değildir.
Rack tipi sunucular kadar verimli ve güvenli değillerdir.

Blade

Birden fazla sunucunun bir şasede görev yaptığı sunucudur
Performas ve depolama odaklıdır
Genelde 10U olurlar

MultiProcessor Servers

İçinde 1'den fazla CPU vardır P harfi ile temsil edilir 4P gibi

2 çeşidi vardır;

AMP (Asymmetric MultiProcessing)

Her görevin, işlemin, uygulamanın kendine özel ayrı CPU'su vardır
Her durumda verimli olmayabilir
CPU çoklamak fayda etmeyebilir
CPU arasında yardımlaşma ve  ortaklaşa çalışma prensibi yoktur


SMP (Symmetric MultiProcessing)

Verilen bir işi birden fazla CPU'da işlendiği için RAM kullanımının 2 metodu vardır

Tightly Coupled
Loosely Coupled


Sunucu RAM'lerde Koruma ve Hata Toleransı

Soft Error
Parity Control
8 bitlik veriye Parity Bilgisi 1 ve 0'dır bunu ram controller ekler
Bitlerin toplamı tek sayı ise 1 çift sayı ise parite bilgisi 0 ekler fakat bit bozulmuşsa burada parite bilgisi ile toplam eşleşmez ve hata verip bitin tekrar gönderilmesini ister

Error Checking and Correcting Memory (ECC)

4 Bite kadar hata algılar ve 1 bitlik hatayı düzeltebilir.
Memory Controller okuma işleminde tekrar sağlama yapar ve veriyi gönderir

Advanced Error Checking and Correcting Memory (AECC)

Memory controller 4 adet hata algılama ve düzeltme devresi vardır
256 bitlik veriyi alır ve 4 e böler
256/4= 64 bit + 8(edc biti) = 72 bit
72 Biti 1 bit olarak RAM lere yollar bunun için sistem de 4 RAM bulunmak zorundadır

Stres testi yaparak RAM hatalarını önden görebiliriz.

Hard Error

RAM Bank: Birden fazla ramin birlikte olduğu halidir.
Bir bankta ki ram bozulursa yedek setin içinde ki ram'e taşır
Performansın düşmesi önlenir, sunucuyu kapatmaya gerek kalmaz

Mirrored Memory

Veri iki banka yazılır
Okuma işlemi sadece bir bankta yapılır
Yedekli çalışır
Primary ve Mirror olarak görevlendirilir 24 saatte bir görev değişimi yapabilir

RAID Memory

Verinin ramde bozulması veya kaybolması dahilinde paritiy bilgisi tekrar yaratılır
Veri yaratıldıktan sonra CPU'ya gönderilir ve veri kaybı tolere edilir.

RAM'lerin dizilimi üreticinin belirttiği şekilde olmalıdır ve üretici yazılımı ile bu teknolojileri aktif etmelisiniz.