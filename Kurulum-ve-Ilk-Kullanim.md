# Kurulum ve İlk Kullanım

## Gerekenler

- **Windows 10 (1809 veya üstü) ya da Windows 11, 64-bit**
- **Microsoft Edge WebView2.** Windows 11'de ve güncel Windows 10'da zaten yüklüdür.
- **Yönetici izni.** peepDPI açılırken Windows bu izni ister, çünkü peepDPI ağ bağlantınızla çalışabilmek için ona ihtiyaç duyar.

---

## Hangi dosyayı indirmeliyim?

**[Son sürüm sayfasına](https://github.com/peepDPI/peepDPI-Turkey/releases/latest)** gidin.

1. **`peepDPI_<sürüm>_x64-setup.exe`** (önerilen)
   - peepDPI'ı `Program Files\peepDPI` klasörüne kurar; Başlat Menüsü ve masaüstü kısayolları ekler.
   - Daha sonra kendini güncelleyebilir ve tüm ayarlarınızı korur.
2. **`peepDPI_<sürüm>_x64_portable.zip`**
   - Kurulum gerekmez: istediğiniz klasöre çıkarıp `peepdpi.exe`'yi yönetici olarak çalıştırın.

Her iki durumda da ayarlarınız `%APPDATA%\peepDPI` klasöründe saklanır.

> peepDPI'ı yalnızca resmi GitHub sayfasından veya [peepdpi.com](https://peepdpi.com) adresinden indirin.

### İsteğe bağlı: indirdiğiniz dosyanın orijinal olduğunu kontrol edin

Her sürümle birlikte bir `SHA256SUMS.txt` dosyası yayımlanır. İndirilenler klasöründe PowerShell açıp şunu çalıştırın:

```powershell
Get-FileHash .\peepDPI_1.1.0_x64-setup.exe -Algorithm SHA256
```

Çıkan kod, `SHA256SUMS.txt` içindeki ilgili satırla aynı olmalıdır.

---

## İlk açılış: 3 adımlı karşılama sihirbazı

peepDPI'ı ilk kez açtığınızda kısa bir sihirbaz bağlanmanıza yardım eder:

1. **İzinler ve tema:** peepDPI'ın yönetici iznine sahip olduğunu kontrol eder; açık, koyu veya sistem temasını seçmenizi sağlar.
2. **Profil seçimi:** bir profili kendiniz seçin ya da **En İyi Profili Bul**'a basın, uygulama profilleri deneyip sizin için seçsin.
3. **Son tercihler:** isterseniz peepDPI Windows ile başlasın, açılınca otomatik bağlansın ve şifreli DNS açılsın (Windows 11). Ardından **Tamamla ve Bağlan**'a basın.

Sihirbazı istediğiniz zaman **Ayarlar → Genel & Yedek** bölümünden tekrar açabilirsiniz.

Sonrasında Kontrol Panelindeki **Bağlan** düğmesiyle istediğiniz zaman bağlanabilirsiniz.

---

## peepDPI'ı çalıştırmanın iki yolu

| | Normal mod (önerilen) | Windows Servisi |
| :--- | :--- | :--- |
| **Nasıl çalışır?** | Sistem tepsisinde çalışır; ikon bağlı olup olmadığınızı gösterir | Uygulamayı kapatsanız bile arka planda çalışmaya devam eder |
| **Kendi kendine toparlanır** | ✅ Durursa yeniden başlar, uykudan sonra veya ağ değişince yeniden bağlanır | Windows tarafından yönetilir |
| **Profil değiştirme** | Anında, tek tık | Birkaç saniye sürer (servis yeniden başlar) |
| **Klavye kısayolu (`Ctrl+Alt+P`)** | ✅ Her uygulamadan bağlan/kes | — |

Emin değilseniz normal modu kullanın.

---

## Güncellemeler

Yeni sürüm çıktığında peepDPI size haber verir. **Güncelle ve Yeniden Başlat**'a bastığınızda yeni sürüm indirilir, resmi doğrulama koduyla kontrol edilir, ayarlarınız korunarak kurulur ve peepDPI yeniden açılır. Kontrol başarısız olursa hiçbir şey kurulmaz.
