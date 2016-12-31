_RoboZonky_ je aplikace příkazové řádky, napsaná v jazyce _Java_. Pro jeho spuštění si budete muset nejdřív nainstalovat tzv. Java runtime, a to ve verzi 8 nebo novější. [Jak nainstalovat Javu](https://java.com/en/download/help/download_options.xml) se dozvíte přímo na stránkách výrobce.

Když už Javu máte, musíte si [_RoboZonky_ stáhnout](http://triceo.github.io/robozonky/) a stažený soubor rozbalit do nějakého adresáře - říkejme mu třeba `C:\robozonky`. (Kolegové Linuxáci nechť mi odpustí.) V tomhle adresáři potom najdete soubor `robozonky.bat`, jímž se _RoboZonky_ spustí a vypíše něco jako tohle:

    usage: robozonky.sh [-a <Amount to invest>] [-c <Delay in seconds before
       new loans are made available for investing.>] [-d <Dry run
       balance>] -g <Guarded file> | -u <Zonky username> -l <Single loan
       ID> | -s <Investment strategy> -p <Guarded password> [-r <Seconds
       before expiration>]  [-t]  [-x <'tool:token'>] [-z <The
       longest amount of time in minutes for which Zonky is allowed to
       sleep.>]
     -a,--amount <Amount to invest>
     Amount to invest to a single loan when ignoring strategy.
     -c,--closed-season <Delay in seconds before new loans are made available
     for investing.>   Allows to override the default CAPTCHA loan delay.
     -d,--dry <Dry run balance>
     Simulate the investments, but never actually spend money.
     -g,--guarded <Guarded file>
     Path to secure file that contains username, password etc.
     -l,--loan <Single loan ID>
     Ignore strategy, invest to one specific loan and exit.
     -p,--password <Guarded password>
     Used to connect to the Zonky server, or to read the secure storage.
     -r,--refresh <Seconds before expiration>
     Once logged in, RoboZonky will never log out unless login expires. Use
     with caution.
     -s,--strategy <Investment strategy>
     Points to a resource holding the investment strategy configuration.
     -t,--fault-tolerant
     RoboZonky will not report errors if it thinks Zonky is down. Use with
     caution.
     -u,--username <Zonky username>
     Used to connect to the Zonky server.
     -x,--external <'tool:token'>
     Use external tool to confirm investments.
     -z,--zonk <The longest amount of time in minutes for which Zonky is
     allowed to sleep.>     
     Allows to override the default length of sleep period.

Věřte nebo ne, ale to znamená, že je všechno relativně v pořádku. Jedná se o výpis všech možností nastavení. Teď už jen stačí _RoboZonky_ správně nakonfigurovat. Pro první spuštění _RoboZonky_ byste si mohli vystačit s něčím jako je tohle:

    robozonky.bat -s [strategie] -u [jmeno] -p "[heslo]"

Poté, co místo `[strategie]` napíšete cestu k [souboru investiční strategie](https://github.com/triceo/robozonky/wiki/Jak-vypad%C3%A1-investi%C4%8Dn%C3%AD-strategie), místo `[jmeno]` dáte své _Zonky_ uživatelské jméno a `[heslo]` nahradíte vaším _Zonky_ heslem, máte hotovo. Stačí zmáčknout `Enter`. Ale pozor - _RoboZonky_ potom začne **opravdu, naživo a nenávratně investovat**!

Naštěstí to ale nebude dělat pořád. Podívá se, do čeho může investovat, a pokud nenajde žádné půjčky odpovídající strategii nebo pokud utratí všechny vaše peníze, ukončí se. **Budete-li chtít, aby začal investovat znovu, budete jej muset znovu spustit!**

Opakované spouštění úloh si každý operační systém řeší po svém, a _RoboZonky_ vám s tím už nepomůže. Můžete se podívat, jak se to dělá [ve Windows](https://msdn.microsoft.com/en-us/library/windows/desktop/aa384006(v=vs.85).aspx) a jak [v Linuxu](https://en.wikipedia.org/wiki/Cron). A díky tomu, že si to nastavíte sami, si můžete také sami určit, jak často se _RoboZonky_ bude spouštět. Jednou za minutu se plně osvědčilo.