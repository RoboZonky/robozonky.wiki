_Robozonky 1.6.0_ je velký release, ve kterém je hodně změn. Některé nás připravují na budoucnost a zatím o nich netřeba mluvit, jiné se uživatelů dotknou hned. O těch druhých je tenhle článek.

## Změna parametrů strategie

Ve verzi 1.6.0 přibyl nový parametr strategie, `maximumShare`. Tento parametr je do páru k parametru `targetShare`, a jejich význam je následující:

* `targetShare` pro každý rating určuje cílový podíl půjčených peněz s daným ratingem v celém portfoliu. `targetShare.A = 0.25` tedy říká, že půjček v ratingu `A` chcete mít v portfolio 25 %.
* `maximumShare` pak říká, jaký je strop půjčených peněz s daným ratingem v celém portfoliu. `maximumShare.A = 0.30` říká, že maximálně může být v portfoliu 30 % půjčených peněz s ratingem `A`.
* Oba tyto parametry dohromady pak říkají _RoboZonky_, aby držel rating `A` někde mezi 25 a 30 % podílu na portfoliu.

Mějte, prosím, na paměti následující:

* Součet `targetShare` pro všechny ratingy musí být přesně `1.00`, ani méně, ani více. _RoboZonky_ to teď nově vynucuje.
* `maximumShare` pro daný rating musí být stejný nebo větší příslušného `targetShare`. Pro součet `maximumShare` žádná pravidla nejsou.
* Nezáleží-li vám na tom, kolik půjček budete mít portfoliu od kterého ratingu, nastavte `maximumShare` na `1`.

## Hibernace

O tom jsem se [více rozepsal tady](https://github.com/triceo/robozonky/wiki/Selektivn%C3%AD-pasivita-alias-%22hibernace%22).