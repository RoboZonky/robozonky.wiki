Od verze 2.0.0 _RoboZonky_ umí odesílat e-maily jako reakci na některé události, konkrétně:

* Překročení zadaného zůstatku Zonky účtu. (`balanceTracker`)
* Nová zainvestovaná půjčka. (`investmentMade`)
* Půjčka odeslaná do externího nástroje, více viz [Integrace se Zonkoidem](https://github.com/triceo/robozonky/wiki/Integrace-se-Zonkoidem-a-CAPTCHA). (`investementRejected`, `investmentDelegated`)
* Fatální selhání robota. (`roboZonkyCrashed`)

Ve verzi 3.0.0 přibyly následující události:

* Chyba komunikace se servery. (`remoteOperationFailed`)
* Selhání démona, kdy robot pokračuje v běhu. (`roboZonkyDaemonFailed`)
* _RoboZonky_ spuštěn (`roboZonkyInitialized`) a ukončen (`roboZonkyEnding`). Doporučujeme používat jen tehdy, pokud robot běží v režimu "démon."

## Jak notifikace nastavit

Instalátor to udělá za vás. Následující řádky jsou pro ty, kdo instalátor nechtějí nebo nemohou použít.

Pro nastavení kterékoliv z e-mailových notifikací vytvořte soubor `robozonky-notifications-email.cfg` v adresáři, ze kterého robota spouštíte. Tento soubor musí obsahovat následující řádky:

* `enabled = true`; povolí zasílání e-mailů.
* `to = vase@adresa.cz`; nastaví příjemce e-mailů 
* `from = odesilatel@nekdo.cz`; nastaví odesilatele e-mailů. Některé SMTP servery, např. Seznam a Centrum, vyžadují, aby byl identický s `smtp.username` - jinak se e-mail nepovede odeslat.
* `smtp.username`, `smtp.password`, `smtp.hostname`, `smtp.port`, `smtp.requiresSslOnConnect`; popisují nastavení pro připojení k SMTP serveru, který bude e-maily odesílat. Máte-li např. účet na GMailu, podívejte se na [nastavení pro GMail](https://support.google.com/a/answer/176600?hl=en).

Dále může obsahovat třeba tyto řádky:

* `investmentRejected.enabled = true`; povolí zasílání e-mailů pro konkrétní událost. Jména jednotlivých událostí naleznete výše.
* `balanceTracker.targetBalance = 1000`; přejete-li si dostávat notifikace o zůstatku Zonky účtu, takto nastavíte hranici zůstatku, po jejímž překročení bude odeslán e-mail.
* `balanceTracker.minimumBalance = 200`; takto nastavíte hranici, pod kterou klesne-li zůstatek Zonky účtu, _RoboZonky_ vám pošle e-mail.

### Zabránění spamování

Někdy se může stát, že se v _RoboZonky_ stane hodně věcí najednou, a robot tak bude odesílat hodně e-mailů. Přejete si zabránit tomu, aby vás robot "spamoval", omezte maximální možný počet e-mailů odeslaných za hodinu. Řádek `maxHourlyEmails = 20` omezí počet e-mailů odeslaných za 1 hodinu na 20. Omezení můžete aplikovat i pro konkétní druh e-mailu, tedy třeba přidáním řádku `investmentRejected.maxHourlyEmails = 10`.

### Ukázková konfigurace

K dispozici je [ukázková konfigurace](https://gist.githubusercontent.com/triceo/5d2ea7f1f96a5b2d47dacad7baab8747/raw/robozonky-notifications.cfg). E-maily budou v češtině a nebudou obsahovat HTML ani přílohy. 

### Zastaralé souborové notifikace

_RoboZonky_ verze 3.1.0 a starší vytvářel soubory, kterými "informoval" o některých událostech - třeba o nově zainvestované půjčce. Tyto notifikace byly plně nahrazeny e-maily a ve verzi 3.2.0 byly vypnuty. Stále je ale možné je zapnout. Vytvořte konfigurační soubor ([vypadá třeba takto](https://github.com/triceo/robozonky/blob/master/robozonky-notifications/src/test/resources/com/github/triceo/robozonky/notifications/files/notifications-enabled.cfg)) a jeho umístění zadejte do systémové proměnné `robozonky.notifications.files.config.file`.