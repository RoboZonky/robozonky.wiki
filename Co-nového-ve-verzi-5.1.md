_RoboZonky 5.1.0_, vydán 26. března 2019, přináší kromě oprav chyb také následující vylepšení:

* Podpora pro nejnovější změny na _Zonky_, konkrétně [přepracované ratingy](https://forum.zonky.cz/t/vykonnost-portfolia-a-nove-ratingy/323).
* Plná implementace rezervačního systému.
* Ve strategii lze nově filtrovat také podle výše splátky a optimálního výnosu.
* _RoboZonky_ projekt nově vyžaduje pro kompilaci Javu 11. Binární kompatibilita s Javou 8 (prozatím) zůstala zachována, ale bude brzy odstraněna, viz níže.

**V důsledku zmíněných změn na _Zonky_ musí uživatelé všech předchozích verzí _RoboZonky_ musí aktualizovat - staré verze jednoduše přestaly (nebo brzy přestanou) fungovat. Ze stejného důvodu není _RoboZonky 5.1.0_ plně kompatibilní s předchozími verzemi.**

Uživatelé této verze budou muset provést úpravy ve svojí investiční strategii, k čemuž mohou využít [konfigurační nástroj](https://robozonky.github.io/konfigurace-strategie/). Důrazně doporučujeme jej použít a vyhnout se tak možným chybám ve formátu strategie. Pro pokročilé uživatele následuje níže podrobný popis všech zpětně nekompatibilních změn.

## Známé problémy

Bohužel se nám do robota na poslední chvíli dostaly dva problémy. Ani jeden není závažný, nicméně pro jistotu je uvádime:

1. Instalátor nefunguje na Javě 8. Jedná se o chybu, kterou vyřešíte přechodem na Javu 11. V každém případě vydáme _RoboZonky 5.1.1_, kde bude instalátor na Javě 8 fungovat.
2. _RoboZonky 5.1.0_ bude vypisovat následující (nebo podobný) text do konzole, nejedná se o problém a nemá to vliv na funkci:

        INFO  c.g.r.api.remote.entities.BaseEntity Trying to set value '1400.0' to unknown property 'zonkyPlusAmount' on class com.github.robozonky.api.remote.entities.RawLoan. Indicates an unexpected API change.
        INFO  c.g.r.api.remote.entities.BaseEntity Trying to set value 'N' to unknown property 'investmentType' on class com.github.robozonky.api.remote.entities.Wallet. Indicates an unexpected API change.

## Změny ve formátu strategie

Obecně všechny změny ve strategii souvisí s tím, že _Zonky_ již nepoužívá písmena k označení ratingů. V následující tabulce uvádíme, jak se který rating nově jmenuje:

| Dříve |     Nyní     |
|:-----:|:------------:|
|  A**  |  3,99 % p.a. |
|   A*  |  4,99 % p.a. |
|  A++  |  5,99 % p.a. |
|   A+  |  8,49 % p.a. |
|   A   | 10,99 % p.a. |
|   B   | 13,49 % p.a. |
|   C   | 15,49 % p.a. |
|   D   | 19,99 % p.a. |

Ve své strategii budete muset změnit názvy z levého sloupce za názvy z pravého sloupce. To ale není vše.

### Struktura portfolia

Tam, kde ve strategii dosud stálo `Robot má udržovat prázdné portfolio.` musí nově stát `Robot má udržovat uživatelem definované portfolio.`

Při určování podílů jednotlivých ratingů na celkovém portfoliu se ve strategii dosud uvádělo např. `Prostředky v ratingu A** tvoří 3 % aktuální zůstatkové částky.` Nově stejného výsledku dosáhnete uvedením `Prostředky úročené      3,99 % p.a. mají tvořit 3 % aktuální zůstatkové částky.`

### Výše investice

Pro úpravu částky, kterou bude robot investovat do jednotlivých půjček, jste dosud museli ve strategii uvést např. `Do úvěrů v ratingu A* investovat 200 až 1000 Kč.` Nově musíte uvést `S úročením 4,99 % p.a. jednotlivě investovat až 200 až 1000 Kč.` 

Mějte na paměti, že od slova "investovat" dále nedošlo ve formátu k žádným změnám, takže samotná kritéria pro určení této částky můžete nechat, jak byla dosud.

### Pravidla pro nákup a prodej

Největší změnou je, že ve strategii již nelze filtrovat půjčky podle jejich ratingu. Máte-li ve strategii formulaci odkazující se na rating (např. `rating je lepší než A++` nebo `rating je A*, A++ nebo A+`), musíte ji odstranit.

Místo toho můžete využít formulace odkazující na úrokovou míru tak, jak je uvedeno v následující tabulce:

| Dříve                       |              Nyní              |
|:---------------------------:|:------------------------------:|
|  `rating je lepší než A++`  | `úrok nedosahuje 5,99 % p.a.`  |
|  `rating je horší než C`    | `úrok přesahuje 15,49 % p.a.`  |
|  `rating je D`              | `úrok je 19,99 % p.a.`         |
|  `rating je A+ nebo A`      | `úrok je 8,49 až 10,99 % p.a.` |

Mějte na paměti, že místo práce s úrokovou mírou můžete nově pracovat také s optimálním výnosem, tedy úrokovou mírou očištěnou o poplatky.

### Potvrzování investic mobilem

Potvrzování investic mobilem se dosud ve strategii nastavovalo takto: `Potvrzovat mobilem investice do úvěrů, kde rating je B, C nebo D.` Nově musíte pracovat přímo s úrokovou mírou, např. takto: `Potvrzovat mobilem investice do úvěrů, kde úrok přesahuje 10,0 % p.a.`. Pravidla pro další formulace, které v této části můžete použít, jsou stejná jako v předcházející tabulce.

### Rezervační systém

Do strategie na začátek přidejte jednu z následujících vět, podle vašeho výběru:

* `Robot má zcela ignorovat rezervační systém.`
* `Robot má pravidelně kontrolovat rezervační systém a přijímat rezervace půjček odpovídajících této strategii.`

Více se dočtete v [Rezervační systém v _RoboZonky_](https://github.com/RoboZonky/robozonky/wiki/Rezerva%C4%8Dn%C3%AD-syst%C3%A9m-v-RoboZonky).

## Přejděte na Javu 11

_RoboZonky 5.1.0_ je plně kompatibilní s Javou 11 a všem uživatelům doporučujeme na ni přejít. 

* Uživatelé _Windows_ a _macOS_ si mohou Javu 11 pro svůj operační systém [stáhnout na AdoptOpenJDK](https://adoptopenjdk.net/). 
* Uživatelé Linuxu si mohou nainstalovat _OpenJDK 11_ balík ze své distribuce.
* Uživatelé [_RoboZonky_ v Dockeru](https://github.com/RoboZonky/robozonky/wiki/RoboZonky-v-Dockeru) už Javu 11 dávno používají a nemuseli kvůli tomu hnout prstem.

**Verze 5.1 je poslední verzí, která podporuje Javu 8, 9 nebo 10!** Buďte připraveni.