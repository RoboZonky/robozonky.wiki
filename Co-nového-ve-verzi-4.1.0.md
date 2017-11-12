_RoboZonky 4.1.0_, vydán 12. listopadu 2017, přináší další možnosti pro konfiguraci strategie a dodatečné e-mailové notifikace. Kromě toho opravuje mnoho chyb, díky čemuž je robot stabilnější než kdykoliv předtím. Stávajícím uživatelům doporučujeme přejít na novou verzi, a to ideálně za použití instalátoru.

## A teď o trochu detailněji

### Změny ve strategii

Do strategie a [webového konfigurátoru](https://robozonky.github.io/robozonky/konfigurace-strategie/) přibyla:
* Možnost filtrovat půjčky a participace podle toho, kolik již uplynulo času od jejich zainvestování.
* Možnost filtrovat participace podle toho, kolik % splátek ještě zbývá.

Strategie také nově na vybraných místech povoluje nadbytečné mezery, filtry tak jdou lépe zarovnávat. Navíc strategie umožňuje určit minimální verzi _RoboZonky_, se kterou je strategie kompatibilní.

Strategie, vytvořené pro _RoboZonky 4.0_, by měly i nadále fungovat beze změn.

### Změny v e-mailových notifikacích

Dovolíme si také upozornit na následující novinky v e-mailových notifikacích:
* _RoboZonky_ nově umí notifikovat zesplatněné půjčky.
* Notifikace o návratu půjčky ke standardnímu splátkovému kalendáři už nebude odesílána, pokud předtím neodešla notifikace o prodlení.

### Změny v instalátoru

Jako poslední významnou změnu je nutné uvést, že instalátor již negeneruje soubory `run.bat` resp. `run.sh` - místo toho se nové spouštěcí soubory jmenují `robozonky-exec.bat` resp. `robozonky-exec.sh`. K této změně došlo, aby v seznamu procesů vašeho operačního systému nově bylo slovo "robozonky" vidět hned na začátku, a proces robota tedy šlo jednoduše identifikovat.

Uživatelům Linuxu pak instalátor trochu zjednoduší nastavení _RoboZonky_ jako systémové služby. Při instalaci na Linuxu instalátor nově generuje soubory `robozonky-systemd.service` a `robozonky-upstart.conf` pro [systemd](https://www.freedesktop.org/wiki/Software/systemd/) resp. [Upstart](http://upstart.ubuntu.com/).
