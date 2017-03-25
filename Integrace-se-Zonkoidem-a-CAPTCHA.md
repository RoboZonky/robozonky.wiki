Od verze 2.0.0 _RoboZonky_ umožňuje integraci s mobilní aplikací [Zonkoid](https://play.google.com/store/apps/details?id=eu.urbancoders.zonkysniper&hl=en). Nastavíte-li vhodně svého robota, umožní vám podle vaší [investiční strategie](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie):

* posílat půjčky chráněné CAPTCHOU do mobilu, tam CAPTCHA vyplnit a investovat,
* nebo posílat do mobilu i nechráněné půjčky, a tam ručně investice potvrzovat.

Nyní vysvětlíme, jak obě možnosti nastavit.

## Vyplnění CAPTCHA na mobilu

V tomto režimu _RoboZonky_ všechny půjčky z tržiště v zadaném ratingu, které vyžadují vyplnění CAPTCHA, pošle do aplikace [Zonkoid](https://play.google.com/store/apps/details?id=eu.urbancoders.zonkysniper&hl=en). Ta vás na ně upozorní a dostanete možnost do této půjčky zainvestovat. Pokud se pro to rozhodnete, budete muset na mobilu vyplnit CAPTCHA. Pokud mezitím CAPTCHA vyprší, _RoboZonky_ může do investice zainvestovat i sám, bez vašeho potvrzení.

Přejete-li si takové chování robota, proveďte následující:

1. Přesvědčte se, že v investiční strategii máte pro každý příslušný rating položku `requireConfirmation` nastavenu na `false`.
2. Pří [spouštění robota](https://github.com/triceo/robozonky/wiki/Jak-RoboZonky-spustit) nezapomeňte přidat na příkazovou řádku parametr `-x zonkoid:[KOD]`, kde `[KOD]` nahraďte kódem, který jste [získali v Zonkoidu](http://www.zonkoid.cz/#robozonky).

## Potvrzování půjček na mobilu

V tomto režimu _RoboZonky_ úplně všechny půjčky z tržiště v zadaném ratingu pošle do aplikace [Zonkoid](https://play.google.com/store/apps/details?id=eu.urbancoders.zonkysniper&hl=en), která vás na ně upozorní. Dostanete možnost do této půjčky zainvestovat. _RoboZonky_ nebude nikdy do žádné takové půjčky sám investovat.

Přejete-li si takové chování robota, proveďte následující:

1. Přesvědčte se, že v investiční strategii máte pro každý příslušný rating položku `requireConfirmation` nastavenu na `true`.
2. Pří [spouštění robota](https://github.com/triceo/robozonky/wiki/Jak-RoboZonky-spustit) nezapomeňte přidat na příkazovou řádku parametr `-x zonkoid:[KOD]`, kde `[KOD]` nahraďte kódem, který jste [získali v Zonkoidu](http://www.zonkoid.cz/#robozonky).

## Co mít na paměti

Díky této vlastnosti dostáváte příležitost investovat i do půjček, které jsou chráněné CAPTCHA. To ale znamená, že musíte být u svého mobilního telefonu, připraveni otevřít Zonkoid. Pokud svou příležitost propásnete, investice na vás na tržišti nepočká - lukrativní půjčky jsou ostatními rychlými investory často zcela zainvestovány během desítek vteřin.

Svůj kód z aplikace Zonkoid si pečlivě chraňte. Kdokoliv jej zná, může do vašeho telefonu posílat notifikace. (Ale nemůže za vás investovat.)