_RoboZonky 4.9.0_, vydán 7. října 2018, přináší kromě oprav chyb také následující vylepšení:

* Podstatná zrychlení mnoha částí aplikace, která se projeví zejména na obrovských portfoliích. Portfolia s 10 tisíci participacemi a větší by již měla být bez potíží obsloužitelná.
* Drobná vylepšení nedávno uvedené [integrace se Stonky](https://github.com/RoboZonky/robozonky/wiki/Jak-nastavit-integraci-se-Stonky), mj. se nyní nově tabulky každý den zálohují, není tedy problém dohledat si historická data.
* Nastavení e-mailových notifikací v instalátoru byla pro nejběžnější případy (Google, Seznam) značně zjednodušena.

Tato verze je plně zpětně kompatibilní s _RoboZonky 4.8_. I přesto doporučujeme použít instalátor, s pomocí něhož jednoduše [nastavíte integraci se Stonky](https://github.com/RoboZonky/robozonky/wiki/Jak-nastavit-integraci-se-Stonky).

_RoboZonky 4.9.0_ je plně kompatibilní s Javou 11 a následující verze, _RoboZonky 5.0.0_, ji možná bude ke svému běhu přímo vyžadovat. Uživatelé [_RoboZonky_ v Dockeru](https://github.com/RoboZonky/robozonky/wiki/RoboZonky-v-Dockeru) přechod na novou verzi Javy ani nepostřehnou.

## Dodatečné poznámky

V důsledku některých zásadních změn uvnitř robota robot při přechodu na tuto verzi jednorázově zapomene informace o půjčkách, o kterých vás už notifikoval. Zejména máte-li zapnuté notifikace na nové delikvence, doporučujeme je pro prvních 24 hodin běhu _RoboZonky 4.9.0_ vypnout, nebo se připravit na slušnou porci e-mailů. Poté už bude vše v pořádku.