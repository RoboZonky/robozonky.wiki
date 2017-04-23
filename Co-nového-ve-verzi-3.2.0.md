_RoboZonky_ 3.2.0, vydán 14. dubna 2017, přináší celou řadu vylepšení a opravuje některé chyby. Stávajícím uživatelům doporučujeme čistou instalaci přes instalátor. A co je konkrétně nového?

## Úpravy v notifikacích

_RoboZonky_ nově umí notifikovat o stavu zůstatku. Kromě toho nyní již nevytváří souborové notifikace (soubory `invested`, `delegated` atd.), ale je to možné [zapnout](https://github.com/triceo/robozonky/wiki/E-mailov%C3%A9-notifikace#zastaral%C3%A9-souborov%C3%A9-notifikace). Ve zkušebním režimu pak _RoboZonky_ nebude mylně informovat o tom, že provedl novou investici.

## Lepší zabezpečení

_RoboZonky_ nově nevyžaduje na příkazové řádce heslo - neuvedete-li ho, zeptá se na něj při spuštění. [Vzdálená správa](https://github.com/triceo/robozonky/wiki/Vzd%C3%A1len%C3%BD-monitoring-a-spr%C3%A1va) je nově ve výchozím nastavení vypnutá. Kromě toho z příkazové řádky zmizela většina systémových proměnných, ty se přesunuly do [vedlejších souborů](https://github.com/triceo/robozonky/wiki/Struktura-instala%C4%8Dn%C3%ADho-adres%C3%A1%C5%99e). Pokud vám přestalo fungovat nastavení logování, přečtěte si úvod stránky [Jak nastavit logování](https://github.com/triceo/robozonky/wiki/Jak-nastavit-logov%C3%A1n%C3%AD).

## Lepší podpora pro Windows

Různí uživatelé hlásili problémy se spouštěním _RoboZonky_ z nejrůznějších adresářů na Windows. Tyto problémy byly v _RoboZonky_ 3.2.0 odstraněny. Zároveň je nyní možné mít na jednom počítači spuštěno více instancí _RoboZonky_.

## Nový formát Drools strategie

Pokročilí uživatelé _RoboZonky_ již možná objevili možnost [editovat strategii v Excelu](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie#rozhodovac%C3%AD-tabulky). Pro tyto uživatele přináší _RoboZonky_ 3.2.0 užitečné rozšíření - půjčky je nově možné filtrovat podle dodatečných parametrů, jako je kraj klienta nebo původ jeho hlavního příjmu.

Přejeme veselé Zonkování!