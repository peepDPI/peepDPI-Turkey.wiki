# Blacklist ve DNS

## Site Listesi (Blacklist): peepDPI'ı yalnızca bazı sitelerde kullanın

Normalde peepDPI tüm bağlantılarınızda çalışır. Yalnızca belirli sitelerde çalışmasını, banka, e-Devlet ve yerel sitelere hiç dokunmamasını isterseniz **Site Listesi**'ni kullanın:

1. **Profiller & DNS → Site Listesi** bölümüne gidin.
2. Site Listesi'ni açın.
3. Hazır paketleri ekleyin (Discord, Roblox, Pastebin, medya siteleri, Steam & Epic, YouTube & Twitch, Spotify, Telegram, Reddit) veya kendi sitelerinizi yazın.
4. Bu kadar: peepDPI artık yalnızca listenizdeki sitelerde çalışır.

Listenizi `.txt` dosyası olarak kaydedebilir, bir dosyadan yükleyebilir veya internette yayımlanan bir listeyle güncel tutabilirsiniz.

---

## Dahili DNS

*DNS*, bilgisayarınızın bir sitenin adresini bulma yöntemidir. Türkiye'de bazı engeller DNS üzerinden yapılır. "+ DNS" yazan profiller DNS'i peepDPI'ın içinden yönlendirir, böylece Windows ayarlarına dokunmanız gerekmez.

**Profiller & DNS → Dahili DNS** sekmesinden hangi DNS'in kullanılacağını seçebilirsiniz:
- **Yandex DNS (port 1253)**: varsayılan; 53 portunun engellendiği hatlarda bile çalışır
- **Cloudflare**, **Google**, **AdGuard** veya kendi DNS sunucunuz

---

## DNS hız testi

1. **Adaptör DNS** ekranında **DNS Hız Testi** sekmesini açıp **DNS Hız Testini Başlat**'a basın.
2. peepDPI Yandex, Cloudflare, Google, AdGuard ve Quad9'u ölçer ve en hızlıdan başlayarak listeler.
3. Her birinin yanından nasıl kullanacağınızı seçin:
   - **DoH Uygula**: Windows 11'de şifreli DNS olarak kullan (önerilen)
   - **Adaptöre Uygula**: Wi-Fi veya Ethernet bağlantınızda normal DNS olarak kullan
   - **Dahili DNS Yap**: yalnızca peepDPI içinde kullan

---

## Windows 11'de şifreli DNS (DoH)

Şifreli DNS ile sağlayıcınız hangi siteleri aradığınızı göremez. peepDPI, Windows 11'in kendi yerleşik şifreli DNS özelliğini açar; ek bir şey kurulmaz. Seçenekler:

- **Cloudflare** (`1.1.1.1` / `1.0.0.1`)
- **Google** (`8.8.8.8` / `8.8.4.4`)
- **AdGuard** (`94.140.14.14` / `94.140.15.15`)
- **Quad9** (`9.9.9.9` / `149.112.112.112`)

Eski ayarlarınıza dönmek için aynı ekrandaki **Otomatiğe Sıfırla (DHCP)** ve **DNS Önbelleği Temizle** düğmelerini kullanın.

> **İpucu:** Dahili DNS içermeyen profilleri (Alternatif 1, 2 ve 6) kullanıyorsanız burada bir DNS seçmeniz gerekir.
