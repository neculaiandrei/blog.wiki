*Fetch API* este o interfață pentru a accesa si manipula HTTP *requests/responses*. Este similar cu `XMLHttpRequest`, însă mult
mai flexibil și ușor de folosit.

Câteva din avantajele acesteia sunt:

- Sintaxa simplificată. Următoarele fragmente de cod, arată cum un request JSON este realizat mai întâi prin *Fetch API* și apoi prin *XMLHttpRequest*

```
var xhr = new XMLHttpRequest();
xhr.open('GET', url);
xhr.responseType = 'json';

xhr.onload = function() {
    console.log(xhr.response);
};

xhr.onerror = function() {
    console.log("Houston, we've got a problem.");
};

xhr.send();
```

```
fetch(url).then(function(response) {
    return response.json();
}).then(function(jsonData) {
    console.log(jsonData);
}).catch(function() {
    console.log("Houston, we've got a problem.");
});
```

Mai mult, obiecte precum *Headers* pot fi foarte ușor de manipulat.

```
var headers = new Headers();

// Add a few headers
headers.append('Content-Type', 'text/plain');

// Add initial values
var headers = new Headers({
	'Content-Type': 'text/plain',
	'X-My-Custom-Header': 'CustomValue'
});
```

- Este bazat pe *promise*-uri. *Promise*-urile sunt un nou tip de obiect introdus în ES6, ce permit mai elegant lucrul cu cod asincron în detrimentul *callback*-urilor.


*Fetch API* nu este compatibil cu toate browsere-le, de aceea folosim un *polyfill*\*: [fetch](https://github.com/github/fetch), instalat prin intermediul
unei librării *Node*: [whatwg-fetch](https://www.npmjs.com/package/whatwg-fetch).

În cadrul aplicației, este folosit pentru orice apel către server. Un exemplu este codul de dedesubt ce adaugă o postare nouă.

```
fetch('http://localhost:11921/api/posts', {
  method: 'post',
  body: JSON.stringify(post),
  headers: {
    'Content-Type': 'application/json',
  },
})
.then((response) => {
  response.json()
  .then(savedPost => dispatch(postsActions.createPostSuccess(savedPost)));
}).catch((error) => {
  throw error;
})
```

\* Cod ce asigură că o funcționalitate este disponibilă, deși browser-ul nu o are încă disponibilă nativ.