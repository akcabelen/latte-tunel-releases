# Latte Tünel — sürüm dağıtımı

Bu depo **herkese açıktır**. Amacı kaynak kodu barındırmak değil; **Latte Tünel** Windows kurulum dosyalarını yayınlamak ve uygulamanın **otomatik güncelleme** kanalını beslemektir.

Kaynak kod (gizli): [`akcabelen/latte-tunel`](https://github.com/akcabelen/latte-tunel)

Ürün ailesi: [Latte Yazılım](https://latteyazilim.com.tr) · panel: [Latte Akıllı Pano](https://pano.latteyazilim.com.tr)

---

## Latte Tünel nedir?

Latte Tünel, müşteri bilgisayarında çalışan küçük bir Windows uygulamasıdır (sistem tepsisi / tray). Akınsoft Wolvox veritabanını (MS SQL veya Firebird) güvenli bir HTTPS köprüsüyle Latte ürünlerine bağlar.

- Statik IP veya modem port açma gerekmez.
- Müşteriye Cloudflare tünel kodu yapıştırılmaz; panel hesabıyla giriş yeterlidir.
- İlk entegrasyon: **Latte Akıllı Pano**. Aynı exe ileride diğer Latte ürünlerinde de kullanılabilir.

---

## Hangi dosyayı indirmeliyim?

[Releases](https://github.com/akcabelen/latte-tunel-releases/releases) sayfasındaki en son sürümü açın.

| Dosya | Ne zaman |
|---|---|
| `Latte-Tunel-x.y.z-x64.exe` | Modern 64 bit Windows (çoğu bilgisayar) |
| `Latte-Tunel-x.y.z-ia32.exe` | Eski / 32 bit Windows |
| `Latte-Tunel-x.y.z.exe` | Tek kurulumda hem x64 hem ia32 (evrensel) |

Kurulum sihirbazını tamamlayın. İsterseniz “Otomatik başlat”ı açık bırakın; Windows açılınca Tünel tepside hazır olur.

---

## Kurulum sonrası (kısa)

1. [Akıllı Pano](https://pano.latteyazilim.com.tr) hesabınızda **Ayarlar → Yeni bağlantı → Köprü** kaydı olsun.
2. Latte Tünel’de **aynı e-posta / şifre** ile giriş yapın.
3. Tray ikonundaki nokta **yeşil** olunca köprü bağlıdır.
4. Bu bilgisayardaki Wolvox veritabanını seçin (otomatik liste veya elle MS SQL / Firebird).

Ayrıntılı müşteri / DNS / tünel playbook’u pano reposundadır (`docs/LATTE_TUNEL_PANO_YENI_MUSTERI.md`).

---

## Otomatik güncelleme

Latte Tünel, bu herkese açık depodaki **GitHub Releases** kanalını dinler (`electron-updater`).

- Yeni sürüm yayınlandığında uygulama uygun zamanda güncellemeyi görür.
- İndirme bu public release varlıklarından yapılır; gizli kaynak deposuna erişim gerekmez.
- Güncelleme dosyaları: kurulum `.exe`, `.blockmap` ve `latest.yml` (meta).

Manuel güncelleme için yine bu sayfadan yeni kurulum dosyasını çalıştırmanız yeterlidir (üzerine kurulum).

---

## Sürümler nasıl yayınlanır? (Latte ekibi)

1. Kaynak depoda `npm run release:win` (Electron **43.x**, x64 + ia32, `npmRebuild=false`).
2. Çıktılar `release/Latte-Tunel-<sürüm>-*.exe` (+ `.blockmap`, `latest.yml`).
3. Bu depoya **GitHub Release** olarak yüklenir (`vX.Y.Z` etiketi, Türkçe sürüm notları).
4. Kaynak `latte-tunel` private kalır; dağıtım yalnızca buradan yapılır.

---

## Güvenlik ve gizlilik

- Bu depoda **kaynak kod, müşteri verisi, tünel token’ı veya panel şifresi yoktur**.
- Yalnızca imzasız (şu an kod imzası yok) kurulum paketleri ve güncelleme meta verisi vardır.
- İndirdiğiniz dosyanın bu GitHub hesabının **Releases** sekmesinden geldiğini doğrulayın.

---

## Destek

- E-posta: [info@latteyazilim.com.tr](mailto:info@latteyazilim.com.tr)
- WhatsApp: [+90 547 200 00 67](https://wa.me/905472000067)
- Panel: [https://pano.latteyazilim.com.tr](https://pano.latteyazilim.com.tr)

© Latte Yazılım
