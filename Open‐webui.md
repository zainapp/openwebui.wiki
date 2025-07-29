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
Yüklü modelleri görmek için:ollama list

<img width="1914" height="1023" alt="Ekran görüntüsü 2025-07-29 121226" src="https://github.com/user-attachments/assets/66210a3d-90c9-4033-804b-4444b8b0e37e" />

<img width="1914" height="1023" alt="Ekran görüntüsü 2025-07-29 121314" src="https://github.com/user-attachments/assets/a0813e7b-2174-4912-9d37-0f4155da4cf0" />
