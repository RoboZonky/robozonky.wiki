_RoboZonky_ 4.7.0 přišel s novým nástrojem pro příkazovou řádku, který umožňuje měnit některá nastavení robota bez použití instalátoru. Tento dokument poskytuje základní informace k tomu, jak nástroj použít. Mějte však na paměti, že:

* použití instalátoru je stále preferovaná varianta, nejste-li pokročilý uživatel, a
* nástroj dělá nevratné změny v instalaci _RoboZonky_. Doporučujeme uložit si bokem její kopii. 


## Jak se nástroj používá

1. Mějte nainstalovanou Javu.
2. Přepněte se do adresáře, kde máte _RoboZonky_ nainstalovaný.
3. Stáhněte si [konfigurační nástroj pro _RoboZonky_](https://repo1.maven.org/maven2/com/github/robozonky/distribution/robozonky-distribution-cli/) ve verzi, kterou používáte.
4. Spusťte jej takto: `java -jar robozonky-distribution-cli-${VERZE}-full.jar`

Jako odpověď dostanete výpis, který bude vypadat nějak takhle:

    Welcome to the RoboZonky command-line configuration and validation tool.
    This is a tool for the brave. Create a backup copy of RoboZonky or use RoboZonky installer instead.
    Command line parsing failed: You must specify a command. See usage.
    Usage: java -jar robozonky-distribution-cli-4.7.1-full.jar [options] [command] [command options]
    ...

Místo `...` dostanete výpis všech dostupných funkcí programu. Spuštění programu tak, aby změnil heslo, které robot používá pro komunikaci se Zonky, zařídíte např. takhle: 

    java -jar robozonky-distribution-cli-4.7.1-full.jar zonky-credentials -k robozonky.keystore -s MASTER_HESLO -u ZONKY_UZIVATEL -p ZONKY_HESLO 