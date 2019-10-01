_RoboZonky 5.2.0_, vydán 26. května 2019, přináší kromě oprav chyb také následující vylepšení:

* Pravidelné týdenní shrnutí změn v portfoliu. Pokud si ho nastavíte, každé úterní ráno dostanete e-mail.
* Nově lze strategii nastavit tak, aby prodávala výhradně takové participace, kde už není poplatek za prodej.
* Strategii lze nastavit také tak, aby automaticky prodávala participace bez poplatku, které jí už neodpovídají. To je užitečné pro starší portfolia, kde jste mezitím značně změnili svůj investiční záměr.
* Prodej participací byl interně přepracován tak, aby nepůsobil zemětřesení v portfoliu. Dříve byly všechny participace prodány najednou, nově se budou prodávat postupně s časovým odstupem.
* Velikost Docker image byla snížena na polovinu.

Kromě toho došlo také k několika zpětně nekompatibilním změnám:

* Robot nyní pro svůj běh vyžaduje Javu 11. Pokud ještě používáte Javu 10 a starší, aktualizujte.
* Došlo ke změně formátu konfiguračního souboru pro logování. Nově používáme [Log4j 2](https://logging.apache.org/log4j/2.x/). Jako vedlejší efekt se nově soubory s logy komprimují, a mají tedy podstatně menší velikost.

Vzhledem k výše uvedeným změnám doporučujeme všem uživatelům (mimo Docker) čistou instalaci za použití instalátoru. **Prostá aktualizace rozbalením ZIP distribuce tentokrát nebude fungovat.**

## Změny v konfiguračních souborech

* Pro zapnutí týdenních souhrnných e-mailových notifikací přidejte do Vaší konfigurace notifikací řádek `weeklySummary.enabled = true`.
* Pravidla pro prodej participací můžete rozšířit o filtr `prodej je zpoplatněn` resp. `prodej není zpoplatněn`.
* Přejete-li si prodávat pouze nechtěné participace, nahraďte větu `Prodej participací zakázán.` resp. všechny filtry větou `Prodávat všechny participace bez poplatku, které odpovídají filtrům tržiště.`
* Pokud to potřebujete, podívejte se na [ukázku nové konfigurace logování](https://github.com/RoboZonky/robozonky/blob/5.2.x/robozonky-cli/src/main/resources/log4j2.xml). Uživatelé Dockeru budou muset takovým souborem nahradit původní soubor `logback.xml`.

## Známé problémy

RoboZonky při spuštění vypíše do příkazové řádky následující (nebo velmi podobné) zprávy:

* `Trying to set value '0.0819' to unknown property 'currentProfitability' on class com.github.robozonky.api.remote.entities.Statistics. Indicates an unexpected API change.`
* `Trying to set value '0.0546' to unknown property 'expectedProfitability' on class com.github.robozonky.api.remote.entities.Statistics. Indicates an unexpected API change.`

Tyto nemají na funkci žádný vliv a koncem května 2019 by je robot měl přestat vypisovat úplně, poté co dojde v _Zonky_ API k ohlášeným změnám.


## Jak přejít na Javu 11

* Uživatelé _Windows_ a _macOS_ si mohou Javu 11 pro svůj operační systém [stáhnout na AdoptOpenJDK](https://adoptopenjdk.net/). 
* Uživatelé Linuxu si mohou nainstalovat balík _OpenJDK 11_ ze své distribuce.
* Uživatelé [_RoboZonky_ v Dockeru](https://github.com/RoboZonky/robozonky/wiki/RoboZonky-v-Dockeru) už Javu 11 dávno používají a nemuseli kvůli tomu hnout prstem.

V tuto chvíli je již dostupná i Java 12 a nemusíte se bát používat ani tu.