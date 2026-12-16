# Sorun Giderme ve SSS

### peepDPI bir VPN mi? İnternetimi yavaşlatır veya ping'imi artırır mı?
**Hayır.** peepDPI trafiğinizi başka bir sunucuya göndermez. Her şey kendi bilgisayarınızda olur; hızınız ve ping'iniz değişmez.

### Antivirüsüm veya Windows Defender peepDPI için uyarı veriyor.
peepDPI, dijital olarak imzalı, açık kaynaklı ve yaygın kullanılan **WinDivert** ağ sürücüsünü kullanır. Ağ trafiğiyle çalıştığı için bazı antivirüsler onu yanlışlıkla işaretleyebilir.
- peepDPI'ın tüm dosyaları ve kaynak kodu GitHub'da incelenebilir.
- **Tanı & Loglar → Kurtarma & Güvenlik** sekmesindeki **Windows Defender Dışlama Yardımcısı**, peepDPI'ın klasörünü Defender dışlamalarına ekleyebilir (ve geri kaldırabilir). Her zaman önce sorar.
- Başka bir antivirüs kullanıyorsanız `C:\Program Files\peepDPI` klasörünü, servis modunu kullanıyorsanız `C:\ProgramData\peepDPI` klasörünü istisnalara ekleyebilirsiniz.

### Kaspersky yüklü ve bağlansam da hiçbir şey değişmiyor.
Kaspersky, kapalı olsa bile peepDPI'ın kullandığı ağ sürücüsünü engelleyebilir. **Tanı & Loglar** Kaspersky'yi fark eder ve ekranın üstünde uyarı gösterir.

### Bilgisayar uykudan uyanınca veya ağ değişince çalışmayı bırakıyor.
**Ayarlar → Başlangıç & Kısayol** bölümünde **Uyku Modu & Ağ Değişikliğinde Otomatik Yenileme**'nin açık olduğundan emin olun. peepDPI kendiliğinden yeniden bağlanır.

### Bazı siteler yavaş açılıyor veya hiç açılmıyor.
- TTL içermeyen **Alternatif 2** veya **Alternatif 4** profilini deneyin ya da **Otomatik Test**'i çalıştırın. Bkz. [Profil Seçimi](Profiller-ve-ISS-Rehberi).
- Ya da **Site Listesi**'ni açıp peepDPI'ı yalnızca engelli sitelerde kullanın. Bkz. [Blacklist ve DNS](Blacklist-ve-DNS).

### Discord "Update failed" diyor veya ses "RTC Bağlanıyor"da takılıyor.
**Tanı & Loglar → Discord & Tarayıcı** sekmesini açın. Tek tıkla Discord onarımı ve Discord ses testi orada.

### Daha önce başka bir GoodbyeDPI kullandım, çakışıyor.
**Tanı & Loglar** ekranının üstündeki **WinDivert Temizle** düğmesi eski GoodbyeDPI ve WinDivert servislerini tek tıkla kaldırır.

### Güncelleme "doğrulanamadı" diyor.
Güvenliğiniz için güncelleme iptal edildi ve hiçbir şey kurulmadı. Son sürümü [Releases sayfasından](https://github.com/peepDPI/peepDPI-Turkey/releases/latest) elle indirin.

---

## İnternetim çalışmıyor: Acil Ağ Kurtarma

Farklı ayarları denedikten sonra internetiniz takıldıysa:

1. **Tanı & Loglar** ekranında **Kurtarma & Güvenlik** sekmesini açın.
2. **Acil Ağ Kurtarmayı Başlat**'a basıp onaylayın.
3. peepDPI yaptığı her değişikliği 5 adımda geri alır:
   - peepDPI'ı durdurur
   - kuruluysa peepDPI Windows Servisini kaldırır
   - ağ sürücüsünü kaldırır
   - şifreli DNS'i kapatır ve bağlantınızı otomatik DNS'e döndürür
   - Windows DNS önbelleğini temizler

---

## Dil, kısayol ve yedekler

- **Dil (Türkçe / İngilizce):** sağ üstteki dünya simgesine tıklayın veya **Ayarlar → Görünüm & Dil** bölümüne gidin.
- **Klavye kısayolu:** bağlan/kes kısayolunu (varsayılan `Ctrl+Alt+P`) **Ayarlar → Başlangıç & Kısayol** bölümünden değiştirin.
- **Yedekle, geri yükle veya sıfırla:** tüm ayarlarınızı, özel profillerinizi ve listelerinizi tek bir dosyaya kaydedin, geri yükleyin ya da varsayılana dönün: **Ayarlar → Genel & Yedek**.

---

## Hâlâ çözülmedi mi?

Uygulama içindeki **Hata Bildir** menüsünü kullanın:
1. Sol menüden **Hata Bildir**'i açın.
2. Uygulama başlığı ve açıklamayı sizin yerinize hazırlar.
3. İsterseniz sistem bilgilerini ve logları ekleyin (varsayılan olarak kapalıdır).
4. **GitHub'da Hata Raporunu Aç**'a basın; rapor tarayıcınızda açılır, kontrol edip gönderirsiniz.
