## CAPTCHA

Zonky zavedlo ověření pomocí CAPTCHA pro půjčky, které jsou na tržišti méně než 2 minuty. _RoboZonky_ toto omezení respektuje a investuje pouze do půjček starších 2 minut.

Tento interval lze změnit pomocí přepínače `-c`. Nicméně jakékoliv nastavení na hodnotu nižší než 120 vteřin způsobí, že _RoboZonky_ bude při investování selhávat. Podpora pro prolomení CAPTCHA není v plánu.

## Nové parametry strategií

RoboZonky nově umožňuje nastavit minimální výši investice, stejně jako minimální podíl vaší investice na půjčce. Pro zachování původního chování přidejte do své strategie následující řádky:
* `minimumLoanAmount.default     = 200`
* `minimumLoanShare.default      = 0`

## Tolerantní režim

Na příkazové řádce přibyl nový volitelný přepínač `-t`. Jeho použitím říkáte _RoboZonky_, aby se pokusil detekovat, kdy jsou servery Zonky v údržbě, a během této doby nehlásil chybové stavy. Pomůže tím uživatelům, kterým v takové situaci chodí desítky nebo rovnou stovky e-mailů.

Mějte ale, prosím, na paměti, že detekce údržby serveru není zrovna exaktní věda. Tím, že tuto vlastnost budete využívat, se vystavujete nebezpečí, že _RoboZonky_ chybně detekuje údržbu a nebude vás informovat o chybách.
