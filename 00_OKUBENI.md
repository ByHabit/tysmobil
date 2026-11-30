# TYS Mobil — Aşama 0 (paket 001)

## İçerik
- `TYS.Cekirdek/` — platformdan bağımsız çekirdek (net8.0, **paket bağımlılığı yok**): şema, eşitleme motoru, ağ taşıyıcısı, Cari deposu.
- `TYS.Cekirdek.Testler/` — 17 test. Gerçek SQLite + masaüstü sunucusunu taklit eden HTTP sunucusu ile uçtan uca Aşama 0 senaryosunu çalıştırır.
- `TYS.Mobil/` — .NET MAUI Android uygulaması (Aşama 0 deneme ekranı). **Bu ortamda derlenemedi** (MAUI iş yükü yok). İlk derlemede çıkan hatalar birlikte düzeltilecek.
- `tools/sema_uret.py` — `02_VERITABANI_SEMASI.md`'den `Veri/Sema.cs` üretir (masaüstü şeması değişince yeniden çalıştırılır).

## Çekirdek testlerini çalıştırma (Windows, PowerShell)
Test projesi libsqlite3'e Linux yolundan bağlanır (`SqliteYerel.cs`, yalnız test); Windows'ta çalıştırmak için bu sohbette Microsoft.Data.Sqlite ile uyarlayacağız. Şimdilik testler yalnız burada çalıştırıldı: **17 geçti, 0 kaldı**.

## MAUI uygulamasını derleme (Visual Studio 2022)
1. Visual Studio Installer › "Mobil geliştirme: .NET MAUI" iş yükü kurulu olsun.
2. `TYS.Mobil.sln`'yi aç, başlangıç projesi `TYS.Mobil`, hedef Android.
3. Telefonda Geliştirici seçenekleri › USB hata ayıklama açık; telefonu USB ile bağla, VS'de çalıştır.
4. Masaüstü TYS: Ayarlar › Veritabanı & Eşitleme › rol **Ana Bilgisayar**; ekrandaki 6 haneli kodu ve bilgisayarın IP'sini not al; telefon aynı Wi-Fi'de olsun. Gerekirse Windows güvenlik duvarında 8765 portuna izin ver.
5. Uygulamada IP + kodu yaz › "Eşleş ve Bağlan" › "Şimdi Eşitle" → cariler gelir. "Cari Ekle" + "Şimdi Eşitle" → masaüstünde görünür.

## İmzalı APK (Aşama 5'te kesinleşir; şimdilik taslak)
```
keytool -genkey -v -keystore tysmobil.keystore -alias tysmobil -keyalg RSA -keysize 2048 -validity 10000
dotnet publish TYS.Mobil -f net8.0-android -c Release -p:AndroidPackageFormat=apk -p:AndroidKeyStore=true -p:AndroidSigningKeyStore=tysmobil.keystore -p:AndroidSigningKeyAlias=tysmobil -p:AndroidSigningKeyPass=env:ANAHTAR_PAROLASI -p:AndroidSigningStorePass=env:ANAHTAR_PAROLASI
```
Keystore dosyasını ve parolasını güvenli yerde yedekle: kaybolursa uygulama güncellenemez.
