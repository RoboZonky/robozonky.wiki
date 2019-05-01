_RoboZonky 5.2.0_, **zatím nevydán**, přináší kromě oprav chyb také následující vylepšení:

* Pravidelné týdenní shrnutí změn v portfoliu. Pokud si ho nastavíte, každé úterní ráno dostanete e-mail.
* Nově lze strategii nastavit tak, aby prodávala výhradně takové participace, kde už není poplatek za prodej.
* Nově lze strategii nastavit také tak, aby automaticky prodávala participace bez poplatku, které jí neodpovídají. To je užitečné pro starší portfolia, kde jste mezitím značně změnili svůj investiční záměr.
* Prodej participací byl interně přepracován tak, aby nepůsobil zemětřesení v portfoliu. Dříve byly všechny participace prodány najednou, nově se budou prodávat postupně.
* Došlo k dalšímu zásadnímu snížení velikosti Docker image, která už má nyní pouhých cca. 60 MB.

Došlo také k několika zpětně nekompatibilním změnám:

* Robot nyní pro svůj běh vyžaduje Javu 11. Pokud ještě používáte Javu 10 a starší, aktualizujte.
* Došlo ke změně formátu konfiguračního souboru pro logování. Nově používáme [Log4j 2](https://logging.apache.org/log4j/2.x/).

Vzhledem k výše uvedeným změnám doporučujeme všem uživatelům (mimo Docker) čistou instalaci za použití instalátoru. **Prostá aktualizace rozbalením ZIP distribuce tentokrát nebude fungovat.**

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

## Jak přejít na Javu 11

* Uživatelé _Windows_ a _macOS_ si mohou Javu 11 pro svůj operační systém [stáhnout na AdoptOpenJDK](https://adoptopenjdk.net/). 
* Uživatelé Linuxu si mohou nainstalovat balík _OpenJDK 11_ ze své distribuce.
* Uživatelé [_RoboZonky_ v Dockeru](https://github.com/RoboZonky/robozonky/wiki/RoboZonky-v-Dockeru) už Javu 11 dávno používají a nemuseli kvůli tomu hnout prstem.

V tuto chvíli je již dostupná i Java 12 a nemusíte se bát používat ani tu.