### Pagini statice
Tuturor oamenilor le place să caute informații pe internet. De aceea, mediul web, este cel mai adesea folosit ca un sistem de informații interconectat, o mulțime de documente conectate prin link-uri.

Documentele erau identificate si localizate după un URL și primite folosind singura metodă HTTP existentă la aceeas vreme, GET. Răspunsul cel mai adesea era o pagina HTML ce conținea link-uri către alte resurse relevante.
Era o maniera simplă de a prezenta informația. O bună vreme (anii 90), această manieră a fost suficientă.

[theworldsworstwebsiteever.com](http://www.theworldsworstwebsiteever.com/)

Paginile statice erau simple și relativ ușor de dezvoltat, ieftin de susținut. Erau în egală măsură potrivite și pentru site-uri complexe de știri, cât și pentru site-uri mici.

Însă la scurt timp, a apărut nevoia unor site-uri personalizate cu conținut dinamic, iar paginile statice nu puteau suplini această cerere.

### Server pages
Știind că conținutul HTML trebuia creat dinamic, au aparut diverse alternative care să susțină această necesitate.

Unul dintre cele mai populare în acest sens, este PHP-ul.
PHP-ul, asemenea altor limbaje, a permis folosirea de cod server direct in html.

```
<!-- Razor code -->
<!-- Single statement block -->
@{ var myMessage = "Hello World"; }

<!-- Inline expression or variable -->
<p>The value of myMessage is: @myMessage</p> 

<!-- Multi-statement block -->
@{
var greeting = "Welcome to our site!";
var weekDay = DateTime.Now.DayOfWeek;
var greetingMessage = greeting + " Here in Huston it is: " + weekDay;
}
<p>The greeting is: @greetingMessage</p>
```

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