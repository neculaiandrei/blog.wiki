# Introducere
În aplicații web, termenul de aplicație isomorfică este o aplicație al cărei cod poate rula atât server cât și client.

Această posibilitate este strict restrânsă la limbajul de dezvoltare Javascript, el fiind limbajul înteles de browser.

Având această restrângere, serverul va trebui scris folosind Node.js.
În această lucrare, voi prezenta un mic istoric al aplicațiilor web și cum a apărut necesitatea aplicațiilor isomorfice.

Totodata, vom prezenta in detaliu, toate librăriile folosite și tot aranjamentul necesar pentru creearea unei astfel de aplicații. Vom afla, cum, ecosistemul Javascript este unul foarte modularizat, a trebuit să luăm decizii la fiecare pas, ce să folosim și ce nu. Vom prezenta justificarea fiecărei decizii luate.
Într-un final, avem o serie de mini aplicații ce vor ilustra conceptele prezentate în lucrare.
### Pagini statice
Tuturor oamenilor le place să caute informații pe internet. De aceea, mediul web, este cel mai adesea folosit ca un sistem de informații interconectat, o mulțime de documente conectate prin link-uri.

Documentele erau identificate si localizate după un URL și primite folosind singura metodă HTTP existentă la aceeas vreme, GET. Răspunsul cel mai adesea era o pagina HTML ce conținea link-uri către alte resurse relevante.
Era o maniera simplă de a prezenta informația. O bună vreme (anii 90), această manieră a fost suficientă.

[EXEMPLU IMAGINE]
Paginile statice erau simple și relativ ușor de dezvoltat, ieftin de susținut. Erau în egală măsură potrivite și pentru site-uri complexe de știri, cât și pentru site-uri mici.

Însă la scurt timp, a apărut nevoia unor site-uri personalizate cu conținut dinamic, iar paginile statice nu puteau suplini această cerere.

### Server pages
Știind că conținutul HTML trebuia creat dinamic, au aparut diverse alternative care să susțină această necesitate.

Unul dintre cele mai populare în acest sens, este PHP-ul.
PHP-ul, asemenea altor limbaje, a permis folosirea de cod server direct in html.
[EXEMPLU COD]
Acest convenient, a venit în ajutorul programatorilor. Aceștia puteau cu ușurință să treacă de la paginile statice existente și să le îmbunătățească cu funcționalitate dinamică.

Imediat după apariția PHP-ului, a apărut și JavaServer Pages. Treptat alte limbaje au apărut. Odata cu cresterea aplicațiilor web, a apărut necesitatea unor noi modalități de structurare a acestora. Astfel devine popular, modelul MVC (model-view-controller).
### Ajax si Single Page Application
La jumatatea anilor 2000, a devenit populară tehnica AJAX. AJAX (Asynchronous JavaScript and XML) este o tehnică folosită în programarea web, atunci când clientul comunică cu serverul şi este necesară actualizarea paginii web, fără ca aceasta să trebuiască reîncarcată.

Această tehnică a deschis orizontul la noi posibilități ce pot fi realizate în cadrul browserului.

În următorii ani, atât cu apariția CSS3 cât si de noi standarde în limbajul Javascript, codul client scris a devenit din ce în ce mai mare.
Treptat, au apărut noi librării în ajutorul programatorilor. Una dintre acestea, a fost jQuery, ce își propunea:
- să ofere un API consistent pentru toate browserele.
- un set de metode utile atât în interacțiunea cu browserul dar care lipseau limbajului Javascript.

Totodată, modelul MVC, a fost translatat și în Javascript. Noi librării au apărut și în acest sens, precum Knockout, Angular, Backbone. Odată cu acestea, a apărut termenul de Single-Page Application.

Acesta presupunea că o bună parte din logica aplicației va fi în browser. Serverul va avea doar rolul de a primi și a trimite date.

Avantajul unei astfel de organizări este acela că comunicare server-client este una ușoară, doar transportul datelor intr-un format ușor, precum JSON.
Odată încărcat inițial conținutul aplicației, nu mai este nevoie de reîncărcarea paginii.

Un alt avantaj, este acela că aplicația este independentă de server, asemenea unei aplicații mobile. Totodată o parte din logica de pe server, responsabilă cu partea front-end este mutată în browser, cu ocazia aceasta, mai puțină muncă pentru server.

[Incarca imagine Server/Client/Server/Client MVC]

Însă aplicațiile SPA, nu vin fără dezavantaje:
- slab suport SEO. Deoarece, tot conținutul este încărcat prin intermediul Javascript, crawlerele motoarelor de căutare sunt în imposibilitatea de a vedea ce este redat. Există diverse optimizări pentru îmbunătățirea suportului SEO, dar acesta rămâne în continuare slab pentru SPA-uri.
- timp initial lent de încărcare. Pentru încărcarea aplicației, trebuie incărcate scripturile Javascript. Apoi trebuie realizat apel către server pentru preluarea datelor, apoi acestea trebuiesc prelucrate. Toate acestea, contribuie la un timp considerabil pentru o primă accesare a aplicației.

### Aplicații Javascript-izomorfe.
# Suport Teoretic
## HTTP
## Modelul MVC
Observăm faptul că creearea unei aplicaţii web aduce în discuţie o serie de limbaje de programare şi tehnologii: HTML, CSS, Javascript, un limbaj de programare pentru server (ASP.NET, PHP, Node.js, etc), cât şi reţinerea datelor într-o bază de date.

O aplicaţie web de dimensiuni considerabile, solicită utilizarea tuturor acestor limbaje. Cu cât aplicaţia devine din ce în ce mai complexă, cu atât adăugarea de noi facilităţi şi module, fără a modifica major structura deja existentă este mai dificilă. Astfel organizarea codului este prioritară. În orice aplicaţie, cu atât mai mult, într-o aplicaţie web codul ajunge să-ţi fie propriul duşman. 
Termenul spaghetti-code este folosit adesea în aplicaţiile web şi nu numai, când calitatea codului este una precară iar menţinerea codului devine anevoioasă. 
Soluţia standard în aplicaţiile web pentru a rezolva partial această problemă, o reprezintă organizarea proiectului într-o manieră MVC (Model-View-Controller).

Modelul reprezintă datele şi organizarea acestora. Spre exemplu, într-o aplicaţie, modelul poate reprezenta datele stocate într-o bază de date, care apoi pot fi manipulate în codul aplicaţiei, prin intermediul unor clase, ce mapează tabele definite în baza de date. Aceasta este singura responsabilitate a modelului, de a prezenta modul de organizare a datelor.

View-ul reprezintă interfaţa ce este prezentată utilizatorului. Interfaţa va folosi modelul pentru a transmite datele necesare utilizatorului.

Controller-ul face legătura dintre cele două prezentate anterior. Orice eveniment ce este declanşat de interfaţă, prin intermediul utilizatorului va fi preluat de controller. Acesta va şti ce măsuri trebuiesc luate şi va actualiza atât interfaţa cât şi modelul.

## Single Page Application
## Virtual DOM
## Json
## Document Database
# Software și Tehnologii Folosite
## Javascript
Javascript este limbajul folosit pentru scrierea aplicației atât pentru server, cât și pentru client.

### ES 2016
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

### Babel
### Sourcemaps
## Node
### NPM
NPM (Node Package Manager) permite instalarea de noi librarii Node. Acestea pot fi salvate ca dependinte in package.json. Salvând in package.json, aceste dependințe pot fi reinstalate folosind npm install. Astfel, nu trebuie să ne facem grijă de ele.  

### CommonJS
CommonJS este un sistem de module folosit pentru aplicațiile Node. Sintaxa de import/export este definită dedesubt.

### Express
Setul de librării inclus în Node este restrâns. Marea majoritate a funcționalităților vin prin intermediul pachetelor.

Pentru realizarea unei aplicații web, librăria Express. Aceasta vine cu un set de funcționalități pentru procesarea Request/Response. Totodată, conține și un router. 

## Gulp
### Nodemon
## React
### React-Router
### Redux
## Fetch
## MongoDB

### Robomongo
Robomongo este un utilitar open source pentru baza de date MongoDb. Acesta a fost folositor în cadrul dezvoltării, pentru a observa dacă schimbările din aplicație se reflectă și în baza de date.

Asemenea oricărui alt utilitar de acest tip, permite interogarea bazei de date și vizualizarea datelor.

## Visual Studio Code
Visual Studio Code face parte din gama de produse Microsoft. Deși au nume asemănătoare, Visual Studio Code este un produs diferit față de Visual Studio.
Din primele deosebiri, se observă atât faptul că este cross-platform, cât și că este considerabil mai mic.

Visual Studio Code, se dorește o alternativă la editoarele web deja existente (Sublime, Atom Brackets).

Totodată, se află la granița între un editor text și un IDE. In [poza alaturata] se observa cum VSCode se comporta diferit fata de celelalte produse.
Pentru realizarea aplicației, am folosit VSCode. 
Câteva feature-uri ce au ajutat la alegerea acestuia au fost:
- debugger Node.js integrat.
- suport git integrat.
- cli integrat.

Dedesubt, am atașat configurarea din VSCode pentru folosirea debugger-ului Node.
De observat, cum acesta folosește source maps-urile din codul Javascript compilat, pentru a ști ce linie de cod se referă.

### Linters
Linterele sunt tool-uri ce analizeaza codul sursă pentru detectarea eventualelor erori.
Dată fiind natura flexibilă a limbajului Javascript, linterele sunt folosite atât pentru detectarea eventualelor erori, cât și pentru diverse sugestii de a scrie codul într-o manieră mai consistentă și elegantă.
Astfel linterele joacă un rol important în scrierea aplicației.
Exista mai multe lintere: ESLint, JSHint, JSLint.

### ESLint
ESLint este cel mai popular linter pentru Javascript. Popularitatea lui constă în flexibilitatea configurării sale. ESLint permite configurarea mai multor reguli în două maniere:
* ce pot fi configurate atât printr-un fișier JSON, cât și prin comentarii Javascript. Totodată, ESLint permite cu ușurință dezactivarea linter-ului pentru un anumit fișier sau anumite rânduri din cod. Configurările pot fi moștenite.

[Exemplu configurare activare/dezactivare]

În cadrul aplicației, a fost folosit configurarea oferită de cei de la AirBnb, cu mici variații. În diverse locuri ale aplicației, configurarea nu era practică și am putut încălca regulile.

Configurația de la AirBnb este folosită atât pentru cele mai bune practici ES6 cât și pentru Javascript.

[Exemplu din aplicație. Explicare locuri unde nu era practic].

# Aplicație

# Bibliografie