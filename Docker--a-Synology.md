Tento návod nepopisuje všechny možnosti aplikace Docker pro Synology. Popisuje pouze nastavení, která je skutečně nutné vytvořit nebo změnit pro běh _RoboZonky_.

## Testováno na: 

* Synology DS416play - oficiálně není v tomto typu Docker podporován.
* Docker pro Synology: [Docker-x64-17.05.0-0394.spk](https://usdl.synology.com/download/Package/spk/Docker/).
* [Popis a návod na Docker Synology s obrázky a v češtině.](https://www.synology.com/cs-cz/knowledgebase/DSM/help/Docker/docker_desc)

**Nefunguje na Synology s procesory ARM.**

## Instalace RoboZonky

Nejprve nainstalujte aplikaci _Docker_ standardní cestou (pokud je Docker podporován) nebo zkuste odkazy viz výše.

Následně vytvořte adresář pro konfigurační soubory, např. `/volume1/ROBOZONKY/DOCKER`. Sem překopírujte konfigurační soubory - nejjednodušší je vytvořit si celou [instalaci pomocí instalátoru](https://github.com/RoboZonky/robozonky/wiki/Jak-RoboZonky-spustit#nov%C3%A1-instalace) třeba ve _Windows_ a pak překopírovat již vytvořené soubory:

* `robozonky.cli` - v tomto souboru je potřeba správně upravit cesty do adresáře s konfigurací. V našem případě na `/volume1/ROBOZONKY/DOCKER`.
* `robozonky-strategy.cfg` beze změn, existuje-li.
* `robozonky-notifications.cfg`, máte-li povolené [e-mailové notifikace](https://github.com/RoboZonky/robozonky/wiki/E-mailov%C3%A9-notifikace).
* `log4j2.xml` [odsud](https://raw.githubusercontent.com/RoboZonky/robozonky/master/robozonky-cli/src/main/resources/log4j2.xml) beze změn.
* `robozonky.properties` beze změn.
* `robozonky.keystore` beze změn.
* Adresář `Google`, máte-li povolenou [integraci se _Stonky_](https://github.com/RoboZonky/robozonky/wiki/Jak-nastavit-integraci-se-Stonky).

## Instalace _RoboZonky_ _Docker_ image

V menu "Registr" najděte a stáhněte "robozonky/robozonky - RoboZonky’s single-user daemon". Ikona "Stáhnout - vytvoření image" umožní zvolit konkrétní verzi _RoboZonky_. Doporučujeme "Latest", viz [přehled všech variant](https://github.com/RoboZonky/robozonky/wiki/RoboZonky-v-Dockeru). Požadovanou variantu _RoboZonky_ hledejte v menu "Obrázek".

V menu "spustit" následně nastavte zejména tyto hodnoty:
* Název kontejneru. (Např. `ROBOZONKY-Latest`)
* V "Rozšířená nastavení:" povolte automatické restartování. Po případném restartu Synology se kontejner spustí automaticky.)
* V "Svazek:" na sebe navažte složky: 
    - `ROBOZONKY/DOCKER` na `/volume1/ROBOZONKY/DOCKER`.
    - `ROBOZONKY/DOCKER` na `/var/robozonky`.
    - `ROBOZONKY/DOCKER` na `/etc/robozonky`. (nově ve verzi Robozonky 5.0.0)
* V "Prostředí (Proměnné)" upravte položku `CONFIG_DIRECTORY` na cestu ke složce, kde jsou uložené konfigurační soubory. V našem případě `/volume1/ROBOZONKY/DOCKER`.

Ostatní hodnoty můžete nechat beze změn. Nezapomeňte vše uložit.

## Spuštění kontejneru

V menu "Zásobník" (asi myšleno jako "Kontejner" :-)) dvakrát klikněte na kontejner a zde spustťe kliknutím na "Spustit". Případně lze před spuštěním v seznamu kontejnerů ještě upravovat zadané hodnoty v předešlém kroku.