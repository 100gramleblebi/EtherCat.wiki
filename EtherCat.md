***
Mustafa Furkan ÖZKAN | <m.furkanozkan06@gmail.com> | 26.03.2019
***
# EtherCat 
Bu dokümanda EtherCat protokolü hakkında bilgiler yer almaktadır. Şirket bünyesinde yeni bir proje için kullanılması planlanan EtherCat protokolünün avantajları, dezavantajları, kritik unsurları ve piyasadaki firmaların çözümlerine dair bilgilere yer verilmiştir. 
## EtherCat Protokolü Nedir?
EtherCat protokolü çok yüksek performanslı, gerçek zamanlı çalışabilen ve genellikle çok sayıda sürücünün senkronize edilmesi gereken hareket uygulamalarında kullanılan ethernet tabanlı iletişim protokolüdür. Bir adet master ve uygulamanın genişliğine göre bir veya birden fazla slave cihaz ile birlikte çalışabilir. Ethernet özelliği olan herhangi bir PC donanımı master cihaz olarak kullanılabilmektedir. Slave cihaz olarakta çeşitli firmalar tarafından geliştirilen donanımsal ürünler bulunmaktadır. Slave cihazlarda olduğu gibi master cihaz için firmalar tarafından geliştirilen özel çözümler bulunmaktadır. EtherCat Slave cihazları, EtherCat ağına erişebilmek için EtherCat ASIC (application specific integrated circuit) kullanmalıdır. Sistemde hat, ağaç, yıldız ya da diğer farklı ağ topoloji türleri kullanılabilir.

### EtherCat Protokolü Avantajları:
* Yüksek hız ve performans
* Basit yapı
* Güç altında modüllerin sökülüp takılabilmesi
* Daha az kablo maliyeti 
* Farklı topolojiler kullanabilme imkanı
* 65535 adete kadar slave cihaz kullanım imkanı
* Çok uzun ağ boyutları 
* Yazılımsal olarak tanımlanan master ile gerçek zamanlı uygulamalar gerçekleştirebilme imkanı
### EtherCat Protokolü Dezavantajları:
* EtherCat Slave cihazları tasarım ve geliştirmeleri maliyetleri
* Cihaz sayısı arttıkça performans düşüşü
> Cihaz sayısı artışıyla orantılı olarak artan hız düşümü Profinet IRT protokolü ile ortadan kaldırılabilir. 
### EtherCat Protokolü Kritik Unsurları
EtherCat Protokolünün kullanımı için gerekli olan sistemler master ve slave cihazlardır. Master cihaz herhangi bir ethernet çıkışı olan bir bilgisayar olabilirken aynı zamanda gömülü bir endüstriyel bilgisayar da olabilir. Kullanılacak olan master cihaz sistem gereksinimlerine göre belirlenmelidir.  

EtherCat protokolünden slave cihazların kullanılabilmesi için donanımsal olarak EtherCat ASIC kullanılmalıdır. Bu teknoloji için hazır çözümler üreten firmalar bulunmaktadır. 

EtherCat protokolü çalışmalarında işlemler real-time (gerçek zamanlı) olarak gerçekleştirilmelidir. Bundan dolayı kullanılacak işletim sistemleri de real-time olmalıdır. Master cihazdaki işletim sistemine göre kullanılacak olan real-time yazılımı da değişiklik göstermektedir. Windows cihazlarda twincat, Linux tabanlı cihazlarda ise EtherLab yazılımları ile kullanılan işletim sistemini real-time işletim sistemi haline getirir. 

## EtherCat Protokolü Uygulamaları
EtherCat protokolü ile uygulama ve yazılım geliştirme için firmalar tarafından geliştirilen çözümler kullanılabilir. Kullanılacak olan çözümler, tasarlanacak olan sistemin isteklerine bağlı olarak değişiklik gösterebilir. 

Piyasada yaygın olarak kullanılan sistemlerin başında [Beckhoff](https://beckhoff.com.tr/) firmasının çözümleri yer almaktadır. Master cihazlarında işletim sistemi olarak Windows kullanan Bechoff firması uygulamalarında real-time özelliği için twincat yazılımını kullanmakta ve sistemi bu yazılım üzerine inşa etmektedir.  

Diğer bir çözüm kaynağı olan [Esmacat](https://esmacat.com/) firması ise geliştirdiği master cihazlar üzerinde Linux tabanlı ubuntu işletim sistemlerini kullanmaktadır. Aynı zamanda firmanın slave cihazlar içinde çözümleri mevcuttur. Esmacat firması yazılım çözümleri için sistemlerinde Robot Operating System (ROS) kütüphanesinin kullanılmasını önermektedir. Kütüphane C++ ve Python dillerinde kullanabilme imkanı sunmaktadır. 

Yukarda bahsedilen firmalar haricinde EtherCat sistemi için çözüm sunan farklı firmalar bulunmaktadır. Kullanılacak sistemin detaylarına ve firma tarafından istenilenlere göre farklı sistemler de kullanılabilir. İhtiyaçların karşılanması durumuna ve maliyet hesaplamalarına göre bu seçimler göz önünde bulundurulabilir. 

## Kodlama Planı
* Öncelikli olarak gereksinim analizi yapılır ve sistem gereksinimlerine karar verilir.
* Belirlenene gereksinimlere göre yazılımın yeteneklerine karar verilir.
* Flow chart diyagramı oluşturulur. 
* Kullanılacak olan ortama ve dillere karar verilir.
* Yazılım projesi küçük parçalara ayrılır. Eğer ekip çalışması yapılacak ise yazılımcıların yeteneklerine göre iş dağılımı yapılır ve iş parçacıkları yazılımcılara aktarılır.
* Zaman çizelgesi oluşturulur.
* Daha sonra iş parçacıkları birleştirilir.
* Proje test edilir. Test aşamasında bulunan buglar giderilir.
* Reselase versiyon kullanıcıya sunulur.
#### Referanslar
1. https://www.ethercat.org
2. https://polen.itu.edu.tr/bitstream/11527/5290/1/10880.pdf
3. https://beckhoff.com.tr/
4. https://esmacat.com/
5. https://www.ethercat.org/pdf/english/ETFA_2008_EtherCAT_vs_PROFINET_IRT.pdf