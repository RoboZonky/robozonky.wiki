V distribuci _RoboZonky_ najdete soubor `logback.xml`, který vypadá nějak [takhle](https://github.com/triceo/robozonky/blob/master/robozonky-app/src/main/assembly/filtered-resources/logback.xml). Ve skutečnosti se jedná o konfigurační soubor knihovny [Logback](http://logback.qos.ch), který je podrobně popsán [v dokumentaci](http://logback.qos.ch/manual/configuration.html). Tento soubor nahrajte do adresáře, ze kterého _RoboZonky_ spouštíte, a upravte podle svého uvážení.

Kompletní přehled možností nastavení logování najdete ve výše zmíněné dokumentaci, já ale přesto vypíchnu několik konkrétních změn, o kterých se domnívám, že mohou být populární.

## Jak nevytvářet žádné logovací soubory

V konfiguračním souboru je řádek, kde stojí napsáno `<appender-ref ref="FILE"/>`. Ten způsobí, že _RoboZonky_ vytvoří každou další minutu nový log soubor. Nepřejete-li si, aby se tak dělo, odstraňte tento řádek. _RoboZonky_ poté bude logovat pouze do konzole.

## Jak změnit frekvenci vytváření logovacích souborů

Pokud považujete výše uvedenou radu za příliš brutální, můžete logování pouze omezit na delší časové úseky. V takovém případě najděte v souboru text `%d{yyyyMMddHHmm}` a nahraďte jej za `%d{yyyyMMddHH}` pro logování po hodinách, `%d{yyyyMMdd}` pro logování po dnech, atd.

## Jak snížit množství logovaných informací

Přijde-li vám, že toho _RoboZonky_ do souborů ukládá příliš, ani to není problém omezit. Na řádku, který říká `<root level="TRACE">` stačí nahradit slovo `TRACE` za `DEBUG` nebo (ještě úsporněji) `INFO`. Ani jedno z toho však nelze doporučit - pokud byste se někdy rozhodli hlásit v _RoboZonky_ nějakou chybu, bez dostatečně podrobného logu bude velmi těžké (ne-li nemožné) odhalit, co se stalo.

## Jak změnit složku pro ukládání logovacích souborů

Pokud se vám ve složce, kde máte robozonky, hromadí velké množství logů a znepříjemňuje tak vyhledávání .invested souborů, je zde možnost přesměrovat logování do nějaké podsložky. Do souboru logback.xml je potřeba nadefinovat property HOME_ROBO (nebo ji nazvěte i jinak) a následně ji uvést do cesty logu:

``<configuration>``

``<property name="HOME_ROBO" value="C:\\Downloads\\robozonky\\logs" />``

``...``

``<appender name="FILE" class="ch.qos.logback.core.rolling.RollingFileAppender">``

``<file>${HOME_ROBO}/robozonky.log</file>``

``<rollingPolicy class="ch.qos.logback.core.rolling.TimeBasedRollingPolicy">``

``<fileNamePattern>${HOME_ROBO}/robozonky.%d{yyyyMMddHHmm}.log</fileNamePattern>``