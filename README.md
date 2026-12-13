# Linux Yönetici Yetkilerinin Güvenlik Analizi

Bu proje, En Az Yetki İlkesinin (Principle of Least Privilege, PoLP) neden önemli olduğunu bir Debian 13 sanal makinesinde uygulamalı olarak gösteriyor. Aynı sistem sorguları standart bir kullanıcıyla ve `sudo` yetkili bir kullanıcıyla çalıştırıldı, çıktılar karşılaştırıldı ve yetki kullanımının loglarda nasıl izlenebildiği incelendi.

## Kapsam

- **Karşılaştırmalı analiz:** `id`, `sudo -l`, `/etc/passwd`, `/etc/shadow`, `ps aux`, `/proc/1/environ`, `ss -tulpn`, `dmesg`, `/proc/kallsyms` ve `crontabs` komutlarının iki kullanıcıdaki çıktıları
- **Yetki loglarının analizi:** `journalctl`, `auth.log` ve `auditd` ile sudo olaylarının izlenmesi, `sudo su` kör noktasının `execve` kuralıyla kapatılması
- **Privilege escalation PoC:** `less` komutuna verilen `sudo` yetkisinin shell escape ile root shell'e dönüşmesi, ardından açığın `NOEXEC` etiketi ve `adm` grubu ile kapatılması
- **Hardening önerileri:** `PermitRootLogin`, `hidepid`, `kptr_restrict`, `NOEXEC`, grup tabanlı erişim ve merkezi loglama

## Öne Çıkan Bulgular

| Komut | Standart kullanıcı | Yetkili kullanıcı + sudo |
|---|---|---|
| `ss -tulpn` (süreç bilgisi) | 0 soket | 6 soket (PID + program) |
| `cat /etc/shadow` | Permission denied | Parola hash'leri okunur |
| `dmesg` | Operation not permitted | Kernel ring buffer'ın tamamı |
| `/proc/kallsyms` | Adresler `0` | Gerçek kernel adresleri |
| `ps aux` (argümanlar) | Görünür | Görünür |

Son satırdaki sonucun nedeni `hidepid` ayarının varsayılan olarak kapalı olması. Bu yüzden standart kullanıcı da diğer süreçlerin komut satırı argümanlarını görebiliyor.

## Test Ortamı

- Debian 13 (Trixie), VMware sanal makinesi
- Kernel `6.12.117+deb13-amd64`, sudo `1.9.16p2`
- `standart_user` (UID 1001, yetkisiz) ve `admin_user` (UID 1002, `sudo` grubu)

## Not

Bütün testler izole bir sanal makinede, kontrollü koşullarda yapıldı. `sudoers` dosyasına eklenen zafiyetli kural deney sonunda kaldırıldı ve sanal makine silindi. Bu çalışma eğitim amaçlıdır.
