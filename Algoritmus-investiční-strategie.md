Investiční strategie _RoboZonky_ je vyhodnocována následujícím způsobem. (Půjčky a participace budeme označovat jednotným termínem "instrumenty.")

1. Instrument z tržiště prochází sítem strategie - pokud odpovídá některému filtru nebo má úrokovou míru, které neodpovídá struktuře portfolia, je přeskočen. V opačném případě se _RoboZonky_ pokusí jej zainvestovat.
2. Pokud se investice podaří, dochází k přepočítání struktury portfolia.
3. Přichází na řadu další instrument v pořadí určeném tržištěm.

# Poznámky

_RoboZonky_ verze 6.1 a starší pracoval s tržištěm zcela jinak. Od verze 6.2 je implementován výše popsaný algoritmus, který je podstatně jednodušší a výrazně rychlejší.