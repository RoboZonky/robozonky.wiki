**Integrace se Stonky byla ve verzi 5.4.0 odstraněna, neboť _Zonky_ již v API neposkytuje potřebné informace.**

***

_Stonky ("Statistics for Zonky")_ je rozšíření pro Google Sheets, které umí analyzovat vaše Zonky portfolio a vizualizovat celou řadu velmi zajímavých a užitečných statistik. Mnohem více, než se asi dá očekávat od dashboardu na _zonky.cz_. 

Pro nastavení integrace se _Stonky_ budete muset dát _RoboZonky_ svolení k přístupu k vašemu Google účtu. To nejlépe uděláte přes instalátor, který vás celým procesem provede. Po nastavení přístupu pak jednou denně, většinou krátce po půlnoci, dojde k aktualizaci dat ve vašem Google účtu - hledejte složku s názvem `Stonky pro účet '...'`

Pokud se rozhodnete instalátor nepoužít, následující řádky jsou pro vás.

## Nastavení pro pokročilé

Budete potřebovat [_konfigurační nástroj RoboZonky_](https://github.com/RoboZonky/robozonky/wiki/Zm%C4%9Bna-hesla-na-Zonky-a-jin%C3%A9-zm%C4%9Bny-konfigurace). Pro nastavení přístupu ke Google účtu jej spusťte takhle:

    java -jar robozonky-distribution-cli-4.8.0-full.jar google-sheets-credentials -u franta.voprsalek@seznam.cz

Řetězec `4.8.0` nahraďte verzí nástroje, kterou používáte, a `franta.voprsalek@seznam.cz` samozřejmě nahraďte vaším investorským přihlašovacím jménem do _Zonky_. Dále následujte instrukce na obrazovce. Až aplikace doběhne, najděte nově vytvořený adresář `Google`, obsahující přihlašovací údaje k vašemu Google účtu. Ten, včetně jeho obsahu, zkopírujte do pracovního adresáře, odkud _RoboZonky_ spouštíte, a střežte je jako oko v hlavě.

Nyní můžete _RoboZonky_ spustit a nechat běžet jako obvykle.

## Vynucení konkrétní verze _Stonky_

_RoboZonky_ bude vždy používat tu nejnovější verzi _Stonky_. Máte-li nějaký důvod zůstat na nějaké předchozí, přidejte následující řádek do souboru `robozonky.properties`, který pro vás vygeneroval instalátor:

    robozonky.stonky.master_gdrive_id = $ID

`$ID` zde nahraďte za `Unique ID` pro vámi zvolenou verzi ze [seznamu verzí _Stonky_](https://docs.google.com/spreadsheets/d/1ipnVJ7jehwwGLTY-Oi0eHwyfyjCNCoQGOz0oO_9Pp80/edit#gid=0). (Sloupec `E`.)