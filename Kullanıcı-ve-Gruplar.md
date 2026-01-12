*Kullanıcı ve Gruplar giriş*

*grup nedir*
birden fazla kullanıcın bir arada bulunduğu erişim gruplarıdır
GID = Grup ID
grup üyelikleri */etc/group* altına tanımlanır 

*Kullanıcıları görüntüleme*
1. Ünlem İşareti (!) Ne Anlama Gelir?
gdm:!:20305 satırındaki ünlem, bu hesabın kilitli (locked) olduğunu ve bir şifreye sahip olmadığını gösterir.
* Şifresiz Erişim Yok: Bu kullanıcı (gdm) terminalden veya arayüzden şifre yazarak giriş yapamaz.
* Sistem Hesapları: Genellikle sistem servisleri (gdm, bin, daemon gibi) için kullanılır. Bu hesapların şifreyle giriş yapmasına gerek yoktur, arka planda sistem tarafından çalıştırılırlar.
* Güvenlik: Hesabın parola alanında sadece ! olması, o hesaba dışarıdan sızılmasını imkansız hale getiri

2. Dolar İşareti ($) Ne Anlama Gelir?
merveocl144:$y$... satırındaki dolar işaretleri, şifrenin başarıyla hashlenmiş olduğunu ve kullanılan hashing algoritmasını birbirinden ayıran bölümleri temsil eder.
Modern Linux sistemlerinde bir şifre alanı genellikle üç veya dört bölümden oluşur ve her bölüm $ ile ayrılır:
* İlk Bölüm ($y$): Kullanılan algoritmayı belirtir. Örneğin $6$ SHA-512'yi, $y$ ise daha modern ve güvenli olan yescrypt algoritmasını temsil eder.
* İkinci Bölüm: Salt (Tuz) değeridir. Şifreye eklenen rastgele karakterleri tutar.
* Üçüncü Bölüm: Şifrenin ve tuzun birlikte hashlenmiş halidir.




***
düzeltilecektir!
Hashing ve salting (tuzlama) kavramlarını, şifreni bir kasaya kilitlemek gibi düşünürsek çok daha kolay anlayabilirsin. İşte en basit haliyle farkları:

1. Hashing (Özetleme): "Şifreyi Tanınmaz Hale Getirmek"
Hashing, şifreni alıp onu tamamen farklı görünen, anlamsız bir koda dönüştüren bir makine gibidir.

Geri Dönüşü Yoktur: Bir şifreyi hash koduna dönüştürebilirsin ama o koddan bakarak şifrenin ne olduğunu asla çözemezsin.

Küçük Değişim, Büyük Fark: Şifreni 123456 yerine 123457 yaparsan, ortaya çıkan hash kodu tamamen değişir.

Neden Yetmez? Hackerların elinde yaygın şifrelerin (123456, password vb.) hazır hash listeleri vardır. Eğer senin hash kodun bu listedekilerle eşleşirse, şifreni saniyeler içinde bulabilirler.

2. Salting (Tuzlama): "Şifreye Kimsenin Bilmediği Bir Ek Yapmak"
İşte burada devreye "tuzlama" girer. Hackerların elindeki o hazır listeleri bozmak için şifrenin içine rastgele karakterler ekleriz.

Kişiye Özel Ek: Sen şifreni merve12 yaptığında, sistem buna gizlice !?*A9 gibi rastgele bir parça ekler. Senin şifren artık sistem için merve12!?*A9 olur.

Aynı Şifre, Farklı Görünüm: İki arkadaşın da şifresi 12345 olsun. Eğer tuzlama varsa, birinin hash kodu ABC... iken diğerininki XYZ... görünür. Çünkü her ikisine de farklı "tuz" (rastgele karakter) eklenmiştir.

Güvenlik: Hacker veri tabanını çalsa bile, senin şifrenin sonuna ne eklediğini bilmediği için elindeki hazır listeler hiçbir işe yaramaz.


***

*Kullanıcı ekleme*
sudo useradd kullaniciadi

sudo passwd kullanıciadı # burada kullanıcının parolasını değiştirebiliyorsunuz

sudo adduser kullaniciadı


*kullanıcı silme*
sudo deluser kullaniciadi
sudo userdel kullanciadi

*userdel* 
* Sadece Kullanıcıyı Siler: Varsayılan olarak sadece /etc/passwd ve /etc/shadow dosyalarındaki kullanıcı bilgilerini siler.
* Dosyalara Dokunmaz: Eğer -r parametresini eklemezsen, kullanıcının ev dizini (/home/kullanici) ve dosyaları sistemde kalmaya devam eder.
* Otomatik Değildir: Yedekleme yapmaz veya kullanıcının sahip olduğu diğer dosyaları otomatik olarak temizlemez.


*deluser*
Bu komut, userdel komutunun üzerine inşa edilmiş daha gelişmiş bir script'tir (özellikle Ubuntu ve Debian tabanlı sistemlerde bulunur).
* Konfigürasyon Dosyasını Okur: /etc/deluser.conf dosyasındaki ayarlara bakar.
* Daha Güvenlidir: Yanlışlıkla kritik sistem dosyalarını silmeni engelleyen korumalara sahiptir.
* Ek Özellikler Sunar: Tek bir komutla kullanıcının dosyalarını yedekleyebilir veya tamamen silebilir.

/etc/passwd , bu dosya sistemdeki tüm kullanıcıların temel bilgilerini tutar. Herkes tarafından okunabilir bir dosyadır.
/etc/shadow , burada kullanıcıların asıl hashlenmiş ve tuzlanmış şifrelerini barındırır. Güvenlik nedeniyle sadece root(yönetici) yetkisiyle okunabilir.


*Grupları listeleme ve ekleme*

sudo /etc/group
burada sadece ikincil grup olan kullanıcılar yer alır, normalde bir kullanıcın birincil grubu password passwd dosyasında ikinci dosyası ile /etc/group da listelenir

*grup silme*
sudo delgroup grupadi

*kullanıcı gruplarını yönetme*

sudo adduser kullanıcıadi

kullanıcıları, belirli bir grubun içine dahil etme komutu
sudo usermod -a -G linuxseveler(grup) eda(kullanici) # burada eda linuxsevenler grubunda dahil oldu





