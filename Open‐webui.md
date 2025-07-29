Open WebUI ile Mistral Dil Modeli Kullanımı

-Gerekli Bileşenler-

-Docker (yüklü ve çalışır durumda olmalı)
-Ollama
-Open WebUI (Docker konteyneri olarak çalıştırılacak)
-Mistral modeli

 1. Docker Kurulumu

-https://www.docker.com/products/docker-desktop/ üzerinden indirip yükleyin.
-Windows’ta WSL2 etkinleştirilmiş olmalı.

2. Ollama Kurulumu
Ollama, açık kaynaklı dil modellerini kolayca kurup çalıştırmanızı sağlar.

-https://ollama.com/download adresinden indir.
-Kurulumdan sonra terminale şunu yaz: ollama run mistral

3. Open WebUI Kurulumu (Docker ile)
Aşağıdaki komutla Open WebUI konteynerini başlatın:

docker run -d -p 3000:8080 --name open-webui ghcr.io/open-webui/open-webui:latest

4. Web Arayüzüne Erişim
-Tarayıcıdan http://localhost:3000 adresine git.
-Yeni kullanıcı oluştur (isim, e-posta, parola).
-Giriş yaptıktan sonra sol menüde model seçimi yapabilirsiniz.
-Varsayılan olarak mistral modelini seçin.

5. Test & Doğrulama

-Test etmek için herhangi bir soru yazın.
-Model yanıt veriyorsa kurulum başarılıdır.

6. Durum Kontrol Komutları

Docker konteynerini kontrol etmek için: docker ps

open-webui konteyneri "Up" ve "healthy" durumda olmalıdır.
Yüklü modelleri görmek için:ollama list  komutu kullanılmalıdır


<img width="1691" height="855" alt="Ekran görüntüsü 2025-07-29 121226" src="https://github.com/user-attachments/assets/6e7a6c9f-9e9a-44ae-903f-a4916530915c" />

<img width="1683" height="773" alt="Ekran görüntüsü 2025-07-29 121314" src="https://github.com/user-attachments/assets/6359a3d0-1a98-4085-b53b-1ea1bb6cfc6b" />
