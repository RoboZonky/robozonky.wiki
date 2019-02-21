_Zonky_ před Vánoci zavedlo tzv. [rezervační systém](https://zonky.cz/rezervace-investic/). _RoboZonky 5.1.0_ přináší plnou podporu pro tento systém. Pro jeho využívání v robotu nepotřebujete mobilní aplikaci - pokud ji přesto používáte, doporučujeme tam vypnout notifikace o nových rezervacích, nicméně na funkci robota to nemá vliv.

## Režimy rezervačního systému

_RoboZonky_ dává uživatelům na výběr, jak se má chovat. Volbu režimu proveďte v souboru investiční strategie, např. přes [webový konfigurační nástroj](https://robozonky.github.io/konfigurace-strategie/). Všechny funkce primárního i sekundárního tržiště budou i nadále bez potíží fungovat nezávisle na režimu rezervačního systému.

### Ignorování rezervačního systému

V tomto režimu robot nebude s rezervačním systémem vůbec komunikovat. Můžete ho mít nastavený podle libosti, a přes mobilní aplikaci si ho řídit sami.

### Kontrola rezervačního systému

V tomto režimu bude robot respektovat nastavení rezervačního systému, která jste provedli v mobilní aplikaci _Zonky_. Nové rezervace podle těchto nastavení bude pravidelně kontrolovat a přijímat ty z nich, které odpovídají robotově investiční strategii. Rezervace, které neodpovídají strategii, nebudou odmítnuty a pokud je uživatel neschválí ručně, časem vyprší.

### (EXPERIMENTÁLNÍ) Řízení rezervačního systému

V tomto režimu se předpokládá, že rezervační systém necháte pod kontrolou robota a nebudete se mu v mobilní aplikaci vůbec věnovat. Robot přenastaví rezervační systém tak, aby vás postavil do všech existujících front - budete tedy dostávat rezervace do úplně všech půjček. Robot ale bude přijímat pouze ty rezervace, které odpovídají investiční strategii. Ani v tomto režimu nebude žádné rezervace odmítat a počká, až časem vyprší.

**Pozor!** Tento režim je experimentální a jeho chování se může kdykoliv změnit. Může se také stát, že bude bez náhrady odstraněn a strategie, která na něj spoléhá, přestane být funkční. Tento režim nepoužívejte, pokud pro vás cokoliv z uvedeného představuje problém.