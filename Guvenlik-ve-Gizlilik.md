# Güvenlik ve Gizlilik

## Takip yok

- peepDPI'da analitik, takip, reklam veya arka planda "eve haber veren" bağlantılar yoktur.
- Ayarlarınız, profilleriniz ve listeleriniz yalnızca bilgisayarınızda, `%APPDATA%\peepDPI` klasöründe saklanır.
- **İSS'mi Algıla** ve **DNS hız testi** yalnızca siz tıkladığınızda internete bağlanır. IP adresiniz kaydedilmez.

---

## Güvenilir güncellemeler

peepDPI güncellemeleri kontrol ederken veya kurarken:

1. Yalnızca GitHub'daki resmi peepDPI sürüm sayfasına sorar.
2. Yalnızca `github.com/peepDPI/peepDPI-Turkey/releases/download/…` adresinden dosya indirir.
3. Kurmadan önce indirilen dosyayı, sürümle birlikte yayımlanan resmi `SHA256SUMS.txt` ile karşılaştırır. **v1.1.0'dan itibaren** bu dosya eksikse, okunamıyorsa veya eşleşmiyorsa güncelleme iptal edilir ve hiçbir şey kurulmaz.

---

## Hata raporları gizli kalır

- Raporlar uygulama içindeki **Hata Bildir** menüsünden oluşturulur ve tarayıcınızda önceden doldurulmuş bir form olarak açılır; siz göndermeden hiçbir şey gönderilmez.
- Tanı bilgileri ve loglar **varsayılan olarak kapalıdır**; yalnızca siz seçerseniz eklenir.
- Dosya yollarındaki Windows kullanıcı adınız (`C:\Users\<Ad>\…`) otomatik olarak `C:\Users\<USER>\…` ile değiştirilir.

---

## Sisteminizde yalnızca siz istediğinizde değişiklik

- **Windows Defender Dışlama Yardımcısı** yalnızca peepDPI'ın kendi doğrulanmış klasörünü ekler ve her zaman önce sorar.
- **Şifreli DNS** ve **Acil Ağ Kurtarma** yalnızca siz başlattığınızda çalışır.

---

## Açık kaynak bileşenler

peepDPI şu açık kaynak bileşenleri değiştirmeden ve kendi lisanslarıyla içerir:
- **GoodbyeDPI**: Apache License 2.0
- **WinDivert 2.2**: GNU LGPL v3.0
- **uthash / getline**: BSD / serbest lisanslar

Ayrıntılar için [THIRD_PARTY_LICENSES.md](https://github.com/peepDPI/peepDPI-Turkey/blob/main/THIRD_PARTY_LICENSES.md) ve [SECURITY.md](https://github.com/peepDPI/peepDPI-Turkey/blob/main/SECURITY.md) dosyalarına bakın. Bir güvenlik sorununu gizli olarak bildirmek için [bu formu](https://github.com/peepDPI/peepDPI-Turkey/security/advisories/new) kullanın.
