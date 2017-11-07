**Od verze _RoboZonky 4.0.2_ (a pozdějších) lze na Zonky investovat do všech ratingů bez omezení, vyplnění CAPTCHA již není vyžadováno. Tento článek tedy již není aktuální a je zde uchován pouze pro případ, že by se CAPTCHA někdy vrátila.**

***

Od verze 2.0.0 _RoboZonky_ umožňuje integraci s mobilní aplikací [Zonkoid](http://www.zonkoid.

cz/). Nastavíte-li vhodně svého robota, umožní vám podle vaší [investiční strategie](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie):

* posílat půjčky chráněné CAPTCHOU do mobilu, tam CAPTCHA vyplnit a investovat,
* nebo posílat do mobilu i nechráněné půjčky, a tam ručně investice potvrzovat.

_RoboZonky_ umí všechny půjčky z tržiště v zadaném ratingu poslat do aplikace [Zonkoid](http://www.zonkoid.cz/). Ta vás na ně upozorní a dostanete možnost do této půjčky zainvestovat. Pokud se pro to rozhodnete, budete možná muset na mobilu vyplnit CAPTCHA. Pokud mezitím CAPTCHA vyprší, _RoboZonky_ může do investice zainvestovat i sám, bez vašeho potvrzení.

Přejete-li si takové chování robota, proveďte následující:

1. Přesvědčte se, že investiční strategii máte správně nastavenu pro každý příslušný rating.
2. Pří [spouštění robota](https://github.com/triceo/robozonky/wiki/Jak-RoboZonky-spustit) nezapomeňte přidat na příkazovou řádku parametr `-x zonkoid:[KOD]`, kde `[KOD]` nahraďte kódem, který jste [získali v Zonkoidu](http://www.zonkoid.cz/#robozonky).

## Co mít na paměti

Díky této vlastnosti dostáváte příležitost investovat i do půjček, které jsou chráněné CAPTCHA. To ale znamená, že musíte být u svého mobilního telefonu, připraveni otevřít Zonkoid. Pokud svou příležitost propásnete, investice na vás na tržišti nepočká - lukrativní půjčky jsou ostatními rychlými investory často zcela zainvestovány během desítek vteřin.

Svůj kód z aplikace Zonkoid si pečlivě chraňte. Kdokoliv jej zná, může do vašeho telefonu posílat notifikace. (Ale nemůže za vás investovat.)