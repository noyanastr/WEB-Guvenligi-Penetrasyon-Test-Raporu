# **WEB Güvenliği – Penetrasyon Test Raporu**

RedForums Web Uygulaması Yetkisiz Erişim, Dizin İfşası ve Zafiyet Giderme Analizi

| Hedef Uygulama | RedForums Web Uygulaması (https\://████████████████████/index.html) |
| :---- | :---- |
| Test Tarihi | 29.12.2026 |
| Teknoloji Yığını | Node.js, Express.js, SQLite, JWT (HS256), Vanilla JS |
| Genel Risk Seviyesi | **KRİTİK (Critical)** — **Tüm Kritik Bulgular Giderildi** |

## **1\. Yönetici Özeti**

Bu rapor, **RedForums** web uygulaması üzerinde gerçekleştirilen güvenlik denetimi ve penetrasyon testi bulgularını kapsamaktadır. Değerlendirme sürecinde uygulamanın sunucu tarafı dosya yapılandırmasında ve kimlik doğrulama mekanizmasında kritik seviyede zincirleme (chained) güvenlik açıkları tespit edilmiştir.

Projenin kök dizininin dışarıya açık olması nedeniyle sunucu kaynak kodlarına ( ██████.js) ve SQLite veri tabanı dosyasına (██████.db) doğrudan erişilebildiği doğrulanmıştır. İfşa olan kaynak kod içerisinde sabit (hardcoded) olarak tanımlanmış JWT gizli anahtarı kullanılarak, standart bir kullanıcı hesabı üzerinden yönetici adına sahte oturum belirteci üretilmiş ve yönetim paneline tam yetkiyle erişim sağlanmıştır. **Rapordaki tüm hassas veriler (gerçek URL, e-posta adresleri ve gizli anahtarlar) sorumlu ifşa prensipleri gereği anonimleştirilmiştir.**

## **2\. Bulguların Özet Tablosu**

| ID | Bulgu Başlığı | Kategori ( OWASP ) | Risk Seviyesi |
| :---- | :---- | :---- | :---- |
| **RF-01** | İstemci Tarafı Rol Kontrolü ve localStorage Kullanımı | A01: Broken Access Control / Session | **Orta** |
| **RF-02** | Kritik Dizin ve Kaynak Kod İfşası (express.static) | A05: Security Misconfiguration | **Kritik** |
| **RF-03** | Sabit JWT Gizli Anahtarı ve Yetkisiz Yönetici Erişimi | A07: Identification & Auth Failures | **Kritik** |

## **3\. Test Metodolojisi**

1. Test ortamında standart bir kullanıcı hesabı oluşturularak uygulama akışları incelenmiştir.  
2. Tarayıcı geliştirici araçları ile istemci depolama alanları ve yönetim paneli uç noktaları (  █████.html ) analiz edilmiştir.  
3. Dışarıdan erişilebilir sunucu dosyaları taranarak kaynak kod ve veri tabanı ifşası doğrulanmıştır.  
4. Elde edilen gizli anahtar ile ayrıcalık yükseltme (Privilege Escalation) senaryosu uygulanmış ve ardından zafiyetlerin kapatılması için yamalar geliştirilmiştir.

## **4\. Tespit Edilen Bulgular ve Kanıtlar (PoC)**

### **RF-01: İstemci Tarafı Rol Kontrolü ve localStorage Kullanımı (Risk: Orta)**

Oturum belirtecinin ve kullanıcı rolünün localStorage üzerinde tutulması, arayüzdeki admin bağlantısının kolayca görünür hale getirilmesine ve olası bir XSS zafiyetinde oturum belirteçlerinin çalınmasına zemin hazırlamaktadır.¹ 

### **RF-02: Kritik Dizin ve Kaynak Kod İfşası (Risk: Kritik)**

█████.js dosyasındaki app.use(express.static(path.join(\_\_dirname))); satırı, projenin tüm kök dizinini statik olarak dışarıya açmaktadır. Bu yapılandırma hatası sebebiyle kimlik doğrulaması olmadan /█████.js ve /█████.db dosyaları doğrudan indirilebilmektedir.² 

### **RF-03: Sabit JWT Gizli Anahtarı ve Yetkisiz Yönetici Erişimi (Risk: Kritik)**

İfşa olan █████.js dosyasında JWT imzalama anahtarının ortam değişkeni yerine sabit metin olarak tanımlandığı görülmüştür: const JWT\_SECRET \= "████████████████████████";.

**Doğrulama (PoC):** Sızan anahtar kullanılarak HS256 algoritması ile kurucu yönetici bilgilerini ({"id": 1, "username": "████████", "role": "admin"}) içeren geçerli bir JWT üretilmiştir. Üretilen belirteç localStorage alanına aktarıldığında, şifre kırmaya gerek kalmadan yönetim paneline (admin.html) tam yetkiyle erişim sağlanmıştır.³ 

### 

### **Ekler ( Görsel Kanıtlar )** 

	  
### **RF-01 Görsel ¹ **

![Görsel 1](görsel1.png)

##

### **RF-02 Görsel ² ** 

![Görsel 2](görsel2.png)

##

### **RF-03 Görsel ³  **

![Görsel 3](görsel3.png)

