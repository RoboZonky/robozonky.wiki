Zonky nově pro přihlášení vyžaduje dvoufázové ověření. Pro spárování _RoboZonky_ s Vaším Zonky účtem použijte tento postup:

## 0. Použijte _RoboZonky_ 5.4.0 nebo pozdější

Stahujte z [robozonky.cz](http://www.robozonky.cz).

## 1. Získání autorizačního kódu

Nejprve musíte ze _Zonky_ získat autorizační kód. Ten dostanete, pokud se [na této adrese](https://app.zonky.cz/api/oauth/authorize?client_id=robozonky&redirect_uri=https://app.zonky.cz/api/oauth/code&response_type=code&scope=SCOPE_APP_BASIC_INFO%20SCOPE_INVESTMENT_READ%20SCOPE_INVESTMENT_WRITE%20SCOPE_RESERVATIONS_READ%20SCOPE_RESERVATIONS_WRITE%20SCOPE_RESERVATIONS_SETTINGS_WRITE%20SCOPE_RESERVATIONS_SETTINGS_READ%20SCOPE_NOTIFICATIONS_READ%20SCOPE_NOTIFICATIONS_WRITE&state=dffdgdfg) přihlásíte. Na stejnou adresu vede i následující QR kód.

<img src="https://robozonky.github.io/images/qr-2fa.png" width="400" height="400">

## 2. Rychlé spuštění robota

Do 10 minut od získání autorizačního kódu jej musíte zadat do instalátoru _RoboZonky_. Pokud _RoboZonky_ s tímto kódem nespustíte do 10 minut od jeho získání, kód vyprší a Vy se vraťte zpět k bodu 1.

Pokročilí uživatelé mohou kód zadat také přes příkazovou řádku a program `robozonky-cli`, konkrétně:

    java -jar robozonky-distribution-cli-$VERSION-full.jar zonky-credentials -u $EMAIL -p $CODE -k $INSTALL\robozonky.keystore -s $SECRET

Tento program není běžnou součástí distribuce _RoboZonky_ a musíte si ho stáhnout zvlášť. Odkaz je vždy součástí [poznámek k vydání](https://github.com/RoboZonky/robozonky/releases/latest) pro danou verzi. Ve výše uvedeném příkazu je potřeba nahradit následující:

* `$VERSION` za verzi _RoboZonky_, kterou používáte,
* `$EMAIL` za vaše _Zonky_ přihlašovací jméno,
* `$INSTALL` za složku, ve které je _RoboZonky_ nainstalován (na Linuxu nebo na Macu obraťte lomítko),
* `$SECRET` za heslo k tomuto souboru, které najdete v souboru `robozonky.cli`, který také vygeneroval instalátor a
* `$CODE` za šestimístný autorizační kód, který jste dostali po přihlášení na výše uvedené adrese.

### 2.1 Docker
Pokud používáte Docker, je nejsnažší cestou jak převést RoboZonky na nový způsob autentikace skrze použití `openjdk` Docker image. Spusťte si interaktivní Docker OpenJDK image a stáhněte robozonky-cli.jar:

    docker run -ti openjdk /bin/bash
    bash-4.2# curl -O -L https://github.com/RoboZonky/robozonky/releases/download/robozonky-5.4.1/robozonky-distribution-cli-5.4.1-full.jar
      % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed
    100   636    0   636    0     0   1040      0 --:--:-- --:--:-- --:--:--  1040
    100 15.8M  100 15.8M    0     0  1605k      0  0:00:10  0:00:10 --:--:-- 1876k
    bash-4.2# java -jar robozonky-distribution-cli-5.4.1-full.jar zonky-credentials -k=robozonky.keystore  -p=<zonky-token> -s=<volba -p z robozonky.cli> -u=<uzivatelske jmeno na Zonky>

Tímto postupem nám v rootu nového kontejneru vznikne soubor robozonky.keystore, který pomocí `docker cp` můžeme vykopírovat do konfigurační volume RoboZonky a nahradit jím existující `robozonky.keystore`.

## 3. Opakované spuštění robota

Ve chvíli, kdy robota úspěšně spustíte s autorizačním kódem, _RoboZonky_ se přihlásí k Vašemu účtu s tokenem, který má platnost 24 hodin. Dokud bude _RoboZonky_ běžet, bude se starat o to, aby přihlášení nikdy nevypršelo. Pokud _RoboZonky_ vypnete na déle než 24 hodin, vraťte se zpět k bodu 1.