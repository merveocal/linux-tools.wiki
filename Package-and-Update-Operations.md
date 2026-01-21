*Paket ve Güncelleme işlemleri*
Paketler, genelde bir yazılımın derlenmiş hali ya da kaynak kodudur

<img width="350" height="216" alt="image" src="https://github.com/user-attachments/assets/4c532f8a-f426-4f9f-9043-017fcf6a5420" />

Paket yöneticileri, bilgisayarımıza bir paketi kolaylıkla kurmamız, kaldırmamızı ve yapılandırmamızı sağlayan sistemlerdir.


*APT paket yöneticisi*

apt komutlaru
apt update   : paketlerin listesini günceller
apt install   : paketi yükler, örn: apt install wireshark
remove : paketi kaldırır. örn: apt remove wireshark
upgrade : kurulu paketleri günceller.
<br />

*paket yöneticisi önbelleğini güncellemek*
paketleri yazarak apt hangi kaynaklara bağlanarak paketleri güncellediğini görebiliriz.
cat /etc/apt/sources.list focal-updates multiverse

*paket yöneticisi ile paket kurulumu*

sudo apt install vlc
vlc --version

*paket yöneticisi ile paket güncelleme*
apt list --upgradable

apt list --upgradable | wc

tek seferde güncellemek için
sudo apt upgrade  


*Paket yönetici ile paket kaldırma*
sudo apt remove  vlc

sudo apt autoremove # kullanılmayan, ihtiyaç duyulmayan dosyaların kaldırılmasını sağlar.
sudo apt purge wireshark  # purge komutu, remove komutundan farklı olarak sadece yazılımın kendisini değil, sistemdeki tüm ayar(yapılandırma) dosyalarını da siler.
<img width="416" height="18" alt="image" src="https://github.com/user-attachments/assets/384fcf3b-8f7c-448f-98c9-5de5d34a0dc1" />

   
*paket dosyasından paket kurulumu*
dpkg programı, debian paket yönetim sisteminin temelini oluşturur.

<img width="633" height="23" alt="image" src="https://github.com/user-attachments/assets/d16ed3ab-de8c-4eb2-bb2c-66c56a0da46e" />

dpkg -l | grep leafpad
<img width="668" height="66" alt="image" src="https://github.com/user-attachments/assets/2024f05b-ef1f-4c2c-8a51-860b46ecf94b" />


paket ismiyle kaldırma yapman gerekli
dpkg -r leafpad 

<img width="730" height="212" alt="image" src="https://github.com/user-attachments/assets/a87f2bf0-6fba-40cb-80ef-2dd0897fa610" />






