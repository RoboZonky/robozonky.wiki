_RoboZonky_ má několik užitečných možností, jak zvýšit zabezpečení hesla. Pokud jste _RoboZonky_ získali prostřednictvím instalátoru, tato stránka není určená pro vás - instalátor už ta správná rozhodnutí udělal za vás.

## Obvyklé přihlašování

Nejjednodušší způsob, jak _RoboZonky_ používat, je prostě zadat na příkazové řádce uživatelské jméno a heslo. To vypadá asi takhle:

    robozonky.bat -u MUJ@EMAIL.CZ -p "HESLO" daemon -s [strategie] 

Prosté, ale někomu by mohlo vadit, že heslo v tomto případě není vůbec skryto. Pojďme to zkusit napravit.

## Zabezpečené úložiště

Instalátor _RoboZonky_ vytvoří v pracovním adresáři soubor `robozonky.keystore`. V něm jsou zašifrovány vaše přihlašovací údaje, tj. uživatelské jméno a heslo. Pak můžete _RoboZonky_ spouštět takto:

    robozonky.bat -g robozonky.keystore -p "HESLO" daemon -s [strategie]

Přejete-li si změnit heslo k úložišti, můžete tak učinit následujícím příkazem:

    keytool -storepasswd -keystore robozonky.keystore -storetype jceks

Ten se vás zeptá na staré heslo a dvakrát na nové. Řekněme, že jste si zvolili heslo `N0VEHESL0`. Poté, co je zadáte a potvrdíte, už můžete _RoboZonky_ spouštět takhle:

    robozonky.bat -g robozonky.keystore -p "N0VEHESL0" daemon -s [strategie]

## Trvalé přihlášení

Ve výchozím nastavení se _RoboZonky_ při každém spuštění znovu přihlásí. To je sice nejbezpečnější možnost, ale také o něco pomalejší a více vytěžující Zonky servery. Pokud tedy chcete, aby si _RoboZonky_ vaše přihlášení zapamatoval, přidejte na příkazovou řádku při spouštění přepínač `-r`, takhle:

    robozonky.bat -g robozonky.keystore -p "N0VEHESL0" -r daemon -s [strategie]

_RoboZonky_ v tomhle případě nejprve získá tzv. _OAuth token_ a potom ho bude používat tak dlouho, dokud bude platný. Před vypršením platnosti se ho pokusí obnovit, a jen pokud by se to snad nepovedlo, přihlásí se znovu s použitím údajů ze zabezpečeného úložiště.

Mějte však na paměti, že pokud budete _RoboZonky_ v tomto režimu používat, necháváte si otevřená "zadní vrátka" na Zonkyho servery. Těmito vrátky pak může projít kdokoliv, kdo se za vás dokáže předstírat, a nebude k tomu ani potřebovat vaše heslo. Pokud si nejste jisti, že zvládnete své zabezpečené uložiště dostatečně ochránit, doporučuji tento režim nepoužívat.

## Skrytí hesla

Přejete-li si zvýšit zabezpečení robota, můžete "skrýt" heslo z příkazové řádky. Namísto parametru `-p "heslo"` zadejte pouze parametr `-p`. _RoboZonky_ se pak při každém dalším spuštění robota na heslo znovu dotáže.

## Nedaří se vám přihlásit?

Některá hesla jsou problematičtější než jiná. Pokud například heslo k _Zonky_ nebo k zabezpečenému úložišti obsahuje znak `$` nebo `\` nebo jakýkoliv znak, který se nevleze do [ASCII](https://cs.wikipedia.org/wiki/ASCII) tabulky (tj. `ř`, `í`, `č`, ...), robot nebude fungovat. Jde totiž o znaky, které v prostředí příkazové řádky mají zvláštní význam. Doporučujeme proto se takovým znakům v heslech vyhýbat - znaky jako pomlčka, čárka nebo podrtžítko ale budou fungovat bez potíží a v rámci bezpečnosti doporučujeme nějaké v hesle mít!

Pokud však speciální znaky v hesle máte, tak není potřeba heslo měnit, stačí použít tzv. escapování, to se provádí prostřednictvím použití zpětného lomítka, tedy `\`, například `\\` by nahradilo jedno zpětné lomítko v hesle, nebo `\$` se dá použít, pokud heslo obsahuje znak dolaru.