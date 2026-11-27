<div align="center">

# Merhaba, ben Furkan Baykal 👋

**Yazılım Mühendisi · Flutter · C# / .NET · Mobil & Masaüstü & Web**

Beykoz Üniversitesi Yazılım Mühendisliği (2020–2025) · İstanbul

![C#](https://img.shields.io/badge/C%23-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%2010-512BD4?style=flat-square&logo=dotnet&logoColor=white)
![Flutter](https://img.shields.io/badge/Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![ASP.NET Core](https://img.shields.io/badge/ASP.NET%20Core-5C2D91?style=flat-square&logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=flat-square&logo=githubactions&logoColor=white)

</div>

---

## 🙋‍♂️ Hakkımda

Fikirden **kurulabilir ürüne** kadar uçtan uca uygulama geliştiriyorum: tasarım, kod, test, CI/CD ve dağıtım. C# / .NET ekosisteminde web (ASP.NET Core), masaüstü (WPF, WinForms, Avalonia) ve mobil (.NET MAUI) uygulamalar; Flutter ile de tek kod tabanından **Windows + Android** uygulamaları yazıyorum.

2026'da **20'den fazla** uygulama geliştirip GitHub'da yayınladım. Bu projelerde gerçek zamanlı veri (ADS-B, CelesTrak, WebSocket), harita ve rota hesaplama, yapay zekâ entegrasyonu, güvenli veri saklama ve REST API üzerinde çalıştım. Uygulamaların çoğu **GitHub Actions** ile otomatik derleniyor, test ediliyor ve **Setup.exe, portable EXE ve imzalı APK** olarak paketleniyor.

- 🎯 Odak: Kullanıcıya gerçekten iş gören, temiz mimarili ve test edilmiş ürünler
- 🧱 Mimari: MVVM, servis katmanı, birim testleri (xUnit), Docker
- 🌱 Öğrenmeye açığım ve yaparak ilerliyorum

---

## 🚀 Öne çıkan projeler

### 🏭 [ÜretimPro](https://github.com/furkantr1923/UretimPro) · Üretim İzlenebilirlik ve Kalite Yönetim Sistemi (MES)
Hammaddeden sevkiyata kadar her parçanın geçmişini kayıt altına alan fabrika yazılımı.
- 🏷️ Üretim lotu, otomatik seri no, atlanamayan rota adımları, QR / barkod istasyon ekranı
- 📈 **SPC** kontrol grafiği (Western Electric kuralları, Cpk), tolerans dışı ölçümde anında bloke + otomatik NCR
- ⚙️ **OEE**, duruş kaydı ve **Pareto** analizi, vardiya raporları, FIFO ve bakım planı
- ✍️ **SHA-256** ile mühürlenen elektronik imzalı NCR onay akışı, silinemez audit log
- 📑 QuestPDF ile PDF, ClosedXML ile Excel raporları · REST API + Swagger
- 📱 Mobil sürüm ([ÜretimPro Mobil](https://github.com/furkantr1923/UretimProMobil2)): kamerayla QR okuma, çevrimdışı kuyruk

`ASP.NET Core MVC` `EF Core` `SQLite` `SSE` `.NET MAUI` `Docker` `GitHub Actions` `xUnit`

### 🗺️ [Arıza Takip](https://github.com/furkantr1923/CorumgazArizaTakip) · Harita tabanlı doğal gaz arıza bildirim ve ekip yönetimi
- 📍 Haritadan konum seçerek arıza bildirimi, takip kodu ile sorgulama
- 🚐 Mesafe ve iş yüküne göre en uygun ekibin **otomatik atanması**
- 🚗 Ekipten arızaya gerçek yol rotası, km ve tahmini süre
- 📊 Çözüm süresi istatistikleri, durum geçmişi, giriş sistemi, REST API ve birim testleri
- 📱 .NET MAUI ile Android sürümü

`ASP.NET Core MVC` `EF Core` `SQLite` `Leaflet` `Chart.js` `.NET MAUI` `xUnit`

### ✨ [FURKAN AI](https://github.com/furkantr1923/FurkanAi) · Kişisel yapay zekâ asistanı (Android)
OpenAI, Google Gemini, Anthropic Claude ve OpenAI uyumlu sunucularla (Ollama, LM Studio) çalışan tek uygulama.
- 💬 Canlı akışlı sohbet (SSE), durdur / yeniden üret, Markdown ve kod blokları
- 📎 PDF, DOCX, TXT ve görsel analizi (göndermeden önce kullanıcı onayı)
- 🖼️ Görsel üretimi · 🎙️ sesten yazıya / yazıdan sese · 🧰 11 hazır araç
- 🧠 Denetimli hafıza: yalnızca kullanıcının onayladığı bilgiler
- 🔐 API anahtarları Android Keystore'da; kodda, günlükte ve GitHub'da yok · PIN + biyometrik kilit

`.NET MAUI Blazor Hybrid` `C#` `SQLite` `SSE` `xUnit`

### ✈️ [AIRTRACE](https://github.com/furkantr1923/AIRTRACE) · Canlı uçak takip (Windows + Android)
- 🌍 Koyu temalı canlı dünya haritası; ülke sınırları, şehirler ve büyük havalimanları
- ✈️ **ADS-B.lol + OpenSky** ile gerçek uçak verisi; sahte uçak asla üretilmez
- 🧭 Rotaya göre dönen simgeler, yoğun bölgelerde kümeleme, performans öncelikli tasarım

`Flutter` `Dart` `REST` `GitHub Actions`

### 🛰️ [SATELLITE TRACKER](https://github.com/furkantr1923/satellite-tracker) · 3D Dünya üzerinde uydu takibi (Windows + Android)
- 🌎 NASA Blue Marble dokusu, gerçek zamanlı gece-gündüz sınırı, GMST'ye göre dönen Dünya
- 🛰️ CelesTrak'tan **16.000+ aktif uydu**, **SGP4** ile yörünge hesabı
- 🎯 Seçili uydu için yörünge çizgisi, takip modu ve bilgi kartı (hız, yükseklik, ülke, fırlatma tarihi)

`Three.js` `SGP4` `CelesTrak` `GitHub Actions`

### 📈 Furkan Yatırım · Türkçe kripto piyasa takip terminali
- ⚡ Binance + OKX canlı WebSocket verisi, emir defteri, coin tarayıcı
- 📊 Kendi canvas grafik motoru ve 8 teknik indikatör (RSI, MACD, Bollinger…)
- 🔔 Fiyat alarmları, sanal portföy, isteğe bağlı üyelik ve bulut senkronu
- 🖥️ ASP.NET Core + SignalR sunucu, PostgreSQL, Redis, Docker, yönetim paneli
- 🚫 Alım-satım yok, cüzdan yok: yalnızca izleme ve analiz

`.NET MAUI` `ASP.NET Core` `SignalR` `PostgreSQL` `Redis` `Docker` `xUnit`

### 🔷 [QR FURKAN](https://github.com/furkantr1923/QrFurkan) · Reklamsız QR ve barkod merkezi (Android)
- 📷 ML Kit ile 12 biçimde tarama, galeriden ve paylaşılan görselden okuma
- 🎨 QR tasarım stüdyosu: 11 içerik türü, renk/gradyan/desen/çerçeve, 14 şablon, okunabilirlik testi
- 📦 CSV/Excel'den toplu üretim (ZIP) · 🛡️ Link güvenlik analizi · 💾 AES-256 şifreli yedek

`.NET MAUI Blazor Hybrid` `ZXing.Net` `ML Kit` `SQLite` `xUnit`

---

## 🧩 Diğer uygulamalar

| Proje | Ne yapar? | Teknoloji |
|---|---|---|
| 🌐 [NETMAP](https://github.com/furkantr1923/netmap) | Wi-Fi ağındaki cihazları bulan, ücretsiz ve reklamsız ağ keşif aracı | .NET 10, Avalonia |
| 💽 [DISKVISION](https://github.com/furkantr1923/DISKVISION) | Disk sağlığı, depolama analizi, en büyük dosya/klasörler ve güvenli temizlik | C#, .NET 10, WPF |
| 🎬 [FILMHUB](https://github.com/furkantr1923/filmhub) | Film/dizi/belgesel keşfi ve kişisel koleksiyon; tek kod tabanı, 3 platform | React 19, TypeScript, Electron, Capacitor |
| 🧠 [SENTIMENT AI](https://github.com/furkantr1923/sentiment-ai) | Türkçe metinlerde duygu ve anlam analizi | .NET MAUI, C# MVVM |
| 🌤️ [SKYCAST](https://github.com/furkantr1923/skycast) | Gerçek veriyle çalışan, koyu temalı Türkçe hava durumu | Flutter |
| 🅿️ [PARKSENSE](https://github.com/furkantr1923/parksense) | Harita tabanlı otopark keşfi, İSPARK açık verisiyle anlık doluluk | Flutter, OpenStreetMap, SQLite |
| 🖼️ [PIXELSHIFT](https://github.com/furkantr1923/pixelshift) | Katman, maske, kolaj ve AI araçlarıyla çevrimdışı fotoğraf düzenleyici | Flutter |
| 🗺️ [WORLDTRACK](https://github.com/furkantr1923/worldtrack) | Gezilen ülke/şehirleri haritada işaretleyen yerel seyahat arşivi | Flutter, Natural Earth, GeoNames |
| 🚗 [AUTODOC](https://github.com/furkantr1923/autodoc) | Çoklu araç için yakıt, bakım ve servis kayıtları (tamamen çevrimdışı) | Flutter, SQLite |
| 🧹 [PC CLEANER](https://github.com/furkantr1923/pc-cleaner) | Basit, hızlı ve güvenli Windows geçici dosya temizleyici | C#, .NET 10, WinForms |
| 📶 [Furkan Network](https://github.com/furkantr1923/FurkanNetwork) | Android ağ analiz ve teşhis uygulaması | Kotlin, Jetpack Compose |

---

## 🎓 Üniversite projeleri

- 📚 [Kütüphane yönetim sistemi](https://github.com/furkantr1923/kutuphaneYonetimC) (Mühendislik Projesi II)
- 🏛️ [Akademik web uygulaması](https://github.com/furkantr1923/AKADEM-K-WEB-UYGULAMASI-django): Django ile İstanbul üniversiteleri veritabanı sistemi
- 🔎 [Arama motoru projesi](https://github.com/furkantr1923/arama-motoru-projesi)
- 🖧 [Cisco yerel ağ projeleri](https://github.com/furkantr1923/pc-a-lar-cisco-projem) (Bilgisayar Ağları)
- 🗄️ [SQL veri projeleri](https://github.com/furkantr1923/sql-veri-projelerim)
- 🤖 Weka ile makine öğrenmesi uygulaması · 🐧 Linux tabanlı arayüz tasarımı · 🏖️ Mobil tatil uygulaması

---

## 💼 Deneyim

| Şirket | Rol |
|---|---|
| **Moonwell** | Stajyer: Gömülü Sistemler |
| **Lebisoft** | Stajyer: E-ticaret Web Geliştirme |

---

## 🛠️ Teknolojiler

| Alan | Kullandıklarım |
|---|---|
| **Diller** | C#, Dart, TypeScript, JavaScript, Kotlin, Python, SQL |
| **Web** | ASP.NET Core (MVC, Minimal API), SignalR, EF Core, React, Django |
| **Mobil** | Flutter, .NET MAUI (Blazor Hybrid), Jetpack Compose, Capacitor |
| **Masaüstü** | WPF, WinForms, Avalonia, Electron, Flutter Windows |
| **Veri** | SQLite, PostgreSQL, Redis |
| **Harita & Veri** | Leaflet, OpenStreetMap, Three.js, ADS-B, CelesTrak, WebSocket |
| **Yapay zekâ** | OpenAI / Gemini / Claude API entegrasyonu, ML Kit |
| **DevOps & Araçlar** | Git & GitHub, GitHub Actions (CI/CD), Docker, xUnit, Visual Studio, Android Studio |

---

## 🏅 Sertifikalar

- 🛡️ **Milli Yetkinlik Hamlesi**: Savunma Sanayii Akademi (2024–2025)
- 📱 **React Native ile Sıfırdan Mobil Uygulama Geliştirme** (2021–2022)

---

## 📫 İletişim

📧 **furkanbaykalcv@gmail.com**

🌍 Türkçe (ana dil) · İngilizce (B2)

<div align="center">

⭐ Projelerimi beğendiysen bir yıldız bırakmayı unutma!

</div>
