---
title: "Google'dan internetsiz çalışan açık sağlık modeli: MedGemma 2"
slug: "2026-12-05-medgemma-2-cevrimdisi-saglik"
date: "2026-12-05"
rank: 3
topic: "yapay-zeka"
category: "Haber"
excerpt: "Gemma 4 tabanlı MedGemma 2, hasta kayıtlarını sorgulayıp klinik skor hesaplayabiliyor; küçük sürümü telefonda tamamen çevrimdışı çalışıyor."
hook: "Doktorun cebinde, internetsiz"
fact: "10 mn+"
factLabel: "İlk MedGemma'nın indirilme sayısı"
year: 2026
yearLabel: "2026"
cover: "/img/kapak/gen-2026-12-05-medgemma-2-cevrimdisi-saglik.webp"
readMin: 2
sources:
  - title: "Introducing MedGemma 2: our most advanced open model for healthcare (Google)"
    url: "https://blog.google/innovation-and-ai/technology/health/medgemma-2/"
  - title: "Google releases MedGemma 2 as an open healthcare AI that runs offline on phones and local computers (The Decoder)"
    url: "https://the-decoder.com/google-releases-medgemma-2-as-an-open-healthcare-ai-that-runs-offline-on-phones-and-local-computers/"
---
Google, 3 Aralık'ta sağlık alanına özel açık yapay zekâ modeli MedGemma 2'yi yayımladı. Gemma 4 üzerine kurulan model, geliştiricilerin hekim denetiminde kullanılacak klinik araçlar yapması için tasarlandı. Google'a göre ilk MedGemma, 2025'teki çıkışından bu yana 10 milyondan fazla kez indirildi ve 1.000'i aşkın türev model üretildi.

## İki boy: sunucu ve cep

MedGemma 2 iki sürümle geliyor. 26B sürümü bir "uzmanlar karışımı" modeli; her sorguda yalnızca 4 milyar parametre çalıştığı için sunucuda ya da yerel bilgisayarda hızlı ve ucuz. E4B sürümü ise telefon, tablet ve dizüstünde tamamen internetsiz çalışacak kadar küçük. Böylece hasta verisi cihazdan çıkmadan kullanılabiliyor.

## Ne yapabiliyor?

Model, eksik bilgiyi fark edip doğru aracı çağırabiliyor. Google'ın saydığı örnekler şunlar: FHIR standardındaki elektronik sağlık kayıtlarını sorgulamak, kılavuzlardaki klinik skorları hesaplayan kod üretmek ve PubMed ya da hastanenin kendi protokollerinden alıntı yaparak yanıt vermek. The Decoder'ın aktardığı tabloya göre küçük sürüm, klinik hesaplama testinde Gemma 4 E4B'nin yüzde 37,9'luk doğruluğunu yüzde 59,1'e çıkarıyor.

Yine de sınırlar var. The Decoder, daha eski bazı öncü modellerin bile bazı tıbbi testlerde MedGemma 2'yi geride bıraktığını not ediyor. Model Hugging Face ve Ollama gibi platformlarda ücretsiz; ancak geliştiriciler yasal onayları kendileri almak ve çıktıların sorumluluğunu üstlenmek zorunda. Tanzanya'da Jacaranda Health ve Hindistan'da AIIMS, önceki sürümü yerel araçlar için zaten kullanıyor.

## Neden önemli?

Sağlıkta en büyük engellerden biri hasta mahremiyeti ve zayıf internet. Telefonda çevrimdışı çalışan açık bir model, kırsal kliniklerin buluta veri göndermeden yapay zekâ kullanmasını sağlayabilir. Cep telefonunun nasıl doğduğunu [ilk cep telefonu görüşmesi yazımızda](/yazi/ilk-cep-telefonu-gorusmesi-1973/) anlatmıştık.
