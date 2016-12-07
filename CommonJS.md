CommonJS este sistemul de module folosit pentru aplicațiile *Node*. Sintaxa de import/export este definită dedesubt.

```
// lib.js
module.exports = function () {};
    
// main.js
var lib = require('./lib');
```

```
// lib.js
exports.foo = function () {};
exports.bar = function () {};

// main1.js
var lib = require('./lib');
lib.foo();
lib.bar();
```

Această sintaxă a apărut la începutul sfârșitul anilor '00, dupa apariția *Node*, cu mult înainte de apariția sintaxei ES6.
Această sintaxă nu este folosită în cadrul aplicației, deoarece dorim să folosim aceeași sintaxă atât pentru client cât și server.
Totodată, în viitor este presupusă tranziția la această sintaxă și în ecosistemul *Node*.