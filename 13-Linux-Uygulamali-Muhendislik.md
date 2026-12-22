# Linux uygulamalı mühendislik yolu

Bu depo Linux'un tarihini ve temel işletim sistemi kavramlarını açıklar. Komut satırında üretim yapma, sistem yönetimi ve yazılım geliştirme çalışmaları için ayrı bir uygulama laboratuvarı hazırlanmıştır:

**[Ergin Linux Lab — 15 modüllük Türkçe eğitim programı](https://github.com/eerrgin/ergin-linux-lab/tree/main/egitim)**

## İlgili uzmanlık depoları

- [Ergin Süreç Omurgası](https://github.com/eerrgin/ergin-surec-omurgasi): Linux `/proc` süreç ölçümleri.
- [Ergin ELF Defteri](https://github.com/eerrgin/ergin-elf-defteri): ELF başlığını salt okunur inceleme.
- [Ergin Bellek Alanı](https://github.com/eerrgin/ergin-bellek-alani): C arena allocator, hizalama ve bellek ömrü.
- [OS-Atlas Linux](https://github.com/eerrgin/OS-Atlas/tree/main/docs/03-linux): mimari karşılaştırma.
- [Kodların Derin Analizi — Linux](https://github.com/eerrgin/Kodlarin-Derin-Analizi/blob/main/systems/linux.md): çekirdek mimarisi ve kaynak kodu okuma.

## Öğrenme seviyeleri

### 1. Temel kullanım
- Terminal, kabuk ve komut ayrımı
- Mutlak/göreli yollar ve dosya ağacı
- Dosya oluşturma, kopyalama, arama ve metin görüntüleme
- Yardım sayfaları ve komut dönüş kodları

### 2. Orta seviye kullanıcı
- Standart giriş/çıkış, pipe ve yönlendirme
- Kullanıcı, grup, izin bitleri, umask ve ACL
- Süreçler, sinyaller ve servis günlükleri
- Paket yöneticisi, depo ve imza doğrulama

### 3. İleri kullanıcı ve sistem yöneticisi
- systemd unit ve journal inceleme
- Disk, bölüm, dosya sistemi, mount ve yedek
- IP, DNS, rota, TCP/UDP, SSH ve TLS
- En az ayrıcalık, güvenli güncelleme ve olay müdahalesi

### 4. Linux üzerinde yazılım geliştirici
- Bash betikleri: quoting, hata kodları, trap, test
- Python CLI araçları: argparse, pathlib, subprocess, unittest
- C programları: derleme, uyarılar, bellek ve dosya tanıtıcıları
- Git, Make, GDB, strace ve otomatik test

### 5. Sistem ve platform mühendisi
- Sistem çağrıları, kullanıcı alanı ve kernel alanı
- Namespaces, cgroups, rootless konteynerler
- eBPF ve perf ile gözlem
- CI, SBOM, imza, provenance ve tekrarlanabilir derleme

## İlk güvenli gözlem

```sh
cat /etc/os-release
uname -r
id
findmnt /
df -hT
free -h
ps -eo pid,ppid,comm,%cpu,%mem --sort=-%cpu | head
```

Bu komutlar sistemin mevcut durumunu okur. Çıktıda kullanıcı adı, host bilgisi veya özel ağ ayrıntıları bulunabilir; herkese açık paylaşmadan önce temizle.

## Öğrenme ilkesi

Her komutu yalnızca çalıştırma; önce ne yaptığını, hangi yetkiyle çalıştığını, neyi değiştirdiğini ve hata durumunda nasıl geri alınacağını açıkla. Disk biçimlendirme, bootloader, firewall ve çekirdek modülü denemelerini yalnızca geri alınabilir sanal makinede yap.

## Lisans ve özgünlük

Bu eğitim köprüsü özgün olarak yazılmıştır. Bu depodaki özgün eğitim metinleri CC BY 4.0, özgün kod örnekleri MIT lisansı altındadır. Harici belgeler kopyalanmaz; doğrulama için bağlantı verilir. Üçüncü taraf materyallerin kendi lisansları geçerlidir.
