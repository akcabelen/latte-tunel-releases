# Latte Tünel

**Latte Tünel**, işletme bilgisayarında çalışan küçük bir uygulamadır (sistem tepsisi / menü çubuğu). Akınsoft Wolvox veritabanınızı (MS SQL veya Firebird) güvenli bir bağlantıyla [Latte Akıllı Pano](https://pano.latteyazilim.com.tr) ve diğer Latte ürünlerine taşır.

- Sabit IP veya modemde port açmanız gerekmez.
- Tünel kodu yapıştırmanız gerekmez; Pano hesabınızla giriş yeterlidir.
- **Windows**, **macOS** ve **Linux / Raspberry Pi** için kurulum dosyaları bu depodadır.

Ürün sitesi: [latteyazilim.com.tr](https://www.latteyazilim.com.tr) · Panel: [pano.latteyazilim.com.tr](https://pano.latteyazilim.com.tr)

---

## Hangi dosyayı indirmeliyim?

En güncel sürüm: **[v0.1.6](https://github.com/akcabelen/latte-tunel-releases/releases/tag/v0.1.6)**  
Tüm sürümler: [Releases](https://github.com/akcabelen/latte-tunel-releases/releases)

### Windows
| Dosya | Ne zaman |
|---|---|
| [Latte-Tunel-0.1.6-x64.exe](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-x64.exe) | Modern 64 bit Windows (çoğu bilgisayar) |
| [Latte-Tunel-0.1.6-ia32.exe](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-ia32.exe) | Eski / 32 bit Windows |
| [Latte-Tunel-0.1.6.exe](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6.exe) | Tek kurulumda hem 64 hem 32 bit |

Kurulum sihirbazını tamamlayın. İsterseniz otomatik başlatı açık bırakın; Windows açılınca Tünel tepside hazır olur.

Windows bazen “bilinmeyen yayıncı” uyarısı gösterebilir (kod imzası henüz yok). Dosyanın bu sayfadaki **Releases** sekmesinden geldiğini kontrol edin.

### macOS
| Dosya | Ne zaman |
|---|---|
| [Latte-Tunel-0.1.6-mac-arm64.dmg](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-mac-arm64.dmg) | Apple Silicon (M1 / M2 / M3 / M4) |
| [Latte-Tunel-0.1.6-mac-x64.dmg](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-mac-x64.dmg) | Intel Mac |

İlk açılışta güvenlik uyarısı çıkabilir: dosyaya **sağ tıklayın → Aç**.  
İsterseniz [arm64 zip](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-mac-arm64.zip) veya [Intel zip](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-mac-x64.zip) de kullanabilirsiniz.

### Linux / Raspberry Pi
| Dosya | Ne zaman |
|---|---|
| [Latte-Tunel-0.1.6-linux-arm64.AppImage](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-linux-arm64.AppImage) | **Raspberry Pi 4/5 (64 bit OS) — önerilen** |
| [Latte-Tunel-0.1.6-linux-arm64.deb](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-linux-arm64.deb) | Pi / arm64 deb paketi |
| [Latte-Tunel-0.1.6-linux-x86_64.AppImage](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-linux-x86_64.AppImage) | Masaüstü Linux 64 bit |
| [Latte-Tunel-0.1.6-linux-amd64.deb](https://github.com/akcabelen/latte-tunel-releases/releases/download/v0.1.6/Latte-Tunel-0.1.6-linux-amd64.deb) | Masaüstü Linux deb (amd64) |

AppImage için: `chmod +x Latte-Tunel-0.1.6-linux-….AppImage` sonra dosyayı çalıştırın.  
Raspberry Pi için **64 bit** işletim sistemi gerekir (32 bit Pi paketi yok).

---

## Kurulum sonrası (kısa)

1. [Akıllı Pano](https://pano.latteyazilim.com.tr) hesabınızda **Ayarlar → bağlantı → Köprü** kaydı olsun.
2. Latte Tünel’de **aynı e-posta ve şifre** ile giriş yapın.
3. Durum göstergesi **yeşil** olunca köprü bağlıdır.
4. Bu bilgisayardaki Wolvox veritabanını seçin (otomatik liste veya elle MS SQL / Firebird).

Wolvox başka bir Windows PC’deyse, Tünel’deki sunucu alanına o bilgisayarın ağ IP’sini yazabilirsiniz.

---

## Otomatik güncelleme

Kurulu Latte Tünel, yeni sürümleri bu depodaki yayınlardan alabilir. Çoğu zaman elle bir şey yapmanız gerekmez; uygulama uygun zamanda güncellemeyi gösterir.

Manuel güncelleme için yukarıdaki tablodan yeni kurulum dosyasını indirip çalıştırmanız yeterlidir (üzerine kurulum).

---

## Güvenlik

- Bu depoda kaynak kod, müşteri verisi, tünel anahtarı veya panel şifresi **yoktur**.
- Yalnızca kurulum paketleri yayınlanır.
- İndirdiğiniz dosyanın bu GitHub hesabının **Releases** sekmesinden geldiğini doğrulayın.

---

## Destek

- E-posta: [info@latteyazilim.com.tr](mailto:info@latteyazilim.com.tr)
- WhatsApp: [+90 547 200 00 67](https://wa.me/905472000067?text=Merhaba%2C%20Latte%20T%C3%BCnel%20kurulum%20/%20g%C3%BCncelleme%20hakk%C4%B1nda%20yaz%C4%B1yorum.)
- Panel: [https://pano.latteyazilim.com.tr](https://pano.latteyazilim.com.tr)

© Latte Yazılım
