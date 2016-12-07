Setul de librării inclus în Node este restrâns. Marea majoritate a funcționalităților vin prin intermediul librăriilor, denumite pachete.

Pentru realizarea unei aplicații web, API-ul oferit de Node este prea low-level pentru procesarea request-urilor. 
Un API prea high-level ar veni în detrimentul flexibilității caracteristice ecosistemului Node, 
unde fiecare librărie are o singură responsabilitate.

Astfel, în ajutor ne vine librăria Express, care este de mult timp cea mai populară alegere pentru un framework web
pentru Node. Express conține metode/obiecte pentru:
- Manipularea request-urilor.
- Configurarea router-ului.

O listă completă a API-ului poate fi găsită [aici](http://expressjs.com/en/api.html).

Dedesubt poate fi văzută o configurare facută în cadrul aplicației pentru server. Mai întâi inițializăm o aplicației
`express`. Configurăm apoi folderul pentru fișiere statice, astfel orice request de fișier va fi redirecționat către 
acest folder. Apoi configurăm folderul pentru *view*-uri și engine-ul EJS (Javascript Templates).

```
const app = express();

app.use(express.static(`${config.root}/dist/public`));
app.set('views', `${config.root}/dist/views`);
app.set('view engine', 'ejs');
```

O parte importantă în cadrul librării *Express* o reprezintă *router*-ul. El se asigură că pentru fiecare 
*request* se execută un anumit cod. Ca marea majoritate a regulilor din librăriile Javascript, precum *Gulp*,
regulile permit expresiii *regex*. Este importantă ordinea definirii lor. De aceea, regulile specifice
sunt puse înainte regulilor generale. Acest lucru este vizibil și în cadrul aplicației precum se poate vedea.

```
app.use('/api/posts', postsRouter);
app.use('/', appRouter);
```