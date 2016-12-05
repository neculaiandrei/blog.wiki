Linterele sunt tool-uri ce analizeaza codul sursă pentru detectarea eventualelor erori.
Dată fiind natura flexibilă a limbajului Javascript, linterele sunt folosite atât pentru detectarea eventualelor erori, cât și pentru diverse sugestii de a scrie codul într-o manieră mai consistentă și elegantă.
Astfel linterele joacă un rol important în scrierea aplicației.
Exista mai multe lintere: ESLint, JSHint, JSLint.

ESLint este cel mai popular linter pentru Javascript. Popularitatea lui constă în flexibilitatea configurării sale. Configurarea linterului este bazată pe diverse reguli. Fiecare regulă poate avea 3 valori:
- `"off"` sau `0` - ignoră regula.
- `"warn"` sau `1` - tratează regula ca pe un avertisment.
- `"error"` sau `2` -  tratează regula ca pe o eroare.

ESLint permite configurarea mai multor reguli în două maniere:
- fișier JSON, folosit pentru definirea regulilor de sintaxa pentru întreg folderul. Poate fi găsită sub forma unui fișier .eslintrc.* sau sub forma unui câmp `eslintConfig` din `package.json`.
- comentarii Javascript, folosite pentru dezactivarea/activarea linter-ului pentru anumite fișiere sau linii de cod specifice.

```
/* eslint-disable no-alert, no-console */

alert('foo');
console.log('bar');

/* eslint-enable no-alert, no-console */
```

Configurările pot fi moștenite precum în exemplul următor.

```
{
  "extends": "eslint:recommended",
  "rules": {
    "indent": ["error", 4],
    "linebreak-style": ["error", "unix"],
    "quotes": ["error", "double"],
  }
}
```

În cadrul aplicației, a fost folosită configurarea oferită de cei de la AirBnb, cu mici variații. În diverse locuri ale aplicației, configurarea nu era practică și am putut încălca regulile.

Configurația de la AirBnb este folosită atât pentru cele mai bune practici ES6 cât și pentru Javascript.

```
{
  "extends": "airbnb",
  "rules": {
    "linebreak-style": ["error", "unix"],
    "no-param-reassign": "off",
    "no-underscore-dangle": "off",
    "react/jsx-filename-extension": [1, { "extensions": [".js", ".jsx"] }],
    "react/jsx-no-target-blank": 0,
    "react/jsx-boolean-value": 0
  }
}
```

Spre exemplu, în cadrul aplicației, am folosit extensia .js pentru fișiere ce conțineau markup JSX. Astfel se explică regula `react/jsx-filename-extension`.
