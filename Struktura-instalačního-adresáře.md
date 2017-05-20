_RoboZonky_ má od verze 3.1.0 grafický instalátor. Instalací _RoboZonky_ získáte adresář, který bude vypadat nějak takto:

* `Dist/` - poadresář, který obsahuje binární distribuci _RoboZonky_. Pokročilí uživatelé mohou novou verzi _RoboZonky_ "nainstalovat" prostě zak, že stáhnou ZIP balík a rozbalí jej do tohoto adresáře. Běžným uživatelům však doporučujeme v takovém případě robota znovu načisto nainstalovat.
* `run.bat` nebo `run.sh` - robot se spouští tímto souborem a žádným jiným.
* `robozonky.cli` - soubor, který obsahuje parametry příkazové řádky pro _RoboZonky_.
* `robozonky.keystore` - [zabezpečené úložiště](https://github.com/triceo/robozonky/wiki/RoboZonky-a-zabezpe%C4%8Den%C3%AD) pro hesla a další citlivé údaje.
* `robozonky.properties` - soubor, který obsahuje proměnné prostředí pro nastavení _RoboZonky_. Nemáte-li zapnuty e-mailové notifikace, bude dost možná prázdný.
* `management.properties` - soubor, který obsahuje proměnné prostředí pro [vzdálenou správu](https://github.com/triceo/robozonky/wiki/Vzd%C3%A1len%C3%BD-monitoring-a-spr%C3%A1va). Nemáte-li ji zapnutu, možná nebyl ani vytvořen.

Tyto soubory je za určitých okolností možné editovat, instalátor ale všechny běžné věci udělá za vás. Kromě toho za běhu _RoboZonky_ mohou vznikat následující soubory. Jejich ztrátu nebo poškození robot bez potíží přežije.

* `robozonky.state` obsahuje stavové informace o běhu robota. Například půjčky, které již byly zpracovány, nebo počet e-mailů odeslaných za poslední hodinu.
* `robozonky.log` a další soubory s koncovkou `log` obsahují [záznamy o fungování robota](https://github.com/triceo/robozonky/wiki/Jak-nastavit-logov%C3%A1n%C3%AD).

## .properties soubory

Obecná struktura `.properties` souboru [vypadá takto](https://en.wikipedia.org/wiki/.properties). Tento formát používá _RoboZonky_ pro mnoho konfiguračních souborů, mimo jiné pro strategie, e-maily a mnoho dalších. Přečtěte si [více o proměnných prostředí](https://github.com/triceo/robozonky/wiki/Kam-pat%C5%99%C3%AD-kter%C3%A9-properties%3F).