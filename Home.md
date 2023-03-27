 HTB's Cyber Apocalypse 2023 - The Cursed Mission

Bu yazımda Hackthebox'un düzenlemiş olduğu CTF'teki çözmüş olduğum soruları paylaşacağım.

**WEB**
1)Trapped Source
Pin kodunu atlamak için istemci tarafında ki uygulamanın kaynak koduna baktım.
Script.js dosyasından nasıl çalıştığını görebiliriz

![trapped_source](https://user-images.githubusercontent.com/78598550/227926227-4b1159b3-b341-4913-88e7-15a826c6acc1.png)

uygulama, doğru pin olması durumunda sağladığımız pin ile bir gönderi isteği gönderen checkPin işlevini çağırır. Pin doğrulaması istemci tarafında yapılır, böylece pini tarayıcı konsolundan kolayca okuyabiliriz.

![correct_pin](https://user-images.githubusercontent.com/78598550/227926395-ed1f860d-4966-4db2-87e4-5a4045114b6f.png)
