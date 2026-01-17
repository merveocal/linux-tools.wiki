Linuxta çalışan her program bir süreçtir

<img width="300" height="167" alt="image" src="https://github.com/user-attachments/assets/d61705af-4815-47ed-a68e-79c955ec3a5a" />

* linux' ta çalışan her program bir süreçtir. ancak bir program, birden fazla süreç olarak çalıştırılabilir.

<img width="790" height="277" alt="image" src="https://github.com/user-attachments/assets/7b9783dc-5d3d-475b-a855-702192c92854" />


*çalışan süreçleri listeleme*
*ps* komutu sistem üzerinde çalışan süreçleri görebilmenizi sağlar.
*ps -ef*  sistem üzerine çalışan tüm processleri ayrıntılı bir şekilde inceleyebilirsin

sadece belirli bir kullanıcının çalıştırdığı processleri görüntülemek için
ps -aukullanıcı
ps -aueda


sadece root tarafından oluşturulan ve çalıştırılan processleri görütüleyebilirsin
ps -auroot


*süreçlerin canlı takibi*
sudo apt install htop  #paket indirildi

htop # süreçleri canlı olarak takip edebilmemizi sağlar





