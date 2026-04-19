Bu proje, coğrafi olarak birbirinden uzak iki lokasyonun (Network 1 ve Network 2), Serial hatlar üzerinden birbirine bağlanmasını ve RIPv2 dinamik yönlendirme protokolü ile konuşturulmasını kapsayan bir WAN (Geniş Alan Ağı) simülasyonudur.



\-Ağlar arası veri iletimi, statik rotalar yerine RIPv2 protokolü ile otomatize edilmiştir. Bu sayede ağ ölçeklenebilirliği artırılmış ve yönetim kolaylığı sağlanmıştır.





\-Routerlar arası bağlantıda verimlilik adına /30 subnet maskesi (40.0.0.0/30) kullanılarak IP israfı önlenmiştir.



\-Cihaz yapılandırmaları, gerçek hayat senaryolarına uygun olarak Console portu üzerinden harici terminallerle (Laptop2 ve Laptop3) gerçekleştirilmiştir.





\-Standart routerlar üzerine Serial arayüz kartları (HWIC-2T) eklenerek hibrid bir altyapı oluşturulmuştur.



\*Yerel Gateway Yapılandırması:

Router(config)# interface gig3/0

Router(config-if)# ip address 192.168.1.1 255.255.255.0

Router(config-if)# no shutdown





\*Routerlar arasındaki seri hattın ayağa kaldırılması:

Router(config)# interface serial 0/0

Router(config-if)# ip address 40.0.0.2 255.255.255.252

Router(config-if)# no shutdown



\*Tüm ağların birbirini otomatik olarak tanıması için uygulanan komutlar:

Router> enable

Router# configure terminal

Router(config)# router rip

Router(config-router)# version 2

Router(config-router)# network 192.168.1.0  

Router(config-router)# network 40.0.0.0     



