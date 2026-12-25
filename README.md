# FTMGate

**Yaesu FTM-400 için APRS iGate ve digipeater.** Windows masaüstü programı ve Raspberry Pi 3B imajı.
Hazırlayan: **TA2BI - Murat ÖZ (DARD81)**

![FTMGate paneli](ekran-goruntuleri/panel.png)

FTM-400'ün duyduğu APRS paketlerini **SCU-56** (ya da SCU-20) USB kablosundan okur, internete (APRS-IS) iletir; istasyonları
harita, pusula ve listede gösterir. Yayın bağlantısı eklenirse digipeater olarak da çalışır.

> APRS-IS'e paket vermek ve telsizden yayın yapmak için geçerli bir amatör telsiz belgesi ve çağrı işareti gerekir.

## Kullanıcı kılavuzu

[**FTMGate Kullanıcı Kılavuzu (PDF)**](FTMGate-Kullanici-Kilavuzu.pdf): kurulum, telsiz ayarları, bütün sayfalar, digipeater bağlantısı,
Raspberry Pi ve sorun giderme.

## İndirme

[**Son sürüm**](https://github.com/mozbey/FTMGate/releases/latest)

| Dosya | Ne için |
|---|---|
| `FTMGate-Kurulum-*.exe` | **Windows 10/11 kurulum programı** (64 bit, önerilen) |
| `FTMGate-*-tasinabilir.zip` | Windows, kurulumsuz: zip'i açıp `FTMGate.exe`'yi çalıştırın |
| `ftmgate-pi3b-*.img.xz` | **Raspberry Pi 3B** SD kart imajı |
| `KURULUM.txt` | Raspberry Pi kurulum adımları |
| `SHA256SUMS.txt` | Dosyaların doğrulama özetleri |

`latest.json`, `latest.json.sig` ve `ftmgate-pi-*.tar.gz` dosyalarını program güncelleme için kendisi kullanır.

Kurulum programı dijital sertifikayla imzalı değildir; Windows "bilinmeyen yayımcı" uyarısı gösterebilir
(**Ek bilgi → Yine de çalıştır**).

## Özellikler

- **iGate:** telsizden duyulan paketleri APRS-IS'e iletir. İletilmeyen her paketin nedenini gösterir.
- **Digipeater:** WIDE1-1 (yardımcı) ya da WIDEn-N, yinelenen paket denetimi, gecikmeli (viscous) çalışma, çağrı filtreleri.
- **İnternetten telsize:** yalnız yakında duyulan istasyonlara yazılan mesajlar.
- **Harita, pusula, istasyon listesi, 24 saatlik kapsama grafiği.**
- **Mesajlaşma:** onaylı (✓✓) mesajlar, otomatik yineleme, bültenler.
- **AselGate Ekran:** [AselGate Ekran](https://github.com/mozbey/AselGateEkran) aynı bilgisayarda ya da ağdaki tablette bu programa bağlanır (8088 portu).
- **Güncelleme:** yeni sürümü GitHub'dan bulur, imzasını doğrular ve tek tıkla kurar.
- Windows'ta saatin yanında çalışmaya devam eder; Raspberry Pi'de web panelinden yönetilir.

## Telsiz ayarları (FTM-400)

| Menü | Değer |
|---|---|
| SETUP › APRS › APRS MODEM | ON |
| SETUP › DATA › COM PORT SETTING › SPEED | 9600 |
| SETUP › DATA › COM PORT SETTING › OUTPUT | PACKET |
| SETUP › DATA › DATA SPEED › APRS | 1200 bps |
| APRS bandının frekansı | 144.800 MHz |

## Digipeater için ek bağlantı gerekir

**SCU-56 ve SCU-20 yalnız alım yapar, telsizi yayına geçiremez.** Bu kabloyla iGate eksiksiz çalışır; digipeater ve telsizden
mesaj için telsize ses ve PTT veren bir yol gerekir:

- **Yaesu CT-163** kablosu (telsizin DATA girişini PC seri hattı ve 6 pinli ses/PTT ucuna ayırır) + USB ses arabirimi (Digirig, SignaLink vb.), ya da
- KISS TNC ya da Direwolf.

Bağladıktan sonra **Ayarlar › Verici** bölümünden seçilir.

## Raspberry Pi 3B

1. İmajı Raspberry Pi Imager ("Özel imaj kullan") ya da balenaEtcher ile en az 8 GB karta yazın.
2. Ağ kablosu takın. Kablo yoksa cihaz yaklaşık 1 dakika sonra **FTMGate-Kurulum** Wi-Fi ağını açar (parola `ftmgate400`, adres `http://192.168.50.1`).
3. Paneli açın: `http://ftmgate.local`. İlk girişte panel şifresini **hemen** belirleyin.

## Denenenler

- FTM-400'den alım (SCU-56, Windows) ve APRS-IS'e iletim gerçek telsizle denendi.
- Yayın katmanı yazılım testlerinde doğrulandı; **telsizle havada denenmedi.**
- Raspberry Pi imajı sanal Raspberry Pi 3B'de denendi; **gerçek kartta henüz denenmedi.**

Sonuçlarınızı ve sorunları [Issues](https://github.com/mozbey/FTMGate/issues) sayfasına yazabilirsiniz.

## Ekran görüntüleri

Görüntülerdeki istasyonlar, mesajlar ve sürüm notları örnek veridir.

| | |
|---|---|
| ![Harita](ekran-goruntuleri/harita.png) | ![Paketler](ekran-goruntuleri/paketler.png) |
| ![İstasyonlar](ekran-goruntuleri/istasyonlar.png) | ![Mesajlar](ekran-goruntuleri/mesajlar.png) |
| ![Kapsama](ekran-goruntuleri/kapsama-koyu.png) | ![Verici ayarları](ekran-goruntuleri/ayarlar-verici.png) |
| ![Güncelleme](ekran-goruntuleri/guncelleme.png) | ![Koyu tema](ekran-goruntuleri/panel-koyu.png) |

<img src="ekran-goruntuleri/telefon.png" alt="Telefonda panel" width="280">

## Lisans

© 2026 Murat ÖZ (TA2BI) - DARD81. FTMGate [**CC BY-ND 4.0**](LICENSE) (Atıf-Türetilemez) ile dağıtılır:

- Ücretsiz kullanabilir, kopyalayabilir ve paylaşabilirsiniz.
- Paylaşırken **"FTMGate - TA2BI Murat ÖZ (DARD81)"** adını ve bu sayfanın bağlantısını belirtmelisiniz.
- Değiştirilmiş sürümünü dağıtamazsınız.

Program açık kaynak değildir, yalnız kurulum dosyaları yayımlanır. İçindeki üçüncü taraf yazılımlar kendi lisanslarıyla gelir:
[HARICI-LISANSLAR.txt](HARICI-LISANSLAR.txt). Yazılım "olduğu gibi" sunulur, garanti verilmez.
