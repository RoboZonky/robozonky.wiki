_RoboZonky 2.0.0_ přináší velké množství úprav a vylepšení a plně nahrazuje předchozí verzi _RoboZonky 1.6.0_. Co je nového?

* [Integrace se Zonkoidem](https://github.com/triceo/robozonky/wiki/Integrace-se-Zonkoidem-a-CAPTCHA). Máte-li mobilní aplikaci, můžete nyní s robotem investovat i do půjček zajištěných CAPTCHA.
* [E-mailové notifikace](https://github.com/triceo/robozonky/wiki/E-mailov%C3%A9-notifikace) o důležitých událostech v běhu robota.
* Strategii nově můžete mít i na vzdáleném úložišti, stačí místo odkazu na soubor uvést URL.
* Strategie již nevyžaduje, aby součet podílů všech ratingů byl právě 1.00.
* _RoboZonky_ je nyní [jednoduše rozšiřitelný](https://github.com/triceo/robozonky/wiki/Roz%C5%A1i%C5%99ujeme-RoboZonky).

## Přechod na _RoboZonky 2.0.0_

Nová verze je v maximální míře zpětně kompatibilní. Ve vaší investiční strategii však bude nutné přidat řádek `requireConfirmation.default = false`. Pro více informací viz [Integrace se Zonkoidem](https://github.com/triceo/robozonky/wiki/Integrace-se-Zonkoidem-a-CAPTCHA).

