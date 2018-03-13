_RoboZonky 4.4.0_ zatím nebyl vydán, tato stránka je pouze předběžná a neúplná.

## Na co myslet při přechodu na novou verzi

V této verzi robota došlo pod pokličkou k několika změnám.

### Hodnota zůstatku ve zkušebním režimu

Dosud robot umožňoval skrze proměnnou prostředí `robozonky.default.dry_run_balance` nastavit předstíranou hodnotu disponibilního zůstatku, podle které se bude robot chovat. To již není možné. Místo toho proměnná prostředí `robozonky.dry_run_balance_minimum` umožňuje nastavit hodnotu disponibilního zůstatku, kterou bude robot používat ve zkušebním režimu i tehdy, kdy skutečná hodnota je nižší.

### Interval uspání robota je zastaralý

Robot nově nebere v potaz hodnotu parametru `-z` resp. `-zonk`. Robot je nově uspán (= nebude vyhodnocovat strategii) vždy jen na takovou dobu, kdy na tržišti nejsou žádné nové půjčky nebo kdy nedojde ke změně zůstatku. Uživatelům doporučujeme parametr `-z` přestat používat - v následující verzi dojde k jeho úplnému odstranění.