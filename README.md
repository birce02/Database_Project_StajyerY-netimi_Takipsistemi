# Stajyer Yönetimi ve Envanter Takip Sistemi

Stajyerlerin, çalışanların ve envanterin takip edildiği bir web uygulaması.

## Özellikler
- Stajyer, çalışan, departman ve üniversite yönetimi
- Envanter, zimmet ve bakım takibi
- SignalR ile anlık bildirimler
- JWT ve Google ile giriş

## Teknolojiler
- **Backend:** .NET 8 Web API, Entity Framework Core, SQL Server
- **Frontend:** HTML, JavaScript

## Kurulum
1. `backend/Stajyer_Projesi/appsettings.json` içindeki `BURAYA_...` alanlarını kendi bilgilerinizle doldurun.
2. `backend/Stajyer_Projesi` klasöründe veritabanını oluşturun: `dotnet ef database update --project ../Infrastructure`
3. API'yi başlatın: `dotnet run --launch-profile https`
4. `frontend/index.html` dosyasını yerel bir web sunucusuyla açın.
