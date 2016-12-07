*Sourcemaps*, la fel precum denimirea, reprezintă o mapare a codului sursă. 
Pentru îmbunătățirea performanței website-ului, o practică comună este de a concatena
și a compresa codul sursă. Însă, în eventualitatea unor erori, este adesea imposibil să 
determini eroarea prin procesul de `debug`. Astfel a apărut necesitatea *sourcemaps*.

Un *sourcemap* reprezintă un mod de a mapa codul compresat înapoi către poziția inițială
din codul sursă. Asta înseamnă că deși fișierele sunt concatenate și compresate, prin
intermediul unui software, poți să faci *debug* pe codul neoptimizat.

*Sourcemaps* nu sunt folosite doar la concatenarea/compresarea codului, ci la orice
alterare ce codul o suferă. Am amintit anterior, că codul nostru este scris în ES6 și
apoi compilat în ES5 de către *Babel*. Mai mult decât atât, avem și cod JSX, specific
React ce trebuie de asemenea compilat. 

*Sourcemaps* ne vin în ajutor pentru a putea investiga codul scris atât pe client, 
cât și pe server.

Pe client, marea majoritate a browserelor oferă suport pentru *sourcemaps*. În poza 
următoare, putem vedea cum realizăm *debug* în Chrome pentru codul client al aplicației 
*Blog* dezvoltată.

![Source maps browswer](https://s4.postimg.org/qkj5zazel/Capture.png)

Pe server, VSCode are un *Node debugger*. Acesta poate înțelege de asemenea *sourcemaps*.

*Sourcemaps* pot fi atât *inline*, scrise la finalul codului *compilat* (folosit pentru 
codul client) cât și externe (folosit pentru server).
