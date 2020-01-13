## Obecné změny

_RoboZonky 5.7.0_ nově podporuje nákup i prodej participací, které byly v minulosti po splatnosti. Neprovedete-li žádné změny ve svých stávajících filtrech, robotu **bude povoleno nakupovat rizikové participace** i **prodávat participace se slevou.**

Souvisejících změn ve strategii je poměrně hodně a uživatelům doporučujeme použít webový konfigurační nástroj. (V tuto chvíli bohužel ještě není dostupný.) Přehled změn a novinek naleznete níže.

Existující strategie by měly beze změn fungovat, nicméně **doporučujeme strategii aktualizovat**. Stávající formát strategie bude v budoucích verzích _RoboZonky_ odstraněn.

## Oddělené výše investic do úvěrů a participací

Dříve se výše investic nastavovaly pro primární i sekundární trh dohromady. Nejprve jste mohli nastavit výchozí výši investice takto:

`Běžná výše investice je 200 Kč.`

Pokud jste tento řádek vypustili, robot nebyl nikterak omezen. Následně jste měli možnost přidat omezení pro konkrétní úrokové míry takto:

`- Výše investice`

`S úročením  3,99 % p.a. jednotlivě investovat až 600 Kč.`

`...`

Nově jsou oba parametry oddělené. Větu `Investovat maximálně ... % výše úvěru.` již nelze použít.

### Nastavení výše investice do úvěru

Nové výchozí nastavení vypadá takto:

`Robot má investovat do úvěrů po 200 Kč.`

Nové jemné nastavení vypadá takto:

`- Výše investice`

`Do úvěrů s úročením  3,99 % p.a. investovat po 600 Kč.`

`...`

Není již možné nastavit interval od-do, ale pouze pevnou částku.

### Nastavení výše investice do participací

Nové výchozí nastavení vypadá takto:

`Robot má nakupovat participace nejvýše za 200 Kč.`

Nové jemné nastavení vypadá takto:

`- Výše nákupu`

`Participace s úročením  6,99 % p.a. nakupovat nejvýše za 200 Kč.`

`...`

Interval přijatelné výše participace vždy začíná číslem `1` a končí zvolenou hodnotou vč.

## Nové filtry

Ve svojí strategii můžete nově používat některé nové filtry pro úvěry a participace. Tam, kde uvádíme `...`, je nutné doplnit obvyklé určení rozmezí (např. `až 100`, `od 1 do 2` apod.)

### Nové filtry pro nákup a prodej participací

* `sleva ... % zbývající jistiny`, resp. `bez slevy` nebo `se slevou`.
* `původní délka ... měsíců`
* `nikdy nebyla po splatnosti`, `nyní není po splatnosti` resp. `nyní je po splatnosti`.

### Nové filtry pouze pro prodej participací

* `dosažený výnos ... % původní jistiny`
* `původní délka ... měsíců`
* `prodej je zpoplatněn` resp. `prodej není zpoplatněn`.
