ES2016 este cel mai nou standard pentru limbajul Javascript. El vine cu foarte multe noi îmbunătățiri față de versiunea anterioară.

În rândurile următoare, voi enumera câteva din îmbunătățirile aduse:
- clase
- module
- spread operator
- property shortcut

Standardul a fost definitivizat în 2015. Din păcate, putine browsere sunt compatibile 100% cu noul standard. Chiar și-așa, în lumea web, trebuie tot timpul gândită compatibilitatea atât cu toate browserele, cât și cu versiuni anterioare.

Dedesubt, avem un tabel privind compatibilitatea browserelor cu noile standarde.

Totodată, ne interesează și suportul noului standard in Node.js.
Din păcate, de asemenea, versiunea folosită (4.x) nu suportă integral noul standard.

Datorită faptului că avem cod comun atât pe partea server, cât și client, preferabil codul ar trebui scris similar, atât pentru compatibilitate, cât și pentru consistență.

Principalul impediment în compatibiltate îl constituie faptul că sistemul de module folosit de Node (CommonJS) este diferit față de sistemul de module ES6. Din fericire, nu suntem singurii ce au întâmpinat această problemă. 

Există o soluție iar ea se numește Babel. Despre ea, vom discuta în rândurile următoare.