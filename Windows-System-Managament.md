## Windows System Managament

# Windows Özellikleri

# Continuum > Windows mobile işletim sistemi olan telefonlara windowsu bağlamaya yarar
# Cortana > Windows sesli asistan
# Hardware Device Encyripton > Şifreleme yapar donanım tabanlı
# Edge > Web Browser
# Microsoft Account > Mail hesabıyla işletim sistemini eşler farklı cihazlarda senkron olur
# Mobile device managament > Grup Policy mobil cihazlara uygular
# Virtual Desktop > İstenilen heryerden masaüstü erişimi sağlar
# Windows Hello > PC yi biyometrik güvenlikle açar
# Assign Access > Kiosk Bilgisayar özelliği verir
# Bitlocker & EFS > Disk ve flash bellekleri şifreler
# Business Store > MS store
# Current Branch for Business > Stabil güncellemeleri alır 
# Domain Join & G.P. Managament > Domaine katılma özelliği
# Enterprise Mode IE > IE uyumluluk modu eşler
# Hyper-V > VM
# Azure Domain Join > MS bulut domain ortamı
# RDP > Uzak masaüstü
# Windows Update for Business > Windows Update yönetimi 
# AppLocker > Belli uygumaları kilitler
# BranchCache > Bir download'ın diğer pc lere dağıtılmasını sağlar
# Credential Guard > Hyper-V ile çalışır sanal katmanda credantial şifrelerini orada tutar 
# Device Guard > Hyper-V ile çalışır sanal katmanda credantial şifrelerini orada tutar 
# DirectAccess > VPN özelliği katar
# Start Screen Control > Başlat menüsünü düzenler
# Windows To Go > Windows'u USB den çalışmasını sağlar
# Long Term Servicing Branch > İşletim sistemi stabilizasyon sağlar, sade işletim sistemidir. Her güncellemeyi almaz

# dxdiag ile makine sanal mı fiziksel mi görebilirsin

işletim sistemini bitlocker ile kilitlersen insert a usb diyerek sadece usb takıldığında işletim sistemi çalışır usb olmazsada recovery key ile çalışır

Get-FileHash "dosyanın pathi" > ilgili dosyanın hash kodunu verir
Get-FileHash "dosyanın pathi" -Algorithm MD5/SHA1 > diyerek ilgili formatta ki hash kodunu verir