 BSAT Kulüp Sunucusu

**Ad Soyad:** Berat Can
**Port:** 8026

## Adımlar

**Adım 1 — Makine:** free, df, nproc ve ip komutlarıyla makineye baktım. WSL'e 15 GiB bellek ayrılmış, 20 mantıksal işlemci var, diskin %1'i dolu, IP adresim 95.2.15.63.

**Adım 2 — Klasör:** kulup grubunu açıp kendimi ekledim, /srv/kulup klasörünün sahibini ben, grubunu kulup yaptım. İzni 775 verdim: ben ve grup yazabiliyoruz, diğerleri (Nginx dahil) yalnızca okuyup girebiliyor.

**Adım 3 — Nginx:** Nginx'i apt ile kurdum, ayar dosyasında iki listen satırını 8026'ya, root satırını /srv/kulup'a çevirdim. nginx -t ile sözdizimini denetledikten sonra restart ile yeni ayarı yükledim, enable ile açılışta başlamasını sağladım.

**Adım 4 — Betik ve cron:** duyuru.sh, duyurular.txt'deki her satırı bir liste maddesi yapıp index.html'i üretiyor. Satır sayısını cat ile wc -l'i boruyla bağlayarak buldum, çünkü wc -l dosya adını da yazıyordu. Betiği cron'a her 5 dakikada bir, tam yoluyla koydum.

**Adım 5 — Ağ:** ss -tln ile Nginx'in 8026'yı hem IPv4 hem IPv6'da dinlediğini gördüm. curl -I ile istek attım ve 200 OK aldım. Yanıttaki Last-Modified saati, sayfayı cron'un yenilediğini gösterdi.

**Adım 6 — Günlükler:** journalctl'de restart'ın durdurma ve başlatma satırlarını gördüm. Erişim günlüğünde isteklerin ::1'den (localhost) geldiğini, tarayıcının favicon için 404 aldığını, sayfa değişmeyince 304 döndüğünü gördüm.

**Adım 7 — Yedek:** /srv/kulup klasörünü tar ile tarihli bir .tar.gz arşivine yedekledim ve tar -tzf ile açmadan içini listeleyerek doğruladım.

## Karşılaştığım sorunlar
- Bulunduğum ağ SSH'nin 22. portunu engelliyordu. nc ile 22'nin zaman aşımına uğradığını, 443'ün açık olduğunu gördüm ve ~/.ssh/config'e GitHub'ı ssh.github.com:443 üzerinden kullanan bir kayıt ekledim.
- wc -l 5 satır sayıyordu; dosyanın sonunda boş bir satır olduğunu cat -A ile buldum ve sildim.

## Yapay zekâ kullanımı
Claude'u kullandım. Yapay zekâ aracıma konuyu öğrenerek ilerlemek istediğimi özellikle belirttim ve ödevi adım adım tamamladım. WSL kurulumunda, komutların ve seçeneklerinin ne yaptığını öğrenmekte, her adımın çıktısını yorumlamakta ve SSH bağlantı sorununu teşhis etmekte yardım aldım. Komutları kendim çalıştırdım, çıktıları kendim okudum, duyuruları kendim yazdım.
