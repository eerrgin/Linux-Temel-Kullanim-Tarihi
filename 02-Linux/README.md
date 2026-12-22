# 2. Linux İşletim Sistemi

## Linux nedir?

**Linux**, 1991 yılında Linus Torvalds tarafından geliştirilmeye başlanan açık kaynaklı bir işletim sistemi çekirdeğidir. Günlük kullanımda “Linux” denildiğinde çoğunlukla Linux çekirdeğini, sistem araçlarını, kütüphaneleri, servisleri ve uygulamaları bir araya getiren bir **dağıtım** kastedilir.

Ubuntu, Fedora, Debian, Linux Mint ve openSUSE bu dağıtımlara örnektir. Dağıtımların masaüstü ortamları, paket yöneticileri, varsayılan yazılımları ve güncelleme politikaları farklı olabilir.

## Temel özellikleri

- **Açık kaynak:** Kaynak kodu incelenebilir, geliştirilebilir ve lisans koşullarına uygun biçimde paylaşılabilir.
- **Dağıtım çeşitliliği:** Yeni başlayanlardan sunucu yöneticilerine kadar farklı ihtiyaçlara yönelik seçenekler vardır.
- **Paket yöneticileri:** Yazılımlar dağıtımın paket sistemi üzerinden kurulabilir ve güncellenebilir.
- **Komut satırı:** Terminal, sistem yönetimi ve otomasyon için güçlü araçlar sunar. Grafik arayüz kullanmak da mümkündür.
- **Özelleştirme:** Masaüstü ortamı ve sistem bileşenleri geniş ölçüde değiştirilebilir.

## Yaygın dağıtımlar

| Dağıtım | Genel kullanım odağı |
|---|---|
| Ubuntu | Masaüstü, eğitim, sunucu ve genel kullanım |
| Linux Mint | Masaüstünde kolay geçiş ve kullanım |
| Fedora | Güncel teknolojiler ve geliştirici iş akışları |
| Debian | Kararlılık ve geniş paket deposu |
| openSUSE | Masaüstü ve sistem yönetimi seçenekleri |

Bu tanımlar genel eğilimleri anlatır; her dağıtım birden fazla amaçla kullanılabilir.

## Linux sisteminin katmanları

1. **Donanım:** CPU, bellek, depolama, ağ ve çevre birimleri.
2. **Çekirdek:** Süreç, bellek, sürücü, ağ ve dosya sistemi mekanizmaları.
3. **Sistem kütüphaneleri:** Uygulamalar ile çekirdek arayüzleri arasında ortak işlevler.
4. **Kullanıcı alanı araçları:** Kabuk, temel komutlar, servisler ve yönetim araçları.
5. **Dağıtım katmanı:** Paket depoları, varsayılan yapılandırmalar ve destek politikası.
6. **Uygulamalar ve masaüstü:** Kullanıcının doğrudan çalıştırdığı programlar.

Bu ayrım, bir sorun çıktığında hangi katmanın inceleneceğini belirlemeye yardım eder.

## Dosya sistemi ve izin modeli

Linux tek bir kök dizin ağacı (`/`) kullanır. `/etc` yapılandırma, `/home` kullanıcı dosyaları, `/var` değişken veri, `/usr` dağıtım yazılımları için yaygın konumlardır. Dosya erişimi kullanıcı, grup ve diğer kullanıcı izinleriyle kontrol edilir; ACL ve capabilities daha ayrıntılı mekanizmalar sağlar.

## Süreç, servis ve paket yönetimi

Bir program çalıştırıldığında süreç oluşur. Süreçler PID ve kullanıcı kimliğiyle izlenir. systemd kullanan dağıtımlarda servisler unit dosyalarıyla tanımlanır ve günlükler journal üzerinden incelenebilir. Paket yöneticisi yazılım kurulumunu, bağımlılıkları ve güncellemeleri yönetir.

## Güvenlik ve güncelleme

Güvenlik yalnızca işletim sistemi adına bağlı değildir. Desteklenen sürüm kullanmak, resmî ve imzası doğrulanan paket kaynaklarını tercih etmek, en az ayrıcalıkla çalışmak, yedek almak ve geri yüklemeyi denemek gerekir.

## Windows'tan Linux'a geçişte değerlendirme

- Günlük kullandığın uygulamaların Linux sürümü veya uygun alternatifi var mı?
- Donanımın (Wi-Fi, GPU, yazıcı, kamera, uyku/uyanma) destekleniyor mu?
- Oyun, profesyonel tasarım ve özel çevre birimi gereksinimlerin neler?
- Dosyaların yedeği ve geri dönüş planı hazır mı?
- Önce canlı USB veya sanal makineyle uyumluluğu denedin mi?

Linux'a geçiş, tüm Windows uygulamalarının bire bir çalışacağı anlamına gelmez. Uygulama uyumluluğunu iş akışına göre test et.

## Bir sonraki adım: uygulamalı mühendislik

Bu sayfa kavramsal giriş niteliğindedir. Terminalde kod yazmak ve sistem davranışını ileri düzeyde öğrenmek için şu özgün programı izle:

**[Ergin Linux Lab — 14 modüllük eğitim ve laboratuvarlar](https://github.com/eerrgin/ergin-linux-lab/tree/main/egitim)**

Müfredat Bash, Python, C, süreçler, systemd, depolama, ağ, paket güveni, performans, namespaces/cgroups ve güvenli işletimi içerir.

## Özet

Linux; açık kaynak, özelleştirme, yazılım geliştirme ve sistem yönetimi alanlarında esnek bir seçenektir. İleri seviye kullanım için terminal, dosya sistemi, süreç, ağ ve güvenlik katmanlarını birlikte anlamak gerekir.
