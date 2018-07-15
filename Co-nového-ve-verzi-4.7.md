_RoboZonky 4.7.0_, vydán 15. července 2018, přináší mnohá vylepšení zejména v oblasti notifikací a bohužel také některé zpětně kompatibilní změny. Uživatelé Dockeru budou muset udělat ruční změny v nastavení, ostatním doporučujeme použít instalátor.

## Novinky a vylepšení

* _RoboZonky_ nově posílá e-mailové notifikace ve formátu HTML. Pokud je váš e-mailový klient nepodporuje, původní obsah notifikací zůstává pro všechny případy zachován.
* Ani při výpadku _Zonky_ již nemůže nastat situace, že robot některé notifikace odešle vícekrát.
* Nově podporujeme pro odesílání e-mailů i neautentizované SMTP servery. To potěší zejména majitele domácích serverů.
* Výpočty v notifikacích jsou nyní přesnější, neboť se _RoboZonky_ naučil správně uhodnout datum zainvestování půjčky. (_Zonky_ jej v API v některých případech nemá.)
* _RoboZonky_ má nový nástroj [změnu hesel resp. testování konfigurace](https://github.com/RoboZonky/robozonky/wiki/Zm%C4%9Bna-hesla-na-Zonky-a-jin%C3%A9-zm%C4%9Bny-konfigurace).
* A k tomu všemu by měl být robot zase o něco rychlejší a méně náročný na paměť.

## Na co se připravit

Tato verze vyžaduje několik změn v tom, jak robota spouštíte. Některé se dají udělat ručně, přesto však doporučujeme nechat instalátor vygenerovat zcela novou konfiguraci.

* Na příkazovém řádku už neexistuje přepínač `-u`. Místo toho se používá přepínač `-g`, který odkazuje na zabezpečené úložiště. Díky tomu budete mít i lépe zabezpečené heslo k _Zonky_.
* Stejně tak už na příkazovém řádku nefunguje volba `daemon`. Tento řádek stačí smazat ze souboru `robozonky.cli` nebo použít instalátor.
* Konfigurace e-mailových notifikací nově patří přímo na příkazovou řádku, konkrétně přepínač `-i` a za ním URL k souboru s konfigurací. (Původně se notifikace konfigurovaly přes soubor `robozonky.properties`, který nově ztrácí na důležitosti.)
