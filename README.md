# ai_staj_is
yapay zeka ile cv değerlendirebildiğiniz staj ve iş başvurusu yapabildiğiniz Spring Boot ve Thymeleaf kullandımız web tabanlı proje

🧱 Proje Bileşenleri & Gereksinimler
1. Geliştirme Ortamı (Mevcut olduğunu varsayıyorum)
Java JDK 17+

Visual Studio Code
📦 Gerekli eklentiler:

Extension Pack for Java

Spring Boot Extension Pack

Thymeleaf desteği (HTML tamamlama vs.)

GitHub Copilot

Maven (Spring Boot proje oluştururken Maven Wrapper kullanacağın için ayrıca kurulum şart değil)

2. Ek Kurulum / Araçlar (Projeye özel)
🧠 AI Entegrasyonu için
Bir AI servisine ihtiyacın olacak. CV metnini gönderip analiz sonucu almak için iki ana seçenek:

Seçenek	Avantaj	Dezavantaj
Google Gemini API (ücretsiz katman)	Tamamen ücretsiz, hızlı başlangıç	API key almak gerek
Ollama (local)	Tamamen yerel, limitsiz, sunumda artı puan	Bilgisayarına model indirmen gerek (3-5 GB)
Önerim: Önce Gemini API ile başla, çünkü sıfır yerel yük. Daha sonra istersen Ollama'ya geçeriz.
👉 Gemini API key almak için: Google AI Studio → “Create API Key”

📄 CV Dosyasından Metin Çıkarma
PDF veya DOCX olabilir. Apache Tika kullanmak en temizi.

pom.xml’e eklenecek bağımlılık (sonra ekleriz)

🗃️ Veritabanı
H2 (gömülü) → Ek kurulum istemez, geliştirme için ideal.

🗺️ Yol Haritası
🔹 Faz 1: Proje İskeleti (Bugün bitirebiliriz)
Spring Initializr üzerinden proje oluştur
Bağımlılıklar: Spring Web, Thymeleaf, Spring Data JPA, H2 Database, Lombok, Validation

Projeyi VSCode’a aç, çalıştır (./mvnw spring-boot:run)

İlk Thymeleaf sayfası (index.html) ve basit Controller

🔹 Faz 2: Temel Modeller & Veritabanı
Entity sınıfları:

User (id, username, password, role)

CV (id, fileName, extractedText, analysisResult, user)

JobPosting (id, title, description, company)

Application (id, user, jobPosting, cv, status)

H2 konsolundan test

🔹 Faz 3: CV Yükleme & Metin Çıkarma
Dosya yükleme formu (Thymeleaf)

Apache Tika ile metin çıkarma

Veritabanına kaydetme

🔹 Faz 4: AI CV Analizi
Gemini API’ye (veya Ollama) çıkarılan metni gönderme

Prompt: “Bu CV’deki becerileri, deneyim süresini, eğitim seviyesini JSON formatında özetle”

Gelen cevabı parse edip CV entity’sine yazma

Sonucu kullanıcıya gösterme (Thymeleaf)

🔹 Faz 5: İş/Staj İlanları & Başvuru
İlan listesi, ilan detay sayfası

“Başvur” butonu → CV seç → Application oluştur

Kullanıcının başvurularını listeleme

🔹 Faz 6: (Opsiyonel) Kullanıcı Girişi / Roller
Spring Security ile login/kayıt

Roller: ÖĞRENCİ, İŞVEREN

İşveren ilan ekleyebilir, öğrenci başvurur

