# Bilişim Kulübü Web Sunucusu

- **Hazırlayan:** ADIN SOYADIN
- **Sunucu Portu:** 8043

## Yapılan Adımlar

1. **Makineyi Tanıma:** `free`, `df`, `nproc` ve `ip` komutları ile sistemin bellek, disk, çekirdek ve ağ arayüzü bilgilerini inceleyip kaydettim.
2. **Kulüp Klasörü ve İzinler:** `kulup` grubunu oluşturup kullanıcımı ekledim; `/srv/kulup` dizinini açarak grup üyelerinin yazabileceği (`775`) şekilde yetkilendirdim.
3. **Web Sunucusu (Nginx):** Nginx kurulumunu yaptım, varsayılan ayar dosyasından portu `8043` ve kök dizini `/srv/kulup` olarak güncelleyip servisi başlattım.
4. **Duyuru Betiği ve Cron:** `duyurular.txt` satırlarını sayıp dinamik `index.html` üreten `duyuru.sh` betiğini tamamladım ve `cron` ile 5 dakikada bir otomatik çalışacak şekilde ayarladım.
5. **Ağ Kontrolü:** `ss` ile 8043 portunun dinlendiğini, `curl -I` ve tarayıcı ile sunucunun `200 OK` yanıtı verdiğini doğruladım.
6. **Günlük (Log) İnceleme:** `journalctl` ve Nginx `access.log` kayıtlarının son satırlarını inceleyerek gelen isteklerin durum kodlarını ve zamanlarını kontrol ettim.
7. **Yedekleme:** `/srv/kulup` dizinini `tar` komutuyla tarih damgalı `.tar.gz` arşivi olarak `~/yedek` altına yedekledim ve içeriğini listeledim.

## Yapay Zekâ Kullanımı

Adımların mantığını kavramak, komut parametrelerinin işlevlerini öğrenmek ve hata ayıklama süreçlerinde destek almak amacıyla yapay zekâdan yararlandım; tüm komutları kendi ortamımda çalıştırıp çıktılarını inceledim.
