## Obecný popis

Investiční strategie _RoboZonky_ je vyhodnocována následujícím způsobem. (Půjčky a participace budeme označovat jednotným termínem "instrumenty.")

### 1. Síto

Všechny instrumenty z tržiště jsou protříděny podle filtrů. Instrumenty odpovídající libovolnému z filtrů již nepokračují dále, ostatní propadají sítem.

### 2. Investice

Všechny instrumenty, které prošly sítem, jsou postupně investovány v pořadí, v jakém přišly z tržiště. Pokud se investice podaří, dochází ke změně struktury portfolia a celý proces se vrací zpět do prvního bodu.
Pokud se investice z nějakého důvodu nepodaří, pokračuje _RoboZonky_ následující položkou seznamu.

## Další poznámky

_RoboZonky_ verze 6.1 a starší pracoval s tržištěm zcela jinak. Od verze 6.2 je implementován výše popsaný algoritmus, který je podstatně jednodušší a výrazně rychlejší.