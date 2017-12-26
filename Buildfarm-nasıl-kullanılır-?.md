# Başlangıç
* Eğer yüklü değil ise dev-tools paketi yüklenir.

  `pisi it pisi-dev-tools`

  checkelf betiği bu paketin içerisinde bulunur.

* buildfarm kodları yerel diske indirilir.

    `git clone https://github.com/bferturk/buildfarm.git`

* İndirilen dizine girilir kurulum betiği çalıştırılır.

   `python setup.py install`

* Pisi için gerekli ayarlamalar (mimari ,sürüm numarası) yapılır.
  
   `nano /etc/pisi/pisi.conf`

* Buildfarm için gerekli ayarlamalar yapılır

  `nano /etc/buildfarm/auth.conf`

  `nano /etc/buildfarm/buildfarm.conf`

* İlk çalıştırma için komut verilir.

   `buildfarm-init`

   Bu aşamada gerekli dizinler oluşturulur, 
   uzaktaki paket dosyaları ayar dosyasında ( buildfarm.conf ) belirtilen dizine indirilir.

* Artık buildfarmı çalıştırabiliriz.İlk başta toolchain ile başlanabileceği gibi 
(linux- api-headers->glibc->binutils->gcc->binutils->glibc) base ve devel bileşenleri ile başlanarak da farm  çalıştırılabilir.Örneğin:

  `buildfarm add -p -d glibc -w -s`


   `buildfarm add -c -d system.devel -w -s`


    `buildfarm run -f -r`


## Notlar

* Buildfarm çalıştırılmadan önce mutlaka uzak depodan güncelleme alınmalıdır.

  `buildfarm up`


* Depoda henüz derlenmeyen paketler için:

  `buildfarm-missing`


 komutu kullanılır.

* Daha fazla bilgi için aşağıdaki dökümanlar incelenebilir.


   <http://bayzzz.blogspot.com.tr/2010/01/buildfarm.html>

   <http://blog.metebilgin.com/?p=82>
