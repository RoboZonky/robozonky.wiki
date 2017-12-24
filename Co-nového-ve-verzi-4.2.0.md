_RoboZonky 4.2.0_, vydán 24. prosince 2017, přináší podporu pro nové investorské výhody a kromě toho opravuje celou řadu nejrůznějších chyb. instalátoru. Zároveň proběhly následující drobné, zpětně nekompatibilní změny:

* Perioda kontroly obou tržišť byla zvýšena z 1 vteřiny na 10 vteřin. To umožní _RoboZonky_ provozovat na slabších počítačích a díky věčně plnému tržišti nepředstavuje pro investory problém.
* Perioda kontroly sekundárního tržiště lze nyní nastavit odděleně od primárního. Použijte parametr `-w2` na příkazové řádce.
* Parametr `-r` na příkazové řádce už nemá na chod robota žádný vliv a ve verzi 4.3.0 bude zcela odstraněn. Robot nově vždy používá OAuth token.
* Robot nyní mnohem méně zapisuje do souboru `robozonky.log`.

Všem uživatelům doporučujeme na novou verzi přejít, a to ideálně za použití instalátoru.