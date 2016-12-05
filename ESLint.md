Linterele sunt tool-uri ce analizeaza codul sursă pentru detectarea eventualelor erori.
Dată fiind natura flexibilă a limbajului Javascript, linterele sunt folosite atât pentru detectarea eventualelor erori, cât și pentru diverse sugestii de a scrie codul într-o manieră mai consistentă și elegantă.
Astfel linterele joacă un rol important în scrierea aplicației.
Exista mai multe lintere: ESLint, JSHint, JSLint.

ESLint este cel mai popular linter pentru Javascript. Popularitatea lui constă în flexibilitatea configurării sale. ESLint permite configurarea mai multor reguli în două maniere:
* ce pot fi configurate atât printr-un fișier JSON, cât și prin comentarii Javascript. Totodată, ESLint permite cu ușurință dezactivarea linter-ului pentru un anumit fișier sau anumite rânduri din cod. Configurările pot fi moștenite.

[Exemplu configurare activare/dezactivare]

În cadrul aplicației, a fost folosit configurarea oferită de cei de la AirBnb, cu mici variații. În diverse locuri ale aplicației, configurarea nu era practică și am putut încălca regulile.

Configurația de la AirBnb este folosită atât pentru cele mai bune practici ES6 cât și pentru Javascript.

[Exemplu din aplicație. Explicare locuri unde nu era practic].