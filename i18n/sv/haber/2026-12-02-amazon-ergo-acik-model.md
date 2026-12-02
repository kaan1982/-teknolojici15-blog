---
title: "Amazon presenterar Ergo, sin första modell med öppna vikter, och Trainium3SR som snabbar upp den"
excerpt: "Ergo, med 1,1 biljoner parametrar, är en kodningsmodell som vem som helst kan ladda ner och använda kommersiellt; med det nya chipsystemet når den upp till 2 200 token per sekund."
hook: "Amazon öppnar dörren"
fact: "1,1 biljoner"
factLabel: "Ergos totala antal parametrar"
category: "Nyheter"
---
På re:Invent-konferensen i Las Vegas gjorde Amazon ett tillkännagivande som ändrar bolagets strategi: Ergo, företagets första AI-modell med öppna vikter. Modellen kan laddas ner från Hugging Face; det är fritt fram att köra den på egna servrar, finjustera den, ändra den och använda den i kommersiella produkter. Det enda villkoret är att följa Amazons policy för godtagbar användning.

## Byggd för kodningsagenter

Ergo har tack vare en mixture of experts-arkitektur totalt 1,1 biljoner parametrar, men för varje token aktiveras bara 55 miljarder av dem. Den kan läsa en kontext på 1 miljon token och skriva upp till 128 000 token i ett enda svar. Enligt Amazon ligger modellen etta bland amerikanska öppna modeller i alla sju kodningstester som bolaget redovisat. Den slår OpenAI:s och Anthropics stängda modeller från föregående generation men hamnar efter de allra senaste. Jämförelserna är bolagets egna mätningar.

## Den stora överraskningen sitter i chippet

Tillsammans med modellen presenterade Amazon också ett system som heter Trainium3SR. Där läser Trainium3-chippet prompten, medan nya chip som håller modellen i SRAM-minne genererar svaret. Ensam på Trainium3 producerar Ergo mer än 400 token per sekund, men i det här systemet når den upp till 2 200 token. Amazon kallar den här versionen "Ergo Turbo". På Bedrock kostar det 1 dollar per miljon indatatoken och 3 dollar per miljon utdatatoken. Trainium3SR finns tills vidare i en begränsad förhandsversion.

Peter DeSantis, senior vice vd på Amazon, sa att det faktum att de flesta av de bästa öppna modellerna kommer från ett fåtal kinesiska företag gör kunderna oroliga när det gäller leveranssäkerhet, säkerhet och regelverk. I datorhistorien går idén att utforma hårdvara och mjukvara tillsammans tillbaka till [den första mikroprocessorn, Intel 4004](/yazi/intel-4004-ilk-mikroislemci/).

## Varför är det viktigt?

Länge har kinesiska labb som Moonshot AI och DeepSeek legat i topp bland de öppna modellerna. Att Amazon nu gör ett ambitiöst intåg på området skärper konkurrensen om öppna modeller i USA. Att bolaget utformar modell och chip tillsammans är dessutom ett drag mot Nvidia i kampen om hastighet och kostnad.
