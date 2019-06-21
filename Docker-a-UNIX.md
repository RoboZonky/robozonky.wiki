Konkrétně jsem rozběhával na OSX 10.14.4

1) docker pull robozonky/robozonky

2) Spusť instalátor a nastav si hlavně credentials (e-mail a heslo).

3 Vytvoř adresář `volume/config`. Zkopíruj tam obsah adresáře, kam proběhla instalace instalátorem (podadresář dist nemusíš kopírovat).
Tzn obsah `volume/config` bude:

```
log4j2.xml             robozonky-exec.sh      robozonky-strategy.cfg robozonky.cli          robozonky.keystore     robozonky.properties
```