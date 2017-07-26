_RoboZonky_ je aplikace příkazové řádky, napsaná v jazyce _Java_. Pro jeho spuštění si budete muset nejdřív nainstalovat tzv. Java runtime, a to ve verzi 8 nebo novější. [Jak nainstalovat Javu](https://java.com/en/download/help/download_options.xml) se dozvíte přímo na stránkách výrobce.

Když už Javu máte, máte dvě možnosti - jako začínající uživatel si můžete stáhnout grafický instalátor, který vás provede prvním nastavením RoboZonky. Pokročilí uživatelé počítačů nebo uživatelé předchozích verzí _RoboZonky_ by pak měli sáhnout po čisté ZIP distribuci.

## Nová instalace

Na [webových stránkách](http://www.robozonky.cz) najděte soubor označený "Instalátor" a stáhněte jej. Předpokládejme, že se ten stažený soubor ve vašem počítači jmenuje `robozonky-instalator.jar`. Spusťte jej tak, že zadáte do příkazové řádky následující:

`java -jar robozonky-instalator.jar`

V některých případech bude stačit na soubor pouze dvakrát poklepat. Nato se otevře grafický instalátor, který vás provede všemi kroky k nastavení robota. Bude se vás ptát i na [investiční strategii](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie).

Po instalaci robota naleznete v cílovém adresáři soubor `run.bat` nebo `run.sh`, který stačí běžným způsobem spustit.

### Aktualizace

Výše popsaný instalátor nedoporučujeme používat pro aktualizace - namísto toho si stáhněte z webových stránek ZIP distribuci a rozbalte ji do adresáře `Dist/` ve vaší instalaci _RoboZonky_. Nedošlo-li v nové verzi _RoboZonky_ k zásadním změnám, vše bude fungovat jako předtím.

## Pro pokročilé

### Pokročilé možnosti instalátoru

Potřebujete-li _RoboZonky_ nainstalovat na serveru nebo někde jinde, kde máte pouze přístup ke konzoli, spusťte instalátor takto:

`java -jar robozonky-instalator.jar -console`

Před koncem instalátoru je také možné vygenerovat konfiguraci pro automatickou instalaci _RoboZonky_. Za předpokladu, že se takto vygenerovaný soubor jmenuje `auto-install.xml`, můžete automatickou instalaci spustit takto:

`java -jar robozonky-instalator.jar auto-install.xml`

### Ruční instalace

Nejprve si musíte [_RoboZonky_ stáhnout](http://triceo.github.io/robozonky/) a stažený soubor rozbalit do nějakého adresáře - říkejme mu třeba `C:\robozonky`. (Kolegové Linuxáci nechť mi odpustí.) V tomhle adresáři potom najdete soubor `robozonky.bat`, jímž se _RoboZonky_ spouští. Přesvědčte se, že máte [správně nastavenou proměnnou](http://stackoverflow.com/questions/2025290/what-is-java-home-how-does-the-jvm-find-the-javac-path-stored-in-java-home) `JAVA_HOME`. Po spuštění _RoboZonky_ vypíše něco jako tohle:

    Usage: robozonky.bat [options] [command] [command options]
    Options: ...

Věřte nebo ne, ale to znamená, že je všechno relativně v pořádku. Jedná se o výpis všech možností nastavení. Teď už jen stačí _RoboZonky_ správně nakonfigurovat. Robot má několik režimů, ve kterých dokáže pracovat, a následující kapitola popíše ten hlavní.

#### _RoboZonky_ jako démon

V režimu "démon" bude _RoboZonky_ kontrolovat neustále kontrolovat tržiště a okamžitě reagovat na nové půjčky, které tam objeví. Aby se to stalo, musíte _RoboZonky_ spustit nějak takhle:

    robozonky.bat -u "jmeno" -p "heslo" daemon -s "strategie"

Poté, co místo `strategie` napíšete cestu k [souboru investiční strategie](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie), místo `jmeno` dáte své _Zonky_ uživatelské jméno a `heslo` nahradíte vaším _Zonky_ heslem, máte hotovo. Stačí zmáčknout `Enter`. Ale pozor - _RoboZonky_ potom začne **opravdu, naživo a nenávratně investovat**!

Grafický instalátor (viz výše) automaticky nastavuje _RoboZonky_ do režimu "démon".

#### "Starý" _RoboZonky_ 

_RoboZonky_ 2 a starší neznal režim "démon". Místo toho bylo nutné robota pro každou kontrolu tržiště znovu spustit. Ve verzi 3 je to stále možné, spustíte-li robota takhle:

    robozonky.bat -u "jmeno" -p "heslo" single -s "strategie"

Ve verzi 4.0.0 a pozdějších už tato možnost zcela chybí.

### Systémové služby

Pro uživatele Linuxu máme ukázkovou konfiguraci _RoboZonky_ jako systémové služby ve [Fedoře](https://github.com/triceo/robozonky/blob/master/robozonky-app/src/main/assembly/resources/examples/services/robozonky-systemd.service) a v [Debianu](https://github.com/triceo/robozonky/blob/master/robozonky-app/src/main/assembly/resources/examples/services/robozonky-upstart.conf) (Ubuntu, Synology, ...). Před použitím na svém konkrétním systému, prosím, upravte podle svých potřeb.

Pro uživatele Windows nemáme v tomto ohledu nic, ale oceníme, pokud se v této problematice někdo z vás vyzná a _RoboZonky_ to naučí.