## Obecný popis

Investiční strategie _RoboZonky_ je vyhodnocována následujícím způsobem.

### 1. Struktura portfolia

Jednotlivé úrokové míry na tržišti jsou seřazeny podle toho, jak moc se jich v portfoliu uživatele nedostává. Půjčky a participace s úrokovou mírou, která je zainvestována větší než požadovanou měrou, budou ignorovány.

_Příklad:_ Strategie předepisuje 10% podíl úrokové míry 4,99 % p. a. Zbývající jistina úročená touto úrokovou sazbou představuje 8 % portfolia. Úroková míra je tedy považována za podinvestovanou o 25 %. (10 / 8 = 1,25) Úroková míra podinvestovaná pouze o 5 % je považována za méně důležitou.

### 2. Síto

Všechny půjčky nebo participace z tržišť jsou protříděny podle filtrů. Půjčky, které odpovídají libovolnému z filtrů, již nepokračují dále.

### 3. Řazení půjček

Všechny půjčky a participace, které prošly sítem, jsou seřazeny do seznamu tak, aby více podinvestované úrokové míry byly v pořadí před méně podinvestovanými.

### 4. Investice

Půjčky a participace jsou doporučovány k investování v pořadí určeném výše uvedeným seznamem. 

Pokud se investice z jakéhokoliv důvodu nepodaří, pokračuje _RoboZonky_ následující položkou seznamu, dokud se nějaká investice nepodaří nebo dokud nedojde na konec seznamu.

Pokud se investice podaří, dochází ke změně struktury portfolia a celý proces se vrací zpět do prvního bodu.

## Důsledky

1. Pokud na tržišti nejsou dostupné půjčky nebo participace v nejvíce podinvestované úrokové míře, _RoboZonky_ bude investovat do podinvestovaných úrokových měr, které v daném okamžiku dostupné jsou. (Tímto způsobem _RoboZonky_ zajišťuje, že vaše peníze nezahálí.)
1. Pokud na tržišti nejsou dostupné půjčky nebo participace v žádné z podinvestovaných úrokových měr, _RoboZonky_ nebude investovat.
1. Pokud je jedna úroková míra výrazně více podinvestovaná než jiné, a půjčky nebo participace v této úrokové míře jsou na tržišti dostupné, bude _RoboZonky_ investovat výhradně do této úrokové míry. Bude tak činit až do doby, než ji v podinvestovanosti předběhne jiná úroková míra. (Tímto způsobem _RoboZonky_ balancuje portfolio směrem k předepsanému ideálnímu stavu.)
