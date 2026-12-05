---
title: "Linux çekirdeğinde 21 yıllık kritik açık: IPv6 paketleri güvenlik duvarını atlatıyor"
slug: "2026-12-05-linux-ipv6-guvenlik-duvari-acigi"
date: "2026-12-05"
rank: 2
category: "Haber"
excerpt: "2006'dan beri çekirdekte duran bir taşma hatası, özel hazırlanmış IPv6 parçalarının güvenlik duvarı kurallarını atlatmasına izin veriyor; yamalar yayında."
hook: "Güvenlik duvarı yanlış kapıya bakıyor"
fact: "21 yıl"
factLabel: "Açığın çekirdekte saklı kaldığı süre"
year: 2026
yearLabel: "2026"
cover: "/img/kapak/gen-2026-12-05-linux-ipv6-guvenlik-duvari-acigi.webp"
readMin: 2
sources:
  - title: "Critical 21-year-old Linux flaw lets hackers bypass IPv6 firewall rules (BleepingComputer)"
    url: "https://www.bleepingcomputer.com/news/security/critical-21-year-old-linux-flaw-lets-hackers-bypass-firewall-rules/"
  - title: "Linux's nearly 21-year-old Netfilter bug lets IPv6 traffic sneak past firewalls (CSO Online)"
    url: "https://www.csoonline.com/article/4256844/linuxs-nearly-21-year-old-netfilter-bug-lets-ipv6-traffic-sneak-past-firewalls.html"
---
Linux çekirdeğinde yaklaşık 21 yıldır duran kritik bir açık, uzaktaki saldırganların özel hazırlanmış IPv6 paketleriyle güvenlik duvarı kurallarını atlatmasına imkân veriyor. CVE-2026-139281 koduyla izlenen açık, 3 Aralık'ta geniş kamuoyuna duyuruldu. Red Hat açığı "kritik" sınıfına koydu ve 10 üzerinden 9,1 puan verdi.

## Hata nerede?

Sorun, Linux'taki güvenlik duvarlarının dayandığı Netfilter sisteminin bağlantı izleme (conntrack) bölümünde. Ocak 2006'da yayımlanan 2.6.15 sürümüyle gelen bir fonksiyon, parçalara bölünmüş IPv6 paketlerini birleştirirken bir konum bilgisini yalnızca 8 bitlik bir değişkende tutuyor. Paketin ek başlık zinciri 255 baytı aşınca bu sayı taşıyor, başa sarıyor ve yanlış baytı gösteriyor.

Sonuçta güvenlik duvarı ile çekirdek farklı şeyler görüyor. Çekirdek geliştiricilerinin örneğinde conntrack trafiği DNS'in kullandığı UDP 53 numaralı porta gidiyor sanıyor, oysa veri UDP 9999'da dinleyen bir servise ulaşıyor. Saldırganın ne parolaya ne de kullanıcı etkileşimine ihtiyacı var.

## Kim buldu, ne yapmalı?

Açığı Fransa'nın siber güvenlik ajansı ANSSI'den Jérémy Jean buldu. Düzeltme, değişkeni 8 bitten tam sayıya çeviren küçük bir yama. Yamalı çekirdek sürümleri 5.10.275, 5.15.226, 6.1.193, 6.6.163, 6.12.119, 6.18.65 ve 7.3.6. Debian 12 ve 13 etkilenenler arasında; Canonical ise açığa orta düzey önem verip 6,9 puan biçti. Yama gelene kadar Red Hat, ihtiyaç duyulmayan sistemlerde IPv6'nın kapatılmasını öneriyor.

## Neden önemli?

Linux sunucuların, bulutun ve ev modemlerinin büyük kısmında çalışıyor. Tek bir bayta sığmayan bir sayının iki on yıl boyunca fark edilmemesi, eski kodun ne kadar uzun süre risk taşıyabileceğini gösteriyor. Sayıların sığmadığı yerde ne olduğunu [2038 problemi yazımızda](/yazi/2038-problemi/) anlatmıştık.
