_RoboZonky_ má od verze 3.1.0 grafický instalátor. Instalací _RoboZonky_ získáte adresář, který bude vypadat nějak takto:

* `run.bat` nebo `run.sh` - robot se spouští tímto souborem a žádným jiným.
* `robozonky.cli` - soubor, který obsahuje parametry příkazové řádky pro _RoboZonky_.
* `robozonky.keystore` - zabezpečené úložiště pro hesla a další citlivé údaje.
* `robozonky.properties` a `management.properties` - soubory, které obsahují [proměnné prostředí](https://github.com/triceo/robozonky/wiki/Struktura-instala%C4%8Dn%C3%ADho-adres%C3%A1%C5%99e) pro nastavení _RoboZonky_.

Tyto soubory je za určitých okolností možné editovat, instalátor ale všechny běžné věci udělá za vás. Kromě toho za běhu _RoboZonky_ mohou vznikat následující soubory. Jejich ztrátu nebo poškození robot bez potíží přežije. Za běhu robota mohou v instalačním adresáři vzniknout následující soubory:

* `robozonky.state` obsahuje stavové informace o běhu robota. Například půjčky, které již byly zpracovány, informace o historii splácení půjček nebo počet e-mailů odeslaných za poslední hodinu. Tento soubor si dobře hlídejte a při aktualizaci robota jej nemažte, některé funkce robota bez něj nebudou správně fungovat.
* `robozonky.log` a další soubory s koncovkou `log` obsahují [záznamy o fungování robota](https://github.com/triceo/robozonky/wiki/Jak-nastavit-logov%C3%A1n%C3%AD).

Kromě výše uvedených souborů najdete v instalačním adresáři i podadresář `Dist/`. Ten obsahuje binární distribuci _RoboZonky_. Pokročilí uživatelé mohou novou verzi _RoboZonky_ "nainstalovat" prostě zak, že stáhnou ZIP balík a rozbalí jej do tohoto adresáře. Běžným uživatelům však doporučujeme v takovém případě robota znovu načisto nainstalovat.