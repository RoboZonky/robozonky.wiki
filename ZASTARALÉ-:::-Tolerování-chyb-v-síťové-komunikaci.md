**S _RoboZonky_ 4.3.0 a pozdějšími již některé chyby tolerujeme běžně a toto chování nelze nijak nastavit. Tento článek tedy již není aktuální.**
***

Od verze 1.5.0 _RoboZonky_ umožňuje uživatelům upravit jeho chování tak, aby ignoroval některé chyby při práci se servery Zonky. Tato vlastnost byla implementována v důsledku [chyby 49](https://github.com/triceo/robozonky/issues/49) jako řešení problémů s výpadky Zonky.

Dosud se _RoboZonky_ choval tak, že při každé chybě v síťové komunikaci okamžitě skončil s chybovým kódem. Uživatelům, kteří si nastavili své systémy tak, aby je o takové situaci upozorňoval, tedy v případě výpadků Zonky chodilo mnoho upozornění. Po povolení této funkce se chování _RoboZonky_ změní následovně:

* Pokud kdykoliv během komunikace se servery Zonky dojde k jedné konkrétní známé chybě na straně serveru, bude tato ututlána. _RoboZonky_ skončí, pravděpodobně nic nezainvestuje, a nedozvíte se o tom.
* Pokud dojde k jakékoliv jiné než konkrétní chybě, _RoboZonky_ selže jako kdykoliv jindy a informuje vás o tom.
* Pokud by se stalo, že Zonky změní chování a začne hlásit jiné chyby nebo změní jejich sémantiku, může se až do odhalení tohoto problému stát, že _RoboZonky_ bude před uživatelem tajit důležité chyby. Používání této nové funkce je tedy jen na vlastní nebezpečí.

Pro zapnutí této funkce přidejte na příkazovou řádku při spouštění _RoboZonky_ přepínač `-t`.