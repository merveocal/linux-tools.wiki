**_COMMAND LİNE OPERATIONS_**

-->Sisteme yeni bir kullanıcı eklemek için;

**useradd -m -c "merve" -s /ib/bash merve**

*some basics utilities*
*cat*: used to type out file(or combine files)
*head*: used to how the first few lines of a file
*tail*: used to show the last few lines of a file
*man*: used to view documentation
*sudo*: süper kullanıcı yetkisine sahiptir, kendi sistemlerinizi kurmanızı sağlar

*/etc/sudoers.d/* dizini, linux sistemlerinde hangi kullanıcıların veya grupların yönetici(sudo) yetkilerine sajhip olacağını belirleyen yapılandırma dosyalarının saklandığı özel bir klasördür
modülerlik: /etc/sudoers klasörü, ana dosyaya dokunmadan her kullanıcı veya uygulama için ayrı bir yetki dosyası oluşturmanıza olanak sağlar.


*echo "student ALL=(ALL) ALL" > /etc/sudoers.d/student*
echo "student ALL=(ALL) ALL": Bu kısım, tırnak içindeki metni terminale çıktı olarak verir. Bu metin, standart bir sudoers yetkilendirme satırıdır.

student: Yetki verilen kullanıcı adı.

ALL=(ALL): Bu kullanıcının tüm bilgisayarlarda (host) ve tüm kullanıcıların/grupların kimliğine bürünerek işlem yapabileceğini belirtir.

ALL: Her türlü komutu çalıştırabileceği anlamına gelir.

> (Yönlendirme): Sol taraftaki metni, sağda belirtilen dosyanın içine yazar. Eğer dosya varsa üzerine yazar, yoksa yeni oluşturur.

/etc/sudoers.d/student: Yetki dosyasının oluşturulacağı konumdur. Daha önce konuştuğumuz gibi, ana yapılandırma dosyasına dokunmadan modüler yetki eklemek için bu dizin kullanılır.

------------------------------------------------

*chmod 440 /etcsudoers.d/student*
chmod (change mode): Dosya veya dizinlerin erişim izinlerini değiştirmek için kullanılan temel komuttur
Linux'ta dosya izinleri "Sahip-Grup-Diğerleri" şeklinde üçlü bir yapıyla ifade edilir:
İlk 4 (Sahip): Dosyanın sahibi (genellikle root) dosyayı sadece okuyabilir.
İkinci 4 (Grup): Dosyanın ait olduğu grup (genellikle root grubu) dosyayı sadece okuyabilir.
Son 0 (Diğerleri): Sistemdeki diğer hiçbir kullanıcı bu dosyayı okuyamaz, yazamaz ve çalıştıramaz.

---------------------------
*sudo systemctl stop gdm*
-< bu komutu çalıştırdığınızda masaüstünüz kapanır ve siyaj bir terminal ekranına düşersiniz. servis durduğu için sistem kaynakları (RAM ve CPU) arayüz tarafından tüketilmez

*sudo telinit 3*
-> bu komut sistemi .seviyeden(grafik mod) 3.seviyeye(metin modu) düşürür. tüm grafik sevisleri otomatik olarak kapatılır

-> eğer grafik arayüzüne(masaüstüne) geri dönmek istersen şu komutları kullanabilirsin

*sudo systemctl start gdm*

*sudo telinit 5*



BASICS OPERATIONS
* *mkdir*
* *cd*
* *login*
* *exit*
* *man*
* *rmdir*
* *ls*
* *echo*
* *cat*
------------------------------------------------------------------------------------------

--->* Rebooting and Shutting Down *
kapatma veya yeniden başlatma işleminde, root erişimi gerekir. 
*shutdown -h*   : sistemi tamamen kapatır
*sudo shutdown -h now*  : sistemi hemen, tamamen kapatır

*shutdown -r* : sistemi yeniden başlatır
*sudo shutdown -r now* : sistemi hemen kapatır ve yeniden başlatır

Aşağıdaki komut, sistem yöneticilerinin kullanıcıları bilgilendirerek bilgisayarı veya sunucuyu kapatmak için kullandığ tam teşekküllü ve profeyonel bir komuttur
*sudo shutdown -h 10:00 "Shutting down for scheduled maintenance"*


-->which komutu bir komutun veya programın bilgisayarın içerisinde tam olarak nerede (hangi klasörde) kurulu olduğunu bulmanı sağlar
which firefox

--> whereis firefox yazdığında, firefox ile ilgili sistemde ne kadar dosya(çalıştırılabilir dosya, yardım dosyası, konfigürasyon) varsa hepsinin göster, der. Daha kapsamlı bir tarama yapar

----> Accessing Directories
*pwd* : displays the present working directory
*cd ~*   or  *cd* :  change to your home directory(shortcut name is ~ (tilde))
*cd ..*   : change to parent directory (..)
*cd -*  : change to previous directory (-  (minus))

--------------------------------------------------------

*cd /tmp* : sistemin geçici klasörüdür.


*pushd /tmp*
*push direcotry(pushd)* : bilgisayar bilimindeki "stack(yığın)" mantığıyl çalışır

örnek senaryo:
diyelim ki /home/kullanıcı/resimler klasöründesin ve geçici olarak /tmp klasörüne gitmen gerekiyor ama işin bitince tık diye eski yerine dönmek istiyorsan
adım 1: pushd /tmp yazarson. artık /tmp içindesin
adım 2: işlerini halledersin
adım 3: popd komutunu yazarsın
popd yazdığın an, sistem hafızadaki listeye bakar ve seni otomatik olarak başladığın yer olan /hom/kullanici/resimler klasörüne geri fırlatır


*cd ..* (bir üst klasöre çıkar) : bu komut seni hiyerarşide bir basamak yukarı taşır. şu an nerede olduğunla ilgilenir, nereden geldiğindle ilgilenmez.
örnek:  /home/merve/images klasöründesin. cd .. dersen seni home/merve klasörüne götürür.

*cd -* (geldiğin klasöre geri döner) : bu komut seni zamanda geriye götürür. hiyeraerşiye bakmaz, senin geçmişine(bir önceki konumuna) bakar.
örnek: /home/merve/images klasöründeydin ve doğrudan cd /tmp yazdın. Şimdi cd -dersen seni tekrar /home/merve/images klasörüne fırlatır

---------------------------------------------------------------------------------------------------------------------------------

Understanding Absolute and Relative Paths

<img width="450" height="300" alt="Ekran görüntüsü 2026-01-07 151706" src="https://github.com/user-attachments/assets/15c5955b-1da3-46b9-9628-c6c5d0fdbb62" />
