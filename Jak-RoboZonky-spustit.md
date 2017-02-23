_RoboZonky_ je aplikace příkazové řádky, napsaná v jazyce _Java_. Pro jeho spuštění si budete muset nejdřív nainstalovat tzv. Java runtime, a to ve verzi 8 nebo novější. [Jak nainstalovat Javu](https://java.com/en/download/help/download_options.xml) se dozvíte přímo na stránkách výrobce.

Když už Javu máte, musíte si [_RoboZonky_ stáhnout](http://triceo.github.io/robozonky/) a stažený soubor rozbalit do nějakého adresáře - říkejme mu třeba `C:\robozonky`. (Kolegové Linuxáci nechť mi odpustí.) V tomhle adresáři potom najdete soubor `robozonky.bat`, jímž se _RoboZonky_ spustí a vypíše něco jako tohle:

    Usage: robozonky.bat [options] [command] [command options]
    Options: ...

Věřte nebo ne, ale to znamená, že je všechno relativně v pořádku. Jedná se o výpis všech možností nastavení. Teď už jen stačí _RoboZonky_ správně nakonfigurovat. Robot má několik režimů, ve kterých dokáže pracovat, a následující kapitola popíše ten hlavní.

## _RoboZonky_ jako démon

V režimu "démon" bude _RoboZonky_ kontrolovat neustále kontrolovat tržiště a okamžitě reagovat na nové půjčky, které tam objeví. Aby se to stalo, musíte _RoboZonky_ spustit nějak takhle:

    robozonky.bat -u "jmeno" -p "heslo" daemon -s "strategie"

Poté, co místo `strategie` napíšete cestu k [souboru investiční strategie](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie), místo `jmeno` dáte své _Zonky_ uživatelské jméno a `heslo` nahradíte vaším _Zonky_ heslem, máte hotovo. Stačí zmáčknout `Enter`. Ale pozor - _RoboZonky_ potom začne **opravdu, naživo a nenávratně investovat**!

## "Starý" _RoboZonky_ 

_RoboZonky_ 2 a starší neznal režim "démon". Místo toho bylo nutné robota pro každou kontrolu tržiště znovu spustit. To je možné i nadále, pokud robota spustíte takto:

    robozonky.bat -u "jmeno" -p "heslo" single -s "strategie"

## Systémové služby

Pro uživatele Linuxu máme ukázkovou konfiguraci _RoboZonky_ jako systémové služby ve [Fedoře](https://github.com/triceo/robozonky/blob/master/robozonky-app/src/main/assembly/resources/examples/services/robozonky-systemd.service) a v [Debianu](https://github.com/triceo/robozonky/blob/master/robozonky-app/src/main/assembly/resources/examples/services/robozonky-upstart.conf) (Ubuntu, Synology, ...). Před použitím na svém konkrétním systému, prosím, upravte podle svých potřeb.

Pro uživatele Windows nemáme v tomto ohledu nic, ale oceníme, pokud se v této problematice někdo z vás vyzná a _RoboZonky_ to naučí.