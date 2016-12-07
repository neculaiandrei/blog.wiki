NPM (Node Package Manager) permite instalarea de noi librării Node. Acestea pot fi salvate ca dependințe în package.json. 
Salvând in package.json, aceste dependințe pot fi reinstalate folosind `npm install`.
Astfel, nu trebuie să ne facem grijă de ele atunci când vom folosi programul pe o altă mașină, dependințele fiind reinstalate
de pe [www.npmjs.com](https://www.npmjs.com).

În cadrul aplicației *Blog* librăriile Node pot fi împărțite în 3 categorii, în funcție de utilizarea lor:
- librării server, precum: *express*, *body-parser*, *mongoose*, etc.
- librării client, precum: *react*, *react-redux*, *classnames*, *react-markdown*, etc.
- librării pentru automatizarea task-urilor, precum: *gulp*, *gulp-babel*, *gulp-nodemon*, *gulp-watch*, etc.

Există două modalități de a salva dependințele în *package.json*:
- `dependencies` - conține toate dependințele vitale pentru aplicație.
- `devdependencies` - conține dependințe ce nu sunt necesare în producție, ci doar necesare pentru procesul de development.
Un exemplu de astfel de librărie este *gulp-watch*, ce este folosită doar în development, pentru a urmări orice modificare a unui
fișier și a reporni task-urile.

Pentru simplitate, deoarece aplicația este folosită doar în scop demonstrativ, toate dependințele au fost salvate în `dependencies`.

```
{
  "name": "blog",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC",
  "dependencies": {
    "babel-eslint": "^7.1.0",
    "babel-preset-es2015": "^6.14.0",
    "babel-preset-react": "^6.11.1",
    "babelify": "^7.3.0",
    "body-parser": "^1.15.2",
    "browserify": "^13.1.0",
    "classnames": "^2.2.5",
    "connect-history-api-fallback": "^1.3.0",
    "ejs": "^2.5.2",
    ...
```