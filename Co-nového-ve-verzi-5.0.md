_RoboZonky 5.0.0_, vydán 5. ledna 2019, přináší kromě oprav chyb také následující vylepšení:

* V návaznosti na narůstající přetlak poptávky nad nabídkou na Zonky tržišti byl _RoboZonky_ přepracován tak, aby zvládal kontrolu tržiště každou vteřinu. 
* Interval kontroly tržiště byl snížen z dosavadních 10 vteřin na 1 vteřinu. Uživatelé, kterým to nevyhovuje, mohou interval změnit použitím přepínačů `-w` a `-ws` na příkazové řádce při spouštění robota.
* E-mailové notifikace byly přepracovány tak, aby za všech okolností obsahovaly správné informace o stavu portfolia.
* _RoboZonky_ si rozumí s rezervačním systémem. Sice jej (zatím) nevyužívá, nicméně po jeho zavedení stále korektně funguje.
* Docker image nově místo _Fedory_ používá _Alpine Linux_, v důsledku čehož se značně zmenšila její velikost.

_RoboZonky 5.0.0_ je plně zpětně kompatibilní s _RoboZonky 4.9.2_. _RoboZonky 4.9.2_ je poslední verze z větve 4. Všem uživatelům doporučujeme aktualizovat na _RoboZonky 5.0.0_. 

## Hardwarové nároky na _RoboZonky_

_RoboZonky 5.0.0_ dělá spoustu věcí jinak, než tomu bylo doposud. Se zvyšujícími se nároky na rychlost zpracování dat se z _RoboZonky_ stala masivně paralelní aplikace. Velké množství operací se nově provádí na oddělených vláknech - zejména odesílání notifikací a dodatečné funkce, jako třeba vyhodnocování delikvencí atd.

Pro optimální běh _RoboZonky_ a co nejčastější kontrolu tržiště tedy doporučujeme provozovat _RoboZonky_ na rozumně moderním počítači s více-jádrovým CPU. Dobrá zpráva je, že většina zařízení za poslední roky už tyto požadavky bez obtíží splňuje.

Uživatelé s opravdu velkými portfolii (vysoké tisíce investic) by pak více-jádrové CPU měli považovat za nutnost.

## Přejděte na Javu 11

_RoboZonky 5.0.0_ je plně kompatibilní s Javou 11 a všem uživatelům doporučujeme na ni přejít. Zejména pokud používáte _Oracle JDK_ 8, jehož bezplatná podpora tento měsíc skončí.

* Uživatelé _Windows_ a _macOS_ si mohou Javu 11 pro svůj operační systém [stáhnout na AdoptOpenJDK](https://adoptopenjdk.net/). 
* Uživatelé Linuxu si mohou nainstalovat _OpenJDK 11_ balík ze své distribuce.
* Uživatelé [_RoboZonky_ v Dockeru](https://github.com/RoboZonky/robozonky/wiki/RoboZonky-v-Dockeru) už Javu 11 dávno používají a nemuseli kvůli tomu hnout prstem.

_RoboZonky_ samotný během první poloviny roku 2019 přestane podporovat Javu 8, 9 a 10. Buďte připraveni.