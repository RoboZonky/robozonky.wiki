_RoboZonky_ je aplikace příkazové řádky, napsaná v jazyce _Java_. Jako začínající uživatel si můžete stáhnout grafický instalátor, který vás provede prvním nastavením RoboZonky. Pokročilí uživatelé počítačů nebo uživatelé předchozích verzí _RoboZonky_ by pak měli sáhnout po čisté ZIP distribuci.

Pokud jste si stáhli _RoboZonky_ bez vnořené Javy, pro spuštění _RoboZonky_ si ji budete muset nejdřív [nainstalovat, a to ve verzi 11 nebo novější](https://adoptopenjdk.net/).

## Nová instalace

Na [webových stránkách](http://www.robozonky.cz) si stáhněte instalátor. Předpokládejme, že se ten stažený soubor ve vašem počítači jmenuje `robozonky-instalator.zip` a je to archiv ve formátu ZIP. Ten nejprve rozbalte a v nově vzniklém adresáři spusťte soubor `install-robozonky.bat` nebo `install-robozonky.sh`. 

Nato se otevře grafický instalátor, který vás provede všemi kroky k nastavení robota. Bude se vás ptát i na [investiční strategii](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie). _Zonky_ také vyžaduje dvoufaktorovou autentizaci, přečtete si proto [postup k získání autorizačního kódu](https://github.com/RoboZonky/robozonky/wiki/2FA-a-RoboZonky), na který se instalátor bude ptát.

Po instalaci robota naleznete v cílovém adresáři soubor `robozonky-exec.bat` nebo `robozonky-exec.sh`, který stačí běžným způsobem spustit.

### Aktualizace

Výše popsaný instalátor nedoporučujeme používat pro aktualizace - namísto toho si stáhněte z webových stránek ZIP distribuci a rozbalte ji do adresáře `dist/` ve vaší instalaci _RoboZonky_. Nedošlo-li v nové verzi _RoboZonky_ k zásadním změnám, vše bude fungovat jako předtím.

## Pro pokročilé

### Pokročilé možnosti instalátoru

Potřebujete-li _RoboZonky_ nainstalovat na serveru nebo někde jinde, kde máte pouze přístup ke konzoli, spusťte instalátor takto:

`install-robozonky.bat -console`

Před koncem instalátoru je také možné vygenerovat konfiguraci pro automatickou instalaci _RoboZonky_. Za předpokladu, že se takto vygenerovaný soubor jmenuje `auto-install.xml`, můžete automatickou instalaci spustit takto:

`install-robozonky.bat auto-install.xml`