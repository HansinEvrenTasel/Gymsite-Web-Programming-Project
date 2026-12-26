# 2025-2026 Güz / BSM311 - Web Programlama / Proje Ödevi

## Proje Hakkında Kısa Açıklama
Proje Spor Salonu Yönetim ve Randevu Sistemi olarak geliştirilmiştir. Sistem, spor salonlarının sunduğu hizmetleri, antrenörlerin uzmanlık alanlarını, üyelerin randevularını ve yapay zekâ tabanlı egzersiz önerilerini yönetebilecek niteliktedir.

## Projenin Teknik Detayları

ASP.NET Core MVC (.NET 8), Entity Framework Core ve SQL Server kullanarak salon, hizmet, antrenör ve üye süreçlerini kapsayan uçtan uca CRUD ve randevu yönetim platformu geliştirildi.

REST API ve LINQ sorguları ile tarih/müsaitlik bazlı dinamik antrenör ve randevu filtreleme servisleri tasarlandı.

Rol Bazlı Yetkilendirme (Admin/Üye), çakışan randevu kontrolü, onay mekanizması ile istemci ve sunucu taraflı veri doğrulama (Data Validation) süreçleri uygulandı.

Yapay zeka API entegrasyonu ile kullanıcı ölçülerine göre kişiselleştirilmiş egzersiz ve diyet önerisi sunan modül eklendi.

## Projede Kullanılan Teknolojiler
- Arkayüz için ASP.NET Core MVC, .NET 8, C#
- Önyüz için HTML5, CSS3, Bootstrap 5, JavaScript, jQuery
- Veritabanı için SQL Server

## Yapay Zekâ Özelliği İçin API Anahtarı
Yapay zekâ destekli egzersiz ve diyet önerisi modülü Google Gemini API kullanır. Güvenlik nedeniyle repoda API anahtarı bulunmaz; bu özelliği kullanmak için kendi anahtarınızı koda girmeniz gerekir:

1. [Google AI Studio](https://aistudio.google.com/apikey) üzerinden bir API anahtarı oluşturun.
2. `GymWebsite/Controllers/Mvc/AiAssistantController.cs` dosyasını açın.
3. `GetAIPlan` ve `ChatWithCoach` metotlarındaki `BURAYA_API_ANAHTARINIZI_YAZIN` ifadelerinin **ikisini de** kendi anahtarınızla değiştirin:

```csharp
string apiKey = "BURAYA_API_ANAHTARINIZI_YAZIN";
```

Anahtar girilmezse yapay zekâ modülü çalışmaz.

> **Uyarı:** Anahtarınızı girdikten sonra bu dosyayı herkese açık bir repoya commit etmeyin.

## Projeyi Geliştirenler
- G221210020 - Ayhan Dalkıran
- G231210080 - Hansın Evren Taşel
