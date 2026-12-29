# PusulaDPI

İnternet sağlayıcılarının DPI (derin paket inceleme) ile engellediği siteleri açan Windows programı. GoodbyeDPI ile aynı işi yapar, üstüne Türkçe bir menü ekler. Tek dosyadır, kurulum gerektirmez.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="ekran-gece.png">
  <img src="ekran-gunduz.png" alt="PusulaDPI penceresi: solda açma kapama anahtarı olan pusula, sağda yöntem seçimi">
</picture>

## İndir

**[PusulaDPI.exe'yi indir](https://github.com/ZuRciu550/PusulaDPI/releases/latest/download/PusulaDPI.exe)**

Windows 10 (1903 ve sonrası) ya da Windows 11 gerekir, 64 bit (x64). Şimdiye kadar yalnızca Windows 11'de denendi.

Program imzasız olduğu için Windows ilk açılışta uyarı gösterebilir. İçindeki WinDivert sürücüsü ağ paketlerini değiştirdiğinden bazı antivirüsler de uyarabilir. İndirdiğiniz dosyanın özgün olduğunu, özetini [sürüm sayfasındaki](https://github.com/ZuRciu550/PusulaDPI/releases/latest) SHA-256 değeriyle karşılaştırarak doğrulayabilirsiniz:

```powershell
Get-FileHash .\PusulaDPI.exe
```

## Kullanım

1. Programı açın ve yönetici iznini onaylayın. Sürücü bu izin olmadan çalışmaz.
2. Pusulaya ya da **Aç** düğmesine basın. İğne kuzeyi gösterince koruma açıktır.
3. Bir site hâlâ açılmıyorsa **Yöntem** sekmesine adresini yazıp **Yöntem bul**'a basın. Program yöntemleri sırayla dener ve siteyi açan ilk yöntemi seçer.

GoodbyeDPI kullanıyorsanız program bunu fark eder ve tek düğmeyle geçiş yapar. **Ayarlar** sekmesinden geri dönebilirsiniz.

## Nasıl çalışır

- Siteye giden ilk isteği böler, parçaların sırasını değiştirir ve önüne sahte paket koyar. Böylece DPI cihazı site adını okuyamaz. Siteye ulaşan veri değişmez.
- Site adlarını şifreli DNS ile Cloudflare'a ya da Google'a sorar. İkisi de yanıt vermezse Yandex'in şifresiz sunucusuna geçer. **DNS** sekmesinden tek bir sunucu seçebilir ya da bu özelliği kapatabilirsiniz.
- İsterseniz yalnızca listelediğiniz sitelere uygulanır.

## Bilmeniz gerekenler

- VPN değildir. IP adresinizi gizlemez, doğrudan IP adresinden engellenmiş siteleri açamaz.
- Hangi yöntemin işe yaradığı internet sağlayıcınıza göre değişir.
- Bazı oyunların hile koruması WinDivert sürücüsüyle uyumsuz olabilir. Sorun yaşarsanız PusulaDPI'yi kapatın ve bilgisayarı yeniden başlatın.
- Kullanım verisi toplamaz. Günlük yalnızca bellekte durur ve program kapanınca silinir.
- Kaynak kodu paylaşılmamaktadır.

## Kaldırma

1. **Ayarlar** sekmesinde "Windows ile birlikte başlat"ı kapatın. GoodbyeDPI'den geçtiyseniz oradan geri dönün.
2. Bildirim alanındaki simgeye sağ tıklayıp **Çık**'ı seçin ve bilgisayarı yeniden başlatın.
3. `PusulaDPI.exe` dosyasını, `C:\Program Files\PusulaDPI` ve `%APPDATA%\PusulaDPI` klasörlerini silin.

## Lisans

© 2026 VelocityHUB. Ücretsiz kullanabilirsiniz, izinsiz değiştiremezsiniz. Koşullar: [LICENSE.txt](LICENSE.txt).

PusulaDPI, LGPLv3 lisanslı [WinDivert 2.2.0](https://github.com/basil00/WinDivert/tree/v2.2.0) kütüphanesini kullanır ve yöntemlerinde [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI)'yi örnek alır. Lisans metinleri ve kendi WinDivert derlemenizi kullanmanın yolu: [UCUNCU-TARAF-LISANSLARI.txt](UCUNCU-TARAF-LISANSLARI.txt).
