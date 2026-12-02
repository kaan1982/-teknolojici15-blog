---
title: "Amazon ilk açık ağırlıklı modeli Ergo'yu ve onu hızlandıran Trainium3SR'ı tanıttı"
slug: "2026-12-02-amazon-ergo-acik-model"
date: "2026-12-02"
rank: 1
topic: "yapay-zeka"
category: "Haber"
excerpt: "1,1 trilyon parametreli Ergo herkesin indirip ticari olarak kullanabileceği bir kodlama modeli; yeni çip sistemiyle saniyede 2.200 token üretebiliyor."
hook: "Amazon kapıyı açtı"
fact: "1,1 trilyon"
factLabel: "Ergo'nun toplam parametre sayısı"
year: 2026
yearLabel: "2026"
cover: "/img/kapak/gen-2026-12-02-amazon-ergo-acik-model.webp"
readMin: 2
sources:
  - title: "Amazon shifts AI strategy with new open-weights Ergo model and faster Trainium3SR system (GeekWire)"
    url: "https://www.geekwire.com/2026/amazon-shifts-ai-strategy-with-new-open-weights-ergo-model-and-faster-trainium3sr-system/"
  - title: "Amazon launches Ergo, an open-weight AI model for coding, and a new chip to run it faster (tbreak)"
    url: "https://tbreak.com/amazon-ergo-open-weight-ai-model-trainium3sr/"
---
Amazon, Las Vegas'taki re:Invent konferansında stratejisini değiştiren bir duyuru yaptı: şirketin ilk açık ağırlıklı yapay zekâ modeli Ergo. Model Hugging Face'ten indirilebiliyor; kendi sunucunda çalıştırmak, ince ayar yapmak, değiştirmek ve ticari üründe kullanmak serbest. Tek şart, Amazon'un kabul edilebilir kullanım politikasına uymak.

## Kodlama ajanları için tasarlandı

Ergo, uzmanlar karışımı (mixture of experts) mimarisiyle toplam 1,1 trilyon parametreye sahip, ancak her token için bunların yalnızca 55 milyarı devreye giriyor. 1 milyon token bağlam okuyabiliyor ve tek yanıtta 128 bin tokene kadar yazabiliyor. Amazon'a göre model, açıkladığı yedi kodlama testinin hepsinde ABD'li açık modeller arasında birinci. OpenAI ve Anthropic'in önceki nesil kapalı modellerini geçiyor ama en yenilerinin gerisinde kalıyor. Bu karşılaştırmalar şirketin kendi ölçümleri.

## Asıl sürpriz çipte

Amazon modelle birlikte Trainium3SR adlı bir sistem de tanıttı. Burada Trainium3 çipi istemi okuyor, modeli SRAM bellekte tutan yeni çipler ise yanıtı üretiyor. Ergo tek başına Trainium3 üzerinde saniyede 400'den fazla token üretirken bu sistemde 2.200 tokene kadar çıkıyor. Amazon bu sürüme "Ergo Turbo" diyor. Bedrock'ta fiyat milyon girdi tokeni için 1, milyon çıktı tokeni için 3 dolar. Trainium3SR şimdilik sınırlı önizlemede.

Amazon kıdemli başkan yardımcısı Peter DeSantis, en iyi açık modellerin çoğunun Çin'deki birkaç şirketten gelmesinin müşterileri tedarik sürekliliği, güvenlik ve düzenleme konusunda tedirgin ettiğini söyledi. Bilgisayar tarihinde donanımla yazılımı birlikte tasarlamanın kökleri [ilk mikroişlemci Intel 4004'e](/yazi/intel-4004-ilk-mikroislemci/) kadar uzanıyor.

## Neden önemli?

Açık modellerin zirvesinde uzun süredir Moonshot AI ve DeepSeek gibi Çinli laboratuvarlar vardı. Amazon'un bu alana iddialı girmesi, ABD'de açık model rekabetini kızıştırıyor. Modeli ve çipi birlikte tasarlaması ise hız ve maliyet savaşında Nvidia'ya karşı da bir hamle anlamına geliyor.
