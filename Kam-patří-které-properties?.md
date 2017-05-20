Téma proměnných prostředí (`properties`) v _RoboZonky_ je určeno pokročilým uživatelům. Používáte-li instalátor, nic z informací zde uvedených nebudete potřebovat - instalátor udělá veškerá potřebná nastavení automaticky.

## Druhy proměnných prostředí

Z hlediska _RoboZonky_ rozlišujeme dva druhy proměnných prostředí. Proměnné definované Javou musí být zavedeny v okamžiku startu JVM, a musí proto být uvedeny na příkazové řádce. Proměnné definované v _RoboZonky_ se inicializují v okamžiku startu robota nebo později, a stačí je tedy uvést v souboru `robozonky.properties`, viz níže.

## Proměnné definované Javou a jinými nástroji

Tyto proměnné je potřeba zadat přímo při spouštění Javy na příkazový řádek, a to ve formátu `-Dpromenna=hodnota`. Mezi tyto proměnné patří např. cesta k souboru logování (`logback.configurationFile`).

Speciálním případem pak jsou proměnné pro [JMX](https://github.com/triceo/robozonky/wiki/Vzd%C3%A1len%C3%BD-monitoring-a-spr%C3%A1va), které stačí uložit do souboru `management.properties`, je-li cesta k němu uložena v proměnné prostředí `com.sun.management.config.file`.

## Proměnné definované v _RoboZonky_

Proměnné, jejichž název začíná na `robozonky`, stačí uvést do souboru `robozonky.properties` - cesta k tomuto souboru musí být uložena v proměnné `robozonky.properties.file` způsobem výše popsaným.

Seznam proměnných, které je možné takto použít, je z větší části uložen [ve zdrojovém kódu](https://github.com/triceo/robozonky/blob/master/robozonky-api/src/main/java/com/github/triceo/robozonky/internal/api/Settings.java#L40).