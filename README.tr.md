# HyperPaste, HyperText ve HyperShot: indirmeler

[🇬🇧 English](README.md) &nbsp;·&nbsp; 🇹🇷 Türkçe

Üç küçük, ücretsiz uygulamanın indirmeleri: Windows için, HyperShot ayrıca Mac için. Reklam yok, hesap gerekmez, internete hiçbir şey gönderilmez.

| Uygulama | Ne yapar | Microsoft Store | Doğrudan indirme |
|---|---|---|---|
| **HyperPaste** | Pano geçmişi yöneticisi: kopyaladığınız metni, kodu, görseli ve dosyayı saklar, yeniden bulur, `Enter` ile yapıştırır | [Store'dan edinin](https://apps.microsoft.com/detail/9P7M4SH63ZFV) | [HyperPaste v2.0.0 (.exe, 191 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hyperpaste-v2.0.0/HyperPaste-v2.0.0-win-x64.exe) |
| **HyperText** | Tek kısayolla düz metin olarak yapıştırır: kopyaladığınız şeyden yazı tiplerini, renkleri, bağlantıları ve gizli HTML'i sıyırır | [Store'dan edinin](https://apps.microsoft.com/detail/9P511P8WWN4C) | [HyperText v1.0.7 (.exe, 54 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypertext-v1.0.7/HyperText-v1.0.7-win-x64.exe) |
| **HyperShot** | Ekran görüntüsü aracı: çekin, üzerine çizin, gizli kalması gerekeni sansürleyin; görüntü kendiliğinden panoya kopyalanır | Yakında | Mac: [HyperShot v0.1.0 (.zip, 660 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hypershot-v0.1.0/HyperShot-v0.1.0-mac.zip) <br> Windows: yakında |

Bütün sürümler [Releases sayfasında](https://github.com/aykutern/Hyper-releases/releases).

## Hangisini almalıyım?

**Mümkünse Microsoft Store sürümünü.** İmzalıdır, uyarısız kurulur ve kendiliğinden güncellenir.

Doğrudan indirme aynı uygulamanın tek bir `.exe` dosyasıdır: kurulum yok, .NET gerekmez, indirip çift tıklamanız yeter. Kendiliğinden güncellenmez; yeni sürümler için buraya bakın.

İkisinden birini kullanın, ikisini birden değil. HyperPaste'in Store sürümü ile `.exe` sürümü aynı anda çalışırsa ikisi de kopyaladıklarınızı kaydeder ve her kayıt iki kez görünür.

## Gereksinimler

- Windows 10 ya da Windows 11, 64 bit.
- Mac için HyperShot: macOS 14 Sonoma ya da sonrası, Apple çipli ya da Intel.
- HyperPaste ayrıca [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) ister. Windows 11'de yerleşiktir, güncel Windows 10'da Microsoft Edge ile birlikte gelir.

## Windows uyarısı hakkında

`.exe` dosyaları kod imzalama sertifikasıyla imzalanmadığı için Windows iki kez uyarır: tarayıcı dosyanın yaygın olarak indirilmediğini söyleyebilir, SmartScreen de ilk çalıştırmada "Windows kişisel bilgisayarınızı korudu" der. **Ek bilgi → Yine de çalıştır** ile devam edin. Bu uyarı imzasız her uygulama için çıkar; dosyada bir sorun olduğu anlamına gelmez.

İndirdiğiniz dosyanın bozulmadığını doğrulamak için PowerShell'de şunu çalıştırın ve sonucu sürümün sayfasındaki değerle karşılaştırın:

```powershell
Get-FileHash .\HyperPaste-v2.0.0-win-x64.exe -Algorithm SHA256
```

## macOS

**HyperShot** buradan `.zip` olarak indirilebilir. Zip'i açın ve `HyperShot.app`'i Uygulamalar klasörüne taşıyın.

Mac sürümü henüz Apple tarafından imzalanmadığı için macOS onu ilk seferde açmaz ve Apple'ın doğrulayamadığını söyler. Bir kez izin verin:

1. `HyperShot.app`'e çift tıklayın ve iletiyi **Bitti** ile kapatın.
2. **Sistem Ayarları → Gizlilik ve Güvenlik**'i açın, aşağıdaki HyperShot iletisine inin, **Yine de Aç**'a tıklayın ve parolanızla onaylayın.
3. macOS 14 Sonoma'da bunun yerine uygulamaya Control tuşuyla tıklayıp **Aç**'ı seçip onaylayabilirsiniz.

Bundan sonra normal açılır. İlk çekimde macOS **Ekran Kaydı** izni ister (Sistem Ayarları → Gizlilik ve Güvenlik → Ekran ve Sistem Sesi Kaydı): HyperShot için açın. Uygulama menü çubuğunda durur, Dock'ta simgesi yoktur.

HyperPaste ve HyperText Mac App Store yolunda. Burada onların Mac indirmesi yok.

## Daha fazlası

- HyperPaste: [web sitesi](https://aykutern.github.io/HyperPaste/) · [gizlilik](https://aykutern.github.io/HyperPaste/privacy.html)
- HyperText: [web sitesi](https://aykutern.github.io/HyperText/) · [gizlilik](https://aykutern.github.io/HyperText/privacy.html)
- Bir sorun mu buldunuz? [Kayıt açın](https://github.com/aykutern/Hyper-releases/issues).

## Lisans

© 2026 Aykut Eren. Tüm hakları saklıdır.

Uygulamaların kullanımı ücretsizdir. Bu depoda yalnızca indirmeler bulunur; kaynak kod yayımlanmamıştır. Uygulamaları değiştirme, yeniden paketleme, satma ya da dağıtma, başka bir yerde (uygulama mağazaları dahil) yayımlama izni verilmez.
