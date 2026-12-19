# HyperPaste, HyperText, HyperShot ve HyperNote: indirmeler

[🇬🇧 English](README.md) &nbsp;·&nbsp; 🇹🇷 Türkçe

Dört küçük, ücretsiz uygulamanın Windows ve Mac indirmeleri. Reklam yok. HyperPaste, HyperText ve HyperShot hesap istemez, internete hiçbir şey göndermez; HyperNote notlarınızı bilgisayarınızda tutar, cihazlar arası eşitlemesi isteğe bağlıdır, uçtan uca şifrelidir ve şimdilik davetle açılır.

| Uygulama | Ne yapar | Microsoft Store | Windows | Mac |
|---|---|---|---|---|
| **HyperPaste** | Pano geçmişi yöneticisi: kopyaladığınız metni, kodu, görseli ve dosyayı saklar, yeniden bulur, `Enter` ile yapıştırır | [Store'dan edinin](https://apps.microsoft.com/detail/9P7M4SH63ZFV) | [HyperPaste v2.0.0 (.exe, 191 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hyperpaste-v2.0.0/HyperPaste-v2.0.0-win-x64.exe) | [HyperPaste v1.1.0 (.zip, 676 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hyperpaste-mac-v1.1.0/HyperPaste-v1.1.0-mac.zip) |
| **HyperText** | Tek kısayolla düz metin olarak yapıştırır: kopyaladığınız şeyden yazı tiplerini, renkleri, bağlantıları ve gizli HTML'i sıyırır | [Store'dan edinin](https://apps.microsoft.com/detail/9P511P8WWN4C) | [HyperText v1.0.7 (.exe, 54 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypertext-v1.0.7/HyperText-v1.0.7-win-x64.exe) | [HyperText v1.0.0 (.zip, 361 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hypertext-mac-v1.0.0/HyperText-v1.0.0-mac.zip) |
| **HyperShot** | Ekran görüntüsü aracı: çekin, üzerine çizin, gizli kalması gerekeni sansürleyin; görüntü kendiliğinden panoya kopyalanır | Yakında | [HyperShot v1.1.0 (.exe, 79 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypershot-v1.1.0/HyperShot-v1.1.0-win-x64.exe) | [HyperShot v1.1.0 (.zip, 810 KB)](https://github.com/aykutern/Hyper-releases/releases/download/hypershot-v1.1.0/HyperShot-v1.1.0-mac.zip) |
| **HyperNote** | Defterli, tablolu, yapılacak listeli ve çizimli notlar; Mac ve iPhone ile isteğe bağlı uçtan uca şifreli eşitleme (şimdilik davetle) | Yakında | [HyperNote v1.0.5 (.exe, 81 MB)](https://github.com/aykutern/Hyper-releases/releases/download/hypernote-v1.0.5/HyperNote-v1.0.5-win-x64.exe) | Yakında Mac App Store'da |

Bütün sürümler [Releases sayfasında](https://github.com/aykutern/Hyper-releases/releases).

## Hangisini almalıyım?

**Mümkünse Microsoft Store sürümünü.** İmzalıdır, uyarısız kurulur ve kendiliğinden güncellenir.

Doğrudan indirme aynı uygulamanın tek bir `.exe` dosyasıdır: kurulum yok, .NET gerekmez, indirip çift tıklamanız yeter. Kendiliğinden güncellenmez; yeni sürümler için buraya bakın.

HyperShot ve HyperNote henüz Store'da değil. `.exe` dosyaları ilk çalıştırdığınızda, yönetici izni istemeden kullanıcı hesabınıza kendini kurar; **Ayarlar → Uygulamalar**'dan kaldırılır.

İkisinden birini kullanın, ikisini birden değil. HyperPaste'in Store sürümü ile `.exe` sürümü aynı anda çalışırsa ikisi de kopyaladıklarınızı kaydeder ve her kayıt iki kez görünür.

## Gereksinimler

- Windows 10 ya da Windows 11, 64 bit (HyperShot ve HyperNote: Windows 10 sürüm 2004 ve sonrası).
- Mac: macOS 13 Ventura ya da sonrası (HyperShot: macOS 14 Sonoma ya da sonrası), Apple çipli ya da Intel.
- HyperPaste, HyperShot ve HyperNote ayrıca [WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) ister. Windows 11'de yerleşiktir, güncel Windows 10'da Microsoft Edge ile birlikte gelir.

## Windows uyarısı hakkında

`.exe` dosyaları kod imzalama sertifikasıyla imzalanmadığı için Windows iki kez uyarır: tarayıcı dosyanın yaygın olarak indirilmediğini söyleyebilir, SmartScreen de ilk çalıştırmada "Windows kişisel bilgisayarınızı korudu" der. **Ek bilgi → Yine de çalıştır** ile devam edin. Bu uyarı imzasız her uygulama için çıkar; dosyada bir sorun olduğu anlamına gelmez.

İndirdiğiniz dosyanın bozulmadığını doğrulamak için PowerShell'de şunu çalıştırın ve sonucu sürümün sayfasındaki değerle karşılaştırın:

```powershell
Get-FileHash .\HyperPaste-v2.0.0-win-x64.exe -Algorithm SHA256
```

## macOS

HyperPaste, HyperText ve HyperShot buradan `.zip` olarak indirilebilir; HyperNote'un Mac ve iPhone sürümü App Store'a geliyor. Zip'i açın ve uygulamayı Uygulamalar klasörüne taşıyın. Uygulamalar menü çubuğunda durur, Dock'ta simgeleri yoktur.

Mac sürümleri henüz Apple tarafından imzalanmadığı için macOS onları ilk seferde açmaz ve Apple'ın uygulamayı doğrulayamadığını söyler. Her uygulamaya bir kez izin verin:

1. Uygulamaya çift tıklayın ve iletiyi **Bitti** ile kapatın.
2. **Sistem Ayarları → Gizlilik ve Güvenlik**'i açın, aşağıdaki uygulama iletisine inin, **Yine de Aç**'a tıklayın ve parolanızla onaylayın.
3. macOS 13 Ventura ya da 14 Sonoma'da bunun yerine uygulamaya Control tuşuyla tıklayıp **Aç**'ı seçip onaylayabilirsiniz.

Bundan sonra normal açılır. Her uygulama ardından bir izin ister; **Sistem Ayarları → Gizlilik ve Güvenlik**'ten açın:

| Uygulama | İzin | Ne için |
|---|---|---|
| HyperPaste | Erişilebilirlik | Seçilen kaydı bulunduğunuz uygulamaya yapıştırmak |
| HyperText | Erişilebilirlik | Kısayolla düz metni yapıştırmak |
| HyperShot | Ekran ve Sistem Sesi Kaydı | Ekran görüntüsünü almak |

HyperPaste ve HyperText ayrıca Mac App Store yolunda. Oraya geldiklerinde mağaza sürümünü ya da indirmeyi kullanın, ikisini birden değil: iki HyperPaste her şeyi iki kez kaydeder.

## Daha fazlası

- HyperPaste: [web sitesi](https://aykutern.github.io/HyperPaste/) · [gizlilik](https://aykutern.github.io/HyperPaste/privacy.html)
- HyperText: [web sitesi](https://aykutern.github.io/HyperText/) · [gizlilik](https://aykutern.github.io/HyperText/privacy.html)
- HyperShot: [web sitesi](https://aykutern.github.io/HyperShot/) · [gizlilik](https://aykutern.github.io/HyperShot/privacy.html)
- Bir sorun mu buldunuz? [Kayıt açın](https://github.com/aykutern/Hyper-releases/issues).

## Lisans

© 2026 Aykut Eren. Tüm hakları saklıdır.

Uygulamaların kullanımı ücretsizdir. Bu depoda yalnızca indirmeler bulunur; kaynak kod yayımlanmamıştır. Uygulamaları değiştirme, yeniden paketleme, satma ya da dağıtma, başka bir yerde (uygulama mağazaları dahil) yayımlama izni verilmez.
