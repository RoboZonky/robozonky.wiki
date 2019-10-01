_RoboZonky_ je aplikace příkazové řádky, napsaná v jazyce _Java_. Pro jeho spuštění si budete muset nejdřív nainstalovat tzv. Java runtime, a to ve verzi 8 nebo novější. [Jak nainstalovat Javu](https://java.com/en/download/help/download_options.xml) se dozvíte přímo na stránkách výrobce.

Když už Javu máte, máte dvě možnosti - jako začínající uživatel si můžete stáhnout grafický instalátor, který vás provede prvním nastavením RoboZonky. Pokročilí uživatelé počítačů nebo uživatelé předchozích verzí _RoboZonky_ by pak měli sáhnout po čisté ZIP distribuci.

## Nová instalace

Na [webových stránkách](http://www.robozonky.cz) najděte soubor označený "Instalátor" a stáhněte jej. Předpokládejme, že se ten stažený soubor ve vašem počítači jmenuje `robozonky-instalator.jar`. Spusťte jej tak, že zadáte do příkazové řádky následující:

`java -jar robozonky-instalator.jar`

V některých případech bude stačit na soubor pouze dvakrát poklepat. Nato se otevře grafický instalátor, který vás provede všemi kroky k nastavení robota. Bude se vás ptát i na [investiční strategii](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie).

Od září 2019 _Zonky_ vyžaduje dvoufaktorovou autentizaci. Přečtete si proto [postup k získání autorizačního kódu](https://github.com/RoboZonky/robozonky/wiki/2FA-a-RoboZonky), na který se instalátor bude ptát.

Po instalaci robota naleznete v cílovém adresáři soubor `robozonky-exec.bat` nebo `robozonky-exec.sh`, který stačí běžným způsobem spustit.

### Aktualizace

Výše popsaný instalátor nedoporučujeme používat pro aktualizace - namísto toho si stáhněte z webových stránek ZIP distribuci a rozbalte ji do adresáře `Dist/` ve vaší instalaci _RoboZonky_. Nedošlo-li v nové verzi _RoboZonky_ k zásadním změnám, vše bude fungovat jako předtím.

## Pro pokročilé

### Pokročilé možnosti instalátoru

Potřebujete-li _RoboZonky_ nainstalovat na serveru nebo někde jinde, kde máte pouze přístup ke konzoli, spusťte instalátor takto:

`java -jar robozonky-instalator.jar -console`

Před koncem instalátoru je také možné vygenerovat konfiguraci pro automatickou instalaci _RoboZonky_. Za předpokladu, že se takto vygenerovaný soubor jmenuje `auto-install.xml`, můžete automatickou instalaci spustit takto:

`java -jar robozonky-instalator.jar auto-install.xml`

### Systémové služby

Od verze _RoboZonky 4.1.0_ nově instalátor na Linuxu generuje konfiguraci pro _systemd_ a _Upstart_. Pro uživatele Windows nemáme v tomto ohledu nic, ale oceníme, pokud se v této problematice někdo z vás vyzná a _RoboZonky_ to naučí.