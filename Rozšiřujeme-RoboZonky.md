Počínaje _RoboZonky 2.0.0_, robot má jasně definované stabilní API, které mohou třetí strany použít k rozšíření robota o nové funkce. Toto API má tři primární vstupní body, implementující standardní [Java SPI](https://docs.oracle.com/javase/tutorial/ext/basics/spi.html):

* [InvestmentStrategyService](https://github.com/RoboZonky/robozonky/blob/master/robozonky-api/src/main/java/com/github/robozonky/api/strategies/InvestmentStrategyService.java) pro implementaci vlastního typu investiční strategie.
* [ConfirmationProviderService](https://github.com/RoboZonky/robozonky/blob/master/robozonky-api/src/main/java/com/github/robozonky/api/confirmations/ConfirmationProviderService.java) pro integraci investičního mechanismu s aplikacemi třetích stran.
* [ListenerService](https://github.com/RoboZonky/robozonky/blob/master/robozonky-api/src/main/java/com/github/robozonky/api/notifications/ListenerService.java) pro implementaci vlastních notifikačních mechanismů.

Ve verzi 3.0.0 přibyl další vstupní bod:

* [MarketplaceService](https://github.com/RoboZonky/robozonky/blob/master/robozonky-api/src/main/java/com/github/robozonky/api/marketplaces/MarketplaceService.java) pro implementaci vlastních zdrojů půjček, jako např. _Pushbullet_.

Každý z těchto mechanismů má v _RoboZonky_ výchozí implementaci, ze které se můžete poučit. Postupujte podle pokynů v `JavaDocu` a držte se všech doporučení.

## Distribuce rozšíření

Za rozšíření `RoboZonky` je považován standardní `JAR` soubor, který nevyžaduje žádné externí závislosti. Jedinou výjimkou je `com.github.robozonky:robozonky-api`, kterou naopak obsahovat nesmí. Tato knihovna je přímo součástí `RoboZonky` a představuje stabilní API, na které se můžete při psaní rozšíření plně spolehnout. `JAR` soubor, splňující výše uvedené podmínky, stačí nahrát do adresáře `extensions` v _RoboZonky_. Robot pak při spuštění tento soubor automaticky načte a inicializuje.