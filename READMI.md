**Socket Kullanarak Chat Uygulaması (C#)**
Bu proje, **C# soket programlama** kullanılarak geliştirilmiş basit bir sohbet (chat) uygulamasıdır. Kullanıcıların bir sunucuya bağlanarak birbirleriyle metin mesajları üzerinden iletişim kurmasını sağlar.

---

### ⚙️ **Gereksinimler**

Uygulamayı çalıştırmak için aşağıdaki araçlara ihtiyaç vardır:

* **Visual Studio 2019** veya daha yenisi
* **.NET Framework 6**

---

### 🧭 **Kullanım Adımları**

Uygulamayı kullanmak için şu adımları izleyin:

1. Depoyu (repository) yerel bilgisayarınıza klonlayın.
2. **Chat-app.sln** çözüm dosyasını Visual Studio’da açın.
3. Çözümü derleyin.
4. **Server** projesini çalıştırarak sunucuyu başlatın.
5. **Client** projesini çalıştırarak birden fazla istemci başlatabilirsiniz.
6. İstemci arayüzünde sunucunun IP adresini ve port numarasını girerek bağlanın.
7. Bağlantı kurulduktan sonra, diğer bağlı kullanıcılarla mesajlaşabilirsiniz.

---

### 💬 **Özellikler**

* Birden fazla istemci aynı anda sunucuya bağlanabilir.
* Her istemci gerçek zamanlı olarak mesaj gönderebilir ve alabilir.
* Kullanıcı dostu, basit bir arayüz sunar.

---

### 🧱 **Mimari Yapı**

Uygulama, **istemci-sunucu (client-server)** mimarisiyle çalışır.

* Sunucu, belirlenen bir port üzerinden gelen bağlantıları dinler.
* Yeni bir istemci bağlandığında, sunucu o istemciyi yönetmek için yeni bir **thread (iş parçacığı)** oluşturur.
* Her istemci, sistem içinde benzersiz bir **ID** ile tanımlanır.

İstemci ve sunucu arasındaki iletişim **TCP soketleri** üzerinden gerçekleşir.
Mesajlar **byte dizileri** olarak gönderilir ve alınır; **UTF-8** kodlaması kullanılır.

---

### 🔗 **Sonuç ve Proje Bağlantısı**

Bu proje, C# kullanarak temel soket iletişimi ve çoklu istemci desteğini öğrenmek isteyenler için örnek bir uygulamadır.
Projeye erişmek için aşağıdaki bağlantıyı ziyaret edin:
👉 [Chat-App using Socket in C#](https://github.com/ABDULLAH200304/Chat-App-)
