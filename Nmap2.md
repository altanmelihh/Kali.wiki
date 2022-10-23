Nmap Nasıl Kullanılır?

Nmap Kali Linux işletim sistemiyle birlikte kurulu olarak gelmektedir. Farklı bir işletim sistemine kurmak isterseniz [bu adresi](http://www.nmap.org/download.html) ziyaret edebilirsiniz.

Nmap'i kullanabilmek için komut satırı arabirimlerine aşina olmanız gerekir. Otomatikleşmiş kurallar sadece temel düzeyde tarama yapmanıza yardım eder. Temel nmap komutu oluştururken “nmap {tarama türü} {opsiyonlar} {hedef}” dizilimi temel alınır.

Nmap’i başlatmak için komut satırına “nmap” komutunu yazmanız yeterlidir.

![image](https://user-images.githubusercontent.com/47897362/197406546-6ed5b65c-cf79-4f68-a97e-e441082ddef9.png)
Nmap kullanımında tüm komutları ve işlevlerini öğrenmek için komut satırına “nmap -help” ve “nmap -h” komutunu yazabilirsiniz.

![image](https://user-images.githubusercontent.com/47897362/197406542-f8d6df9d-923d-4c4f-adac-39a852501956.png)
Nmap Hedef Belirleme:

Nmap taramasında hedefler farklı aralıklarda belirlenebilir. Örneğin:

![image](https://user-images.githubusercontent.com/47897362/197406529-7ae65fab-c37f-4e6b-ab07-44264b23ba7b.png)
Nmap Keşif Çalışması:

Ağ üzerinde bulunan ve o esnada ayakta olan cihazların analizi yapılabilir.

![image](https://user-images.githubusercontent.com/47897362/197406522-c4f06da3-5134-4f74-bb63-f5d2004622ac.png)
Port Tarama Teknikleri:

TCP Connect Scan: Hedef porta bağlanmak için SYN paket gönderir, karşılığında SYN/ACK paketi gelirse ACK paketi göndererek porta bağlanır ve portun açık olduğunu rapor eder, eğer SYN paketine RST cevabı gelirse portun kapalı olduğunu rapor eder. Bu tarama türünde açılan tüm oturumların hedef sistemde logolanmaktadır.

SYN Scan: SYN tarama oturumu tamamen açmaz, SYN paketinin karşılığında SYN/ACK paketi geldiğinde portun açık olduğunu rapor eder ve RST paketi göndererek oturumu kapatır, port kapalı ise hedef RST cevabı gönderir.

UDP Scan: UDP portlarının açık veya kapalı olduğunu analiz eder. UDP paketine gelen cevap “ICMP Port Unreacable” ise portun kapalı olduğu; UDP paketi ise portun açık olduğu anlaşılır.

Port Belirleme ve Keşif Taramaları:

Hangi portların açık olduğu, bu açık portların üzerinde çalışan servisler ve bunlarla ilgili detaylı bilgiler öğrenebilir.

![image](https://user-images.githubusercontent.com/47897362/197406513-0d00dca2-bf9d-4d79-b7b2-a23f20687255.png)

![image](https://user-images.githubusercontent.com/47897362/197406505-6bf43b5d-47fa-4418-8407-f4d068bee7af.png)

Script Motoru:

Nmap içerisinde bulunan scriptler ile testleri de gerçekleştirebiliriz. Nmap içinde yer alan tüm scriptlerle ilgili detaylı bilgiye[ buradan](https://nmap.org/nsedoc/) ulaşabilirsiniz.

![image](https://user-images.githubusercontent.com/47897362/197406494-474730ac-6b27-461f-80bc-6a0a193a346b.png)

Çıktı Ayarlamaları:

Yapılan analizler farklı fortmalarda dışarıya aktarılabilir.
![image](https://user-images.githubusercontent.com/47897362/197406488-ce8b2d01-d1f0-4d87-8232-d016317d5375.png)