# Müşteri Defteri - CRM Sistemi 🚀

Bu proje, işletmelerin müşterilerini, satışlarını ve destek taleplerini kolayca yönetebilmesi için geliştirilmiş modern, profesyonel bir masaüstü CRM (Müşteri İlişkileri Yönetimi) uygulamasıdır.

## ✨ Özellikler

- 🔐 **Güvenli Giriş Sistemi:** PBKDF2-HMAC-SHA256 algoritması ile şifrelenmiş kullanıcı kimlik doğrulaması.
- 📊 **Gelişmiş Dashboard:** Toplam ciro, müşteri sayısı ve açık talepler gibi kritik metriklerin anlık takibi.
- 👥 **Müşteri Yönetimi:** Detaylı müşteri kayıtları, harcama geçmişi ve akıllı arama/filtreleme.
- 💰 **Satış Takibi:** Ürün bazlı satış kayıtları, adet ve toplam tutar otomatik hesaplama.
- 🎫 **Destek Masası:** Müşteri taleplerini öncelik sırasına göre yönetme, yanıtlama ve kapatma mekanizması.
- 📈 **Raporlama ve Analiz:** Aylık satış grafikleri, en çok harcayan "Top 5" müşteri listesi ve ürün dağılım analizi.
- 📥 **Veri Aktarımı:** Raporların tek tıkla CSV formatında dışa aktarılması.
- 💾 **JSON Veri Saklama:** Veritabanı kurulumu gerektirmeyen, taşınabilir dosya tabanlı veri yapısı.

## 🛠️ Teknolojiler

- **Dil:** Python 3.10+
- **Arayüz:** PyQt5 (Modern Kurumsal Stil)
- **Grafikler:** Özel çizilmiş dikey ve yatay barlar (PyQt5 QPainter)
- **Güvenlik:** `hashlib`, `hmac`, `secrets` modülleri
- **Veri Formatı:** JSON

## 🚀 Kurulum ve Çalıştırma

### Gereksinimler
Projenin çalışması için Python yüklü olmalıdır. Gerekli kütüphaneleri yüklemek için:

```bash
pip install PyQt5
```

### Çalıştırma
Ana uygulama dosyasını çalıştırarak sisteme giriş yapabilirsiniz:

```bash
python main.py
```

**Varsayılan Giriş Bilgileri:**
- **Kullanıcı Adı:** `admin`
- **Şifre:** `admin123`

## 📂 Proje Yapısı

- `backend/`: Veri yönetimi, doğrulama mantığı ve veri modelleri.
- `frontend/`: Arayüz tasarımları, görünümler (views) ve özel bileşenler (widgets).
- `data/`: Uygulama verilerinin saklandığı JSON dosyaları (Otomatik oluşturulur).

## 🎨 Tasarım Notları
Uygulama, "Inter" yazı tipi ailesi ve modern bir renk paleti (Slate & Blue accent) kullanılarak tasarlanmıştır. Tüm tablolar ve grafikler kullanıcı dostu bir deneyim sunmak adına etkileşimli olarak geliştirilmiştir.

---
*2026 Müşteri Defteri - Bir Yazılım Geliştirme Projesidir.*
