---
title: "Alibaba Qwen4'ün ilk açık modelini yayımladı: dizüstünde çalışan 1 milyon token"
slug: "2026-12-06-qwen4-dizustu-acik-model"
date: "2026-12-06"
rank: 3
topic: "yapay-zeka"
category: "Haber"
excerpt: "Qwen4-35B-A3B, her adımda yalnızca 3 milyar parametre kullanıyor; görüntü ve video anlayan model 24 GB belleğe sahip bir dizüstünde çalışabiliyor."
hook: "Büyük model, küçük bilgisayar"
fact: "3 milyar"
factLabel: "Her token için çalışan parametre"
year: 2026
yearLabel: "2026"
cover: "/img/kapak/gen-2026-12-06-qwen4-dizustu-acik-model.webp"
readMin: 2
sources:
  - title: "Qwen4-35B-A3B stuns: a small, fast, cheap Apache 2.0 open weights model that can run locally on standard laptops (VentureBeat)"
    url: "https://venturebeat.com/technology/qwen4-35b-a3b-stuns-a-small-fast-cheap-apache-2-0-open-weights-model-that-can-run-locally-on-standard-laptops"
  - title: "Qwen4-35B-A3B : 35 milliards de paramètres et une architecture hybride à poids ouverts (Next)"
    url: "https://next.ink/272175/qwen4-35b-a3b-35-milliards-de-parametres-et-une-architecture-hybride-a-poids-ouverts/"
---
Alibaba, 4 Aralık'ta Qwen4 ailesinin ilk açık ağırlıklı modeli Qwen4-35B-A3B'yi Hugging Face ve ModelScope'ta yayımladı. Model Apache 2.0 lisansıyla geliyor; yani ticari amaçla da ücretsiz kullanılabiliyor. Qwen4 ailesi kasım ortasında kapalı Qwen4-Max ile tanıtılmıştı.

## Az parametre, uzun hafıza

Model "uzmanlar karışımı" (MoE) mimarisini kullanıyor: yaklaşık 35 milyar parametresi var ama her token için yalnızca 3 milyar kadarı çalışıyor. 256 uzmandan her adımda 8'i ve ortak bir uzman devreye giriyor. Bağlam penceresi 1 milyon token'a kadar çıkıyor; bu da uzun belgeleri ya da videoları tek seferde okuyabilmesi demek. Metnin yanında görüntü ve video girdisini de doğrudan anlıyor.

Mimari karma: bazı katmanlar geçmişi sabit boyutlu bir belleğe sıkıştırırken, seyrek dikkat katmanları ayrıntıyı koruyor. Birkaç token'ı önceden tahmin eden ek bir parça da yanıtları hızlandırıyor.

## Sıradan bir dizüstünde

VentureBeat'e göre sıkıştırılmış sürümler yaklaşık 18 ile 25 GB bellek istiyor; bu da 24 GB belleğe sahip bir dizüstüne sığması anlamına geliyor. Bağımsız Artificial Analysis endeksinde 25 puan alan model, benzer boyuttaki açık modellerin yaklaşık 5 puan önünde, ama en iyi kapalı modellerin oldukça gerisinde. Zayıf yanları da var: çok uzun yanıtlar üretiyor ve bilgi hatırlama testlerinde düşük kalıyor.

## Neden önemli?

Güçlü yapay zekâ modellerini çalıştırmak çoğunlukla pahalı bulut sunucuları gerektiriyor. Qwen4-35B-A3B gibi modeller, verinin bilgisayardan hiç çıkmadığı yerel kullanımı herkese açıyor ve fiyat baskısını artırıyor. Bilgisayar belleğinin bir zamanlar ne kadar kıt olduğunu [Apollo 11 yazımızda](/yazi/apollo-11-bilgisayari-4-kb-bellek/) anlatmıştık.
