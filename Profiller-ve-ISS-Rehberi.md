# Profil Seçimi

*Profil*, peepDPI'a sağlayıcınızın engelini nasıl aşacağını söyleyen ayarlar bütünüdür. Her sağlayıcı farklı yöntemle engellediği için peepDPI **7 hazır profille** gelir ve kendi profillerinizi oluşturmanıza izin verir.

**En kolay yol:** varsayılan profili kullanın; bir site hâlâ açılmıyorsa **Otomatik Test**'i çalıştırın (aşağıda) ve uygulama sizin için seçsin.

---

## Hazır profiller

| Profil | Ne zaman denemeli? |
| :--- | :--- |
| **Standart Türkiye** *(varsayılan)* | Türk Telekom, TurkNet, Vodafone, Kablonet ve çoğu sağlayıcı için ilk tercih |
| **Alternatif 1 — Superonline (TTL 3)** | Superonline kullanıyorsanız ve DNS'i kendiniz ayarladıysanız |
| **Alternatif 2 — Superonline (TTL Yok)** | Diğer profillerde bazı siteler yavaş açılıyorsa (DNS'i kendiniz ayarlamalısınız) |
| **Alternatif 3 — Superonline (TTL 3 + DNS)** | Superonline için Alternatif 1'in DNS ayarı gerektirmeyen hali |
| **Alternatif 4 — Superonline (TTL Yok + DNS)** | Superonline'da dengeli seçenek; yavaşlık yapmaz, DNS ayarı gerektirmez |
| **Alternatif 5 — Agresif Mod (-9 + DNS)** | Diğer profiller engeli aşamıyorsa |
| **Alternatif 6 — Agresif Mod (-9)** | Alternatif 5'in DNS içermeyen hali (DNS'i kendiniz ayarlamalısınız) |

"DNS'i kendiniz ayarlayın" yazan profillerde **Adaptör DNS** ekranından bir DNS seçin; bkz. [Blacklist ve DNS](Blacklist-ve-DNS).

<details>
<summary>Teknik ayrıntılar (ileri düzey kullanıcılar için)</summary>

| Profil | GoodbyeDPI parametreleri | Dahili DNS |
| :--- | :--- | :---: |
| Standart Türkiye | `-5 --set-ttl 5` | Var |
| Alternatif 1 | `--set-ttl 3` | Yok |
| Alternatif 2 | `-5` | Yok |
| Alternatif 3 | `--set-ttl 3` | Var |
| Alternatif 4 | `-5` | Var |
| Alternatif 5 | `-9` | Var |
| Alternatif 6 | `-9` | Yok |
</details>

---

## İSS'mi Algıla

**Kontrol Paneli**'nde **İSS'mi Algıla**'ya basın. peepDPI hangi internet sağlayıcısını kullandığınızı öğrenir ve iyi bir başlangıç profili önerir; kullanmak için **Uygula & Bağlan**'a basın.

Bu yalnızca siz tıkladığınızda olur. IP adresiniz kaydedilmez.

---

## Otomatik Test: uygulama sizin için seçsin

1. Sol menüden **Otomatik Test**'i açın.
2. Önemsediğiniz siteleri seçin (Discord, Roblox, Pastebin, YouTube, GitHub) veya kendi sitelerinizi ekleyin.
3. Kendi profilleriniz varsa **Özel profillerimi de teste dahil et**'i işaretleyin ve testi başlatın.
4. peepDPI her profili dener; kaç sitenin açıldığına ve ne kadar hızlı olduğuna göre sıralar. Kazananı tek tıkla uygulayın.

---

## Özel profiller

İleri düzey kullanıcılar **Profiller & DNS → Özel Parametreler** sekmesinden kendi GoodbyeDPI ayarlarıyla profil oluşturabilir ve dahili DNS'in kullanılıp kullanılmayacağını seçebilir. peepDPI özel ayarları kullanmadan önce güvenlik açısından kontrol eder. Oluşturduğunuz profiller sistem tepsisindeki menüde de görünür.
