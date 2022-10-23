Hedef Hostları ve Ağları Belirlemek
Hedef hostları belirlemek için Nmap’e hedef ağın IP adresi veya Hostname bilgisi girilmelidir. Bir IP adresinin yerine IP adresi aralığı verilebilir. Ayrıca, Nmap uygulaması CIDR adreslemeyi desteklemektedir. CIDR, ip adresinden veya hostname’den sonra gelen /24, /18 vb. değerlerdir. Bu değerler sonucunda Nmap uygulaması kendi içerisinde bunun işlemlerini yaparak kaç hostun taranması gerektiğini hesaplayıp otomatik olarak tarama işlemini gerçekleştirmektedir. Örneğin, 192.168.10.0/24 IP adresini girdiğimizde 256 tane hostu taramaktadır. Ayrıca hostname adını belirterek tarama aynı şekile gerçekleştirilmektedir. Örneğin, priviasecurity.com/24 diyerek de bir tarama başlatılabilir.

![image](https://user-images.githubusercontent.com/47897362/197406586-162931ce-4a0b-4c72-a5ce-27530f40c307.png)
Nmap Nedir?
Şekil 3.1 – Örnek Host Keşif Sorgusu
Şekil 3.1’de gösterildiği gibi nmap uygulaması üzerinden bir IP aralığı verilmektedir. Bu tarama sonucunda verilen IP aralığında da tarama gerçekleştirilmektedir.

IP Listesi Belirtmek
Bu tür tarama işlemleri genellikle geniş ağ taramalarında gerçekleştirilmektedir. Verilen yüzlerce veya binlerce IP adresini bir dosyaya kaydettikten sonra –iL parametresi kullanılarak tarama işlemleri başlatılabilir.

![image](https://user-images.githubusercontent.com/47897362/197406594-b1421e16-a8f4-4c86-bc1d-6dc86a8253d6.png)
Nmap Nedir?
Şekil 3.1.1 – Nmap Uygulaması ile Liste Taraması Gerçekleştirmek
Şekil 3.1.1’de gösterildiği gibi nmap komutundan sonra –iL parametresi kullanılarak içerisinde IP adresleri bulunan bir dosya belirtilir ve tarama işlemi gerçekleştirilir.

Rastgele Hedef Seçmek

Nmap aracı ile rastgele IP adresilerinin taranması için –iR parametresi kullanılarak yapılmaktadır.

Kapsam Dışı Hedefleri Belirlemek

Genellikle gözden kaçan durumlardan biri olan kapsam dışı hedefleri belirleme işlemleri, riskli işlemleri önlemektedir. Tarama yapılacak ağda, taranması istenmeyen IP adresleri –exclude parametresi ile belirtilir. Birçok IP adresi olduğu durumlarda, IP adresleri bir dosyaya kaydedildikten sonra –excludefile parametresi ile bu işlemler gerçekleştirilmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406617-83b5ee1f-9dab-475d-b1e0-60a2b8045b23.png)
Nmap Nedir?
Şekil 3.1.3 – Exclude Parametresinin Kullanılması
Şekil 3.1.3’de gösterildiği gibi –exclude parametresinden sonra belirtilen IP adresleri tarama dışında tutulmaktadır. Ayrıca taranması istenmeyen IP adresleri birden fazla olduğunda –excludefile parametresi kullanılabilir.

Şekil 3.14’te, taranacak bir ağdaki IP adreslerinin listelenmesi için –sL parametresi kullanılır.

![image](https://user-images.githubusercontent.com/47897362/197406642-1bd16ead-3cc2-47e2-862c-60197df04d8e.png)
Nmap Nedir?
Şekil 3.1.4 – Nmap ile -sL Parametresinin Kullanılması
Eğer birbirinden farklı hedeflerin IP adresleri veya hostnameleri taranmak istenirse IP adresleri arasında boşluk bırakılarak tarama işlemi gerçekleştirilebilir. Şekil 3.1.5’de gösterilmiştir.

![image](https://user-images.githubusercontent.com/47897362/197406652-2b2ad064-a621-4b8e-9ef6-0bda90170a19.png)
Nmap Nedir?
Şekil 3.1.5 – Nmap ile Farklı Hedeflerin Bir Anda Taranması
Hedef Kuruluşun IP Adresinin Bulunması
Genellikle bir taramadan önce ana domain bilgisi verilmektedir. Verilen domain adresinin IP bilgileri üzerinden tarama işlemleri gerçekleştirilebilir.

DNS Bilgilerinin Elde Edilmesi
DNS’in birincil amacı, domain adlarını IP adreslerine çözümlemektir. Bu nedenle DNS bilgilerini araştırılması gerekmektedir. Şekil 3.2.1’de gösterilmiştir.

![image](https://user-images.githubusercontent.com/47897362/197406659-020629e1-ad4a-4e4c-886c-45965ed87ee2.png)
Nmap Nedir?
Şekil 3.2.1 – DNS Kayıt Türlerinin Sorgulanması
Şekil 3.2.1’de gösterildiği gibi linux ortamında DNS kayıt türlerinin öğrenilmesi için host yardımcı uygulaması kullanılarak nameserver’lar hakkında bilgi elde edilmektedir. Ayrıca zone transferi ile ilgili işlemler Şekil 3.2.2’de gösterilmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406669-115c553d-b95a-455f-8e66-6bff06dcfc08.png)
Nmap Nedir?
Şekil 3.2.2 – Zone Transfer İşleminin Kontrolü
Şekil 3.2.2 ‘de gösterildiği gibi zone transfer işleminin başarılı veya hatalı olduğu gösterilmektedir. Bir domainin IP adresi var olan kapsam içerisinde var mı yok mu gibi işlemleri öğrenmek için DNS çözümlemesi, traceroute ve ilgili IP adres kayıtları için whois kullanılmaktadır.

![image](https://user-images.githubusercontent.com/47897362/197406679-4d9e35be-70d7-43a0-ab17-0e86b39c729c.png)
Nmap Nedir?
Şekil 3.2.3 – Nmap ile Traceroute Kullanımı
Şekil 3.2.3’te gösterildiği gibi hedef domaine yönelik tarama gerçekleştirildiğinde –tracetoute parametresi kullanılarak hedef IP adresine kadarki ara IP adresileri gösterilecektir. Ayrıca bir IP adresini kullanarak bilgi toplama işlemi Şekil 3.2.4’te de gösterilmektedir.

Nmap Nedir?
Şekil 3.2.4 – Hedef Hakkında Bilgi Toplama
Şekil 3.2.4’te gösterildiği gibi whois ile hedef IP adresi hakkında bilgiler getirmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406681-116cae92-80ab-493d-9c94-b4ef63de18b6.png)
DNS Çözümlemesi
Host keşiflerinde DNS çözümlemesi işleminin kullanılması büyük önem taşımaktadır. Nmap, host keşif problarına yanıt veren her IP adresi için DNS çözümlemesi gerçekleştirmektedir. DNS çözümlemesini kontrol etme işleminde 4 parametre kullanılmaktadır. Bu parametreler aşağıdaki gibidir:

(-n) Parametresi: Nmap uygulamasının bulduğu IP adreslerine yönelik Reverse DNS çözümlemesi yapmamasını sağlamaktadır. Bu parameter genellikle tarama süresini azaltmaktadır.

(-R) Parametresi: Nmap uygulamasının elde ettiği bütün IP adreslerine yönelik Reverse DNS çözümlemesi yapmasını sağlamaktadır. Varsayılan olarak Reverse DNS çözümlemesi yalnızca açık hostlara karşı gerçekleştirilmektedir.

(–system-dns) Parametresi: Nmap uygulaması, varsayılan olarak makinemizde yapılandırılmış name server’lara sorgu gönderip yanıtları dinleyerek IP adreslerini çözümlemektedir. Performansı arttırmak için birçok istek parallel olarak yapılmaktadır. Bunun yerine ise bu parameter kullanılmaktadır. –system-dns parametresi IPv6 için kullanılmaktadır.

(–dns-server) Parametresi: Nmap uygulaması, varsayılan olarak DNS sunucuları resolv.conf(Unix) dosyasından veya registry(Win32)’den belirtmektedir. Birden çok DNS sunucusu kullanıldığında daha hızlıdır. İstekler internetteki özyinelemeli DNS sunucusundan hemen hemen ayrılabileceği için gizliliği de arttırabilmektedir.

Şekil 3.3’te DNS çözümlemesine yönelik uygulanmıştır.

![image](https://user-images.githubusercontent.com/47897362/197406689-c5175d2d-6d90-4290-9656-7e54915483ee.png)
Nmap Nedir?
Şekil 3.3 – Nmap ile –system-dns Parametresinin Kullanılması
Şekil 3.3’te gösterildiği gibi DNS çözümleme işlemi gerçekleştirilmiştir. Yukarıda belirtilen parametreler kullanılarak sonuçlar elde edilmiştir.

Host Keşif Kontrolleri
Host keşif kontrollerinde kullanılan parametreler sonucunda, hedeflerin açık/kapalı olma durumu tespit edilebilir. Makinelere gönderilen probların yanıtlarının kontrol edilmesi gerekmektedir.

Liste Taraması (-sL)
Hedef IP adreslerinin kontrolünü sağlamak amacıyla kullanılır. Hedef makinelere herhangi bir paket gönderilmeden belirtilen ağ üzerindeki hostların listelenmesini sağlayan bir host keşif şeklidir.

![image](https://user-images.githubusercontent.com/47897362/197406704-8f00e1bd-7165-493a-a9f6-993dddc7a5ca.png)
Nmap Nedir?
Şekil 3.4.1 – Nmap ile Liste Taramasının Gerçekleştirilmesi
Şekil 3.4.1’de gösterildiği gibi –sL parametresi ile liste taraması gerçekleştirilmektedir. Ayrıca –Pn parametresi kullanılarak ping tarama yapıp taramadaki işlevselliğin devam etmesi sağlanılacaktır.

Bir ön liste taraması, hangi hedeflerin tarandığını doğrulamaya yardımcı olmaktadır. Gelişmiş bir liste taramasının nedenlerinden biri gizliliktir. Bazı durumlar IDS sistemlerin tetiklenmesine neden olmaktadır. Liste taraması bu tür tetiklenmelere sebep vermeden hangi makinelerin hedef makine olacağı konusunda bilgi sağlamaktadır. Hedeflerin Reverse DNS çözümleme isteklerini fark etmeleri durumunda –dns-server parametresini kullanarak isimsiz özyinelemeli DNS sunucuları arasında geçiş yapılabilmektedir.

Port Taramasını Devre Dışı Bırakmak (-sn)
Nmap, bir ağ üzerinde aktif hostların hızlı bir şekilde tespit edilmesi için –sn parametresini kullanır. Tespit edilen hostların IP adresleri belirtilmektedir. Bu işleme “ping scan” denir. Port taraması gerçekleştirmeden Nmap uygulamasının içerisindeki scriptlerden ve traceroute problarından faydalanılmaktadır. Ping Scan, liste taramasına göre daha aktif bir tarama türüdür. Bu tarama türü ile hedeflerin IP adresleri ve hostname bilgileri elde edilir. Şekil 3.4.2’de Nmap ile ping taraması gösterilmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406745-dcb512a2-0e63-46b4-bfc7-75c9aaed6595.png)
Nmap Nedir?
Şekil 3.4.2 – Nmap Uygulaması ile Ping Scan İşlemi
Şekil 3.4.2’de –sn parametresi kullanılarak ping taraması gerçekleştirilmiştir. Ekran görüntüsünde görüldüğü gibi port taraması yapılmamıştır.

Ping Devre Dışı Bırakmak (-Pn)
Nmap uygulaması ile pingsiz tarama gerçekleştirilmesi, host keşfinin yapılmasının istenmemesi anlamına gelmektedir. Bir ağdaki bütün makineleri sırasıyla diğer işlemlere tabi tutulmaktadır. Host keşfi atlanılmaktadır. Bir ağda verilen IP adresleri üzeride host keşfi yapıldığında pingsiz taramaya göre zaman kaybı meydana gelecektir. Ayrıca nmap ile –Pn parametresi kullanıldığında pingsiz tarama işlemleri gerçekleştirilmektedir. Şekil 3.4.4’te gösterilmiştir.

Bazı Parametreler
(–disable-arp-ping) Parametresi: Genellikle host keşfinde ARP paketleri gönderilip alınan yanıtlar doğrultusunda hostun aktif olup olmadığı tespit edilmektedir. Bu seçenek, bir yönlendiricinin bütün ARP isteklerine özel olarak yanıt verdiği ve hedefin ARP taraması yapılıyormuş gibi görünmesini sağlayan ağlarda kullanılmaktadır. Varsayılan ARP taramasını devre dışı bırakmaktadır. Şekil 3.4.4’te gösterilmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406778-e61b7871-7207-46c8-978c-4b0b4a5a5ca6.png)
Nmap Nedir?
Şekil 3.4.4 – Nmap ile ARP ve ND Ping Taramasını Pasif Tutarak Tarama
(–resolve-all) Parametresi: Bir hostname hedefi birden fazla adrese çözümlenirse, hepsi taranmaktadır. Varsayılan olan, yalnızca ilk çözülen adresi taramaktır.

(–traceroute) Parametresi: Hedefe ulaşması en uygun portu ve protokolü belirlemek için tarama sonuçlarından gelen bilgileri kullanarak tarama sonrasında gerçekleştirilmektedir. Bağlantı taramaları (-sT) ve boşta taramalar (-sl) dışındaki bütün tarama türleriyle çalışmaktadır. Traceroute, ICMP zamanını aşmak için tarayıcı ve hedef host arasındaki ara atlama noktalarından aşılmış mesajları almak için düşük TTL (yaşam süresi) sürüme sahip paketler göndererek çalışmaktadır. Standart traceroute uygulamaları 1 TTL ile başlayıp hedef hosta ulaşana kadar arttırmaktadır. Bu TTL işlemleri, Nmap uygulaması üzerinde geriye doğru yapıldığında sürecin hızlandırılması için akıllı önbellek algoritması kullanılmıştır.

Host Keşif Teknikleri
Genellikle bir ğ üzerinde bulunan makinelerin aktif olup olmadığını tespit edilmek açacıyla makinelere ICMP echo isteği gönderilmektedir. Daha sonra yapılan istek sonucunda bir yanıt alınmaktadır. Alınan yanıt sonucunda makinenin aktif veya pasif olduğu tespit edilmektedir. Güvenlik duvarları bu istekleri nadiren engellemektedir. Bundan dolayı host keşif çalışmaları için kullanılan bir tekniktir. Şekil 3.5’de –sn –PE parametreleri ICMP ping taramasını belirtmektedir. –R parametresi ise tüm makinelere yönelik reverse DNS çözümlemesi yapmasını istemektedir.

![image](https://user-images.githubusercontent.com/47897362/197406807-f0bc3873-e1a1-4ea4-b4e7-7861b8006171.png)
Nmap Nedir?
Şekil 3.5 – Nmap Host Keşif Teknikleri
TCP SYN Ping
-PS parametresi kullanılarak, SYN bayraklı boş bir TCP paketi gönderilmektedir. Varsayılan olarak 80. port hedef alınmaktadır. Bu bayrak uzak bir sistem ile bağlantı kurulmak istendiğini göstermektedir. Port açık olursa SYN/ACK paketiyle yanıt verilecektir. Üç el sıkışma tamamlayıp bir ACK paketi yerine RST paketini göndererek bağlantıyı düşürecektir. Alınan RST ve SYN/ACK yanıtları makinenin açık olduğunu belirtmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406847-bc7bec16-e684-4d85-a15c-bece5e064698.png)
Nmap Nedir?
Şekil 3.5.1 – TCP SYN probu ile host keşfi
TCP ACK Ping
-PA parametresi kullanılarak gerçekleştirilen bir host keşif tekniğidir. SYN ping’e benzemektedir. Tek fark bayrakların değişik olmasıdır. Hedef sisteme ACK bayraklı TCP paketi gönderilir. Eğer hedef sistem açıksa RST paketi ile yanıt verir. 80. port hedef alınarak yapılmaktadır. –PS parametresi ile yapılan taramalar engellendiğinde kullanılmaktadır.

![image](https://user-images.githubusercontent.com/47897362/197406852-37c491e7-bf3f-4aaf-b4db-54652ee9ec0c.png)


Şekil 3.5.2 – Nmap ile TCP ACK Ping tekniğinin kullanımı
UDP Ping
UDP paketleri kullanılarak sistemlerin aktif olup olmadığı tespit edilir. –PU parametresi kullanılarak gerçekleştirilmektedir. –PS ve –PA parametreleri ile aynı formattadır. Varsayılan olak 40. Ve 125. Portlar kullanılmaktadır. Genellikle gönderilen paketler boştur. Fakat 53. Ve 161. Portlar genel bağlantı noktaları olduğu için özel payload gönderilmektedir. –data-length parametresi, tüm portlar için ratsgele payload göndermektedir. Bu tarama türünün en önemli avantajı güvenlik duvarını atlatması ve TCP portlarını tarayan filtreleri olmasıdır.

ICMP Ping Türleri
Nmap, host keşiflerinde ICMP paketlerini kullanır. Hedef hostlara ICMP type 8 (Echo isteği) gönderip ICMP type 0(Echo yanıtı) beklemektedir. Fakat birçok güvenlik duvarı bu isteği engellemektedir. -PE parametresi kullanılarak ICMP echo isteği gerçekleştirilir. Bu işlem ICMP ping sorgusu olarak bilinmektedir. Ayrıca açık hostların keşfi zaman damgası ve adres damgası üzerinden de tespit edilebilmektedir. Bu işlemler –PP ve –PM parametreleri kullanılarak gerçekleştirilir.

![image](https://user-images.githubusercontent.com/47897362/197406869-d3a4de3f-afca-41e0-8a6a-da7a97958204.png)
Nmap Nedir?
Şekil 3.5.4 – ICMP Ping Türleri ile Tarama Gerçekleştirilmesi
IP Protocol Ping
IP paketlerinin içerisindeki IP başlığında belirtilen protokol numarası ile yapılan bir tarama türüdür. Herhangi bir protokol belirtilmediği zaman ICMP, IGMP, IP-inIP protokolleri için birden fazla IP paketi gönderilmektedir. Bu yöntemde kullanılan prob ile aynı protokolü kullanan yanıtlar üzerinde veya hedef hosta yönelik erişilemediğini belirten ICMP paketlerine bakılarak bir makinenin çalışıp çalışılmadığı tespit edilmektedir.

ARP Ping
En yaygın kullanılan taramalardan biridir. Bu tarama işlemi –PR parametresi kullanılarak gerçekleştirilir. Bu tarama ham bir IP paketi gönderilerek gerçekleştirilmektedir. Böylece hedef IP adresine karşılık gelen makinenin fiziksel adresi tespit edilir.

![image](https://user-images.githubusercontent.com/47897362/197406878-418b7741-8122-4801-8c07-45cb3e55ae1d.png)
Nmap Nedir?
Şekil 3.5.6 – Çevrimdışı hedefe yönelik IP Pİng Taraması ve ARP Ping Taraması
Şekil 3.5.6’da gösterildiği gibi tarama örnekleri gerçekleştirilmiştir. Bu tarama örneğinin ilkinde –send-ip parametresi kullanılmasıyla, yerel ağ olmasına rağmen IP seviyesinde paketler gönderilmektedir. İlk örnek 3.09 saniye sürmüştür. Yalnızca bir hedefe yönelik yapılan bir tarama olduğu için taramanın sonuçlanması kısa sürmüştür. Fakat kurumsal bir yerel ağdaki makine sayısının fazlalığı bu süreyi arttırmaktadır. İşletim sistemi hosttan vazgeçmediği için bir saniye arayla üç ARP isteği göndermektedir. İkinci örnekte ise ARP taraması 0.47 saniyede gerçekleştirilmiştir. Ağ yöneticileri normal şartlarda ping paketlerini engellemektedir. Fakat ARP istekleri veya yanıtları genellikle engellenmemektedir. Ayrıca bu taramalar gerçekleştirildiğinde –spoof-mac parametresini kullanılarak tarama yapan makinenin MAC adresi gizlenebilmektedir.

SCTP INIT Ping
Bu tarama türü –PY kullanılarak gerçekleştirilmektedir. Bu parametre kullanılarak içerisinde INIT öbeği bulunan bit SCTP paketi gönderilmektedir. Varsayılan olarak 80. portu hedef almaktadır. Örnek olarak “–PY22,80” gibi bir parametre ile 22. ve 80. portlar ile bağlantı kurulacaktır. Portlar açık ise INIT-ACK yanıtı dönmektedir. Nmap, bu yanıta işlevsel bir SCTP paketi göndermek yerine ABORT yanıtını vererek bağlantıyı bitirmektedir. Böylece bu iki yanıt ile hedef makine üzerindeki portların açık olduğu tespit edilmektedir.

Host Keşif Stratejileri
Nmap aracı, host keşiflerini daha iyi şekilde tespitinin sağlanması için belirli parametreleri kullanmaktadır. Bu parametreler host keşiflerinde kullanıcının yapmak istediği tarama türlerine göre kullanılmaktadır. Bu parametreler aşağıda belirtilmiştir.

(-v/–verbose) Parametresi

Nmap aracında bulunan bu parametre, tarama sonucunda gelen çıktının ayrıntılı bir şekilde gelmesini sağlamaktadır. Bu doğrultuda host hakkında ek bilgiler verilmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406898-9afae02b-ac89-461f-a73a-09105f2b6360.png)
Nmap Nedir?
Şekil 3.6.1 – Verbose Parametresinin Kullanımı
(–source-port <port no>) Parametresi

Firewall yöneticileri, DNS ve FTP portlarını açık tutmak için firewall üzerinden özel kurallar oluşturmaktadır. Fakat firewall bypass işlemlerinden biri de source port manipülasyon işlemidir.

(–data-length <length>) Parametresi

Bu parametre ile her pakete rastgele olarak veri eklenmektedir. Ayrıca TCP, UDP ve ICMP gibi tarama türleriyle birlikte kullanılabilmektedir. Birçok IDS sistemini atlatmak için kullanılan yöntemlerden biridir. Örneğin, data değeri 56 olan bir echo istek paketine rastgele olarak 32 değeri atanırsa, IDS sistemi paketin bir Windows işletim sistemine sahip bir makineden geldiğini işaretler. Fakat gelen istek paketindeki gerçek data değerinin 56 olması isteğin bir Linux işletim sistemine sahip makineden geldiğini gösterebilir.

![image](https://user-images.githubusercontent.com/47897362/197406910-d9ea9fc0-6892-49ba-ac57-effc4319734a.png)
Nmap Nedir?
Şekil 3.6.3 – (–data-length) Parametresinin Kullanımı
(–ttl <value>) Parametresi

Giden TTL değerinin ayarlanması, IPv4 düzeyindeki ping taramalarında kullanılmaktadır. Yapılan taramanın yerel ağ sınırları içerisinde yapılmasını sağlamayı hedeflemektedir. Giden –ttl değeri azaltılarak, herhangi bir döngü ile karşılaşıldığında yönlendirici CPU’sunun işlem yükünün azaltılması hedeflenmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406918-74fc31dc-9e4d-4ca3-89d2-25e31ef74f09.png)
Nmap Nedir?
Şekil 3.6.4 – TTL Parametresinin Kullanımı
Hazır Zamanlama Parametreleri
Ping taramasını hızlandırıp sonuçların alınmasına yönelik yapılmış bir parametre düzenlemesidir. –T parametresi ile kullanılır. Hazır zamanlama şablonları, paranoid(0), sneaky(1), polite(2), normal(3), aggressive(4) ve insane(5) olarak 6 tanedir.

![image](https://user-images.githubusercontent.com/47897362/197406925-0095229d-c317-4347-b60d-5331c089d458.png)
Nmap Nedir?
Şekil 3.6.5 – Zamanlama Parametresinin Kullanılması
(–max/min-parallelism <value>) Parametreleri

Yapılan taramalarda taranacak makinelerin paralel bir şekilde taramasını sağlamak için düzenlenmiş bir parametredir. Parametreyi kullanarak <value> değeri olarak makine sayısı belirtilmektedir.

(–min/max/initial-rtt-timeout <time>) Parametreleri

Bu parametreler, Nmap aracının yaptığı istek sonucunda gelecek yanıt paketinin ne kadar bekleyeceğini kontrol etmektedir.

Çıktı Parametreleri
-oA, -oN, -oG, -oX vb. parametrelerden oluşur. Örneğin, -oX parametresinin kullanılması ile Nmap çıktıları XML formatında oluşturulur.

(–randomize-hosts) Parametresi

Ağda bir tarama yapılırken, –randomize-hosts parametresinin kullanılması taramayı belirginsizleştirir. Bu yöntem IDS ve IPS sistemlerinden kaçınmak için kullanılır. Nmap, varsayılan olarak bir ağdaki makineleri ardışık olarak tarar. Bazı IDS ve IPS sistemleri ise, yapılan taramayı tespit edip engelleyebilir.

(–reason) Parametresi

Varsayılan taramalar sonucunda gelen çıktıda hedef portun çalışır durumda olup olmadığını göstermektedir. Bu parametre ile nmap taramasında hedef makinesinin hangi keşif testlerine yanıt verdiğini açıklamaktadır. Nmap çalışma sırasında yanıt paketi olarak bir ICMP echo paketi yanıtı rapor edilebilir. Fakat ikinci bir tarama sonucunda önce bir RST paketi alınabilir ve Nmap aracının bunu bildirmesine neden olabilir. Bundan dolayı detaylı olarak hedef makinenin ne tür yanıtlar verip vermediğini görebilmek için bu parametrenin kullanılması fayda sağlamaktadır.

![image](https://user-images.githubusercontent.com/47897362/197406941-083a81b1-ee0a-4ac8-b0d2-60197cf7ad93.png)
Nmap Nedir?
Şekil 3.6.10 – Reason Parametresinin Kullanılması
(–packet-trace) Parametresi

Nmap, –packet-trace parametresini kullanarak tarama süresince neler yapıldığını detaylı olarak gösterir. –packet-trace parametresi, Sıra numaraları, TTL değerleri ve TCP bayrakları gibi ayrıntılar dâhil olmak üzere, alınan ve gönderilen her paketin gösterilmesini sağlar.

(-D <decoy1, decoy2,,,) Parametresi

Decoy olarak tanımlanan IP adresleri, saldırgan IP adresini gizlemek için kullanılan sahte IP adresleri olarak tanımlanabilir. Resim 3.6.12’deki saldırgan IP adresi, 192.168.16.163’tür. Fakat, -D parametresi ile verilen 192.168.16.138, 192.168.16.2 gibi sahte IP adresleri kullanılarak saldırgan IP ile tarama yapılmıştır. Böylelikle ağı izleyen yetkililerin saldırganı tespit etmesi zorlaşır.


![image](https://user-images.githubusercontent.com/47897362/197406950-ec37267c-fdb9-4773-af79-fd1a08fe7dd7.png)Nmap Nedir?
Şekil 3.6.12 – Decoy Parametresinin Kullanıması
(-6) Parametresi

Taramalarda ipv4 adresi yerine ipv6 kullanmayı sağlar.

(-S <source IP address>, -e <sending device name>) Parametreleri

Kaynak IP adresini ve gönderen cihazın adını belirterek yapılan tarama türleridir.

Ping Parametrelerini Seçmek ve Birleştirmek
Hedefi daha etkili bir şekilde tarama için parametrelerin tümünü bilmekten daha fazlası gerekebilir. Bu parametreleri bir arada belirterek ve birleştirerek başarı oranları farklılık göstermektedir. Bu farklılık Şekil 3.7’de gösterilmektedir.

![image](https://user-images.githubusercontent.com/47897362/197406960-a5c14b28-4d09-4506-8d01-55d66e70451b.png)

![image](https://user-images.githubusercontent.com/47897362/197406969-5a90369d-f52c-4852-82b4-1af71ba457db.png)
Şekil 3.7.a – Taramada Kullanılacak Olan Probların Başarı Yüzdeleri
Nmap Nedir?
Şekil 3.7.b – Taramada Kullanılacak Birleştirilmiş Problar ve Başarı Yüzdeleri

[
](https://www.priviasecurity.com/nmap-nedir-part-1-3/)