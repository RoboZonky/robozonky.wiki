## Obecný popis

Investiční strategie _RoboZonky_ je vyhodnocována následujícím způsobem. (Půjčky a participace budeme označovat jednotným termínem "instrumenty.")

### 1. Síto

Všechny instrumenty z tržiště jsou protříděny podle filtrů. Instrumenty odpovídající libovolnému z filtrů již nepokračují dále, ostatní propadají sítem.

### 2. Řazení půjček

Všechny instrumenty, které prošly sítem, jsou seřazeny do seznamu tak, aby více podinvestované úrokové míry byly v pořadí před méně podinvestovanými. Úroveň podinvestování úrokové míry určuje, jak moc se jí v portfoliu uživatele nedostává. Instrumenty s úrokovou mírou, která je zainvestována větší než požadovanou měrou, budou ignorovány.

#### Příklad

* Strategie předepisuje 10% podíl úrokové míry 4,99 % p.a. 
* Zbývající jistina úročená touto úrokovou sazbou představuje 8 % celkové zbývající jistiny v portfoliu. 
* Úroková míra 4,99 % p.a. je tedy považována za podinvestovanou o 25 %. (10 / 8 = 1,25) 
* Úroková míra podinvestovaná pouze o 5 % je považována za méně důležitou a její instrumenty tedy budou v seznamu zařazeny dále od začátku. 
* Instrumenty v úrokové míře nadinvestované o 1 % nebudou do seznamu zařazeny vůbec.

### 3. Investice

Instrumenty jsou doporučovány k investování v pořadí určeném výše uvedeným seznamem. 

Pokud se investice z jakéhokoliv důvodu nepodaří, pokračuje _RoboZonky_ následující položkou seznamu, dokud se nějaká investice nepodaří nebo dokud nedojde na konec seznamu.

Pokud se investice podaří, dochází ke změně struktury portfolia a celý proces se vrací zpět do prvního bodu.

## Důsledky

1. _RoboZonky_ investuje přednostně do instrumentů té úrokové míry, které jsou v daném okamžiku dostupné a zároveň nejvíce podinvestované. Pokud je nějaká úroková míra výrazně podinvestovaná, _RoboZonky_ se bude snažit investovat primárně do ní. (Tímto způsobem _RoboZonky_ agresivně vyvažuje portfolio směrem k předepsanému ideálnímu stavu.)
1. Pokud na tržišti nejsou dostupné instrumenty v nejvíce podinvestované úrokové míře, _RoboZonky_ bude investovat do podinvestovaných úrokových měr, které v daném okamžiku dostupné jsou. (Tímto způsobem _RoboZonky_ zajišťuje, že vaše peníze nezahálí.)
1. Pokud na tržišti nejsou dostupné instrumenty v žádné z podinvestovaných úrokových měr, _RoboZonky_ nebude investovat. (Není do čeho.)

## Další poznámky

_RoboZonky_ verze 5.5 a starší umožňoval v investiční strategii nastavit pro každou úrokovou míru cílové rozmezí X až Y % z portfolia. Spodní hranice tohoto rozmezí (X) nicméně byla omylem potichu ignorována a _RoboZonky_ se rozhodoval výhradně podle horní hranice (Y). Proto došlo v pozdějších verzích i k úplnému formálnímu odstranění spodní hranice ze strategie.