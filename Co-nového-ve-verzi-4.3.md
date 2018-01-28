_RoboZonky 4.3.0_, vydán 28. ledna 2018, přináší celou řadu vylepšení a oprav chyb. Mezi významné novinky patří:

* E-mailové notifikace nově obsahují více informací o půjčce, třeba kraj a zdroj příjmů klienta.
* Některé e-mailové notifikace také vyčíslují dosažený nebo dosažitelný výnos z investic.
* _RoboZonky_ nově umí notifikovat splacené půjčky.
* Strategie umožňuje nastavit datum odchodu ze Zonky. Robot udělá vše proto, aby k takovému datu rozprodal portfolio.
* _RoboZonky_ nebude tolik jako dosud spamovat v chybových stavech.

Všem uživatelům doporučujeme na novou verzi přejít, a to ideálně za použití instalátoru.

## Na co myslet při přechodu na novou verzi

V této verzi robota došlo pod pokličkou k několika změnám. Tyto změny jsou zpětně kompatibilní, ale budoucí verze robota mohou stará nastavení přestat podporovat. Doporučujeme proto věnovat pozornost následujícím řádkům. Některé tyto problémy odstraníte čistou instalací robota, pro jiné doporučujeme překontrolovat strategii proti [webovému konfigurátoru](https://robozonky.github.io/robozonky/konfigurace-strategie/).

### [WARN] RoboZonky is now fault tolerant by default and cannot be configured otherwise.

Vidíte-li v logu tuto zprávu, odstraňte ze souboru `robozonky.cli` přepínač `-t`. _RoboZonky_ je nově k chybám tolerantní sám od sebe a tento přepínač nemá žádný efekt. _RoboZonky_ 4.4.0 se s tímto přepínačem již nespustí.

### [WARN] RoboZonky will soon stop supporting Zotify marketplace cache, instead using Zonky directly.

_RoboZonky_ 4.3.0 se připravuje na přesun ze Zotify cache tržiště přímo ke zdroji na Zonky. Vidíte-li v logu tuto zprávu, odstraňte ze souboru `robozonky.cli` přepínač `-m`. _RoboZonky_ 4.4.0 se s tímto přepínačem již nespustí.

### [WARN] c.g.r.s.n.NaturalLanguageStrategyParser Marketplace filters are missing without excuse.

Vidíte-li v logu tuto zprávu, přidejte na konec souboru s investiční strategií řádek `Investovat do všech půjček a participací.` nebo přidejte nějaké filtry. Vaše strategie díky tomu bude mnohem přesněji vystihovat skutečné chování robota.

### [WARN] c.g.r.s.n.NaturalLanguageStrategyParser Sell filters are missing without excuse.

Vidíte-li v logu tuto zprávu, přidejte na konec souboru s investiční strategií řádek `Prodej participací zakázán.` nebo přidejte nějaká prodejní pravidla. Vaše strategie díky tomu bude mnohem přesněji vystihovat skutečné chování robota.
