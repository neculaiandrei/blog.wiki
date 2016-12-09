ES2016 este cel mai nou standard pentru limbajul Javascript. El vine cu foarte multe noi îmbunătățiri față de versiunea anterioară. 
Multe din aceste îmbunătățiri au fost scrise în cadrul aplicației. 

### Feature-uri

În rândurile următoare, vom enumera doar câteva din îmbunătățirile aduse:
- Clase
  
  Deși mecanismul de creare obiecte în Javascript este bazat pe prototipuri, ES6 introduce o sintaxa mai ușoara de a crea obiecte și a moșteni obiecte, față de anterioara.

  ```
  //clasa moștenește clasa React.Component
  class SearchBar extends React.Component {
    constructor(props) {
      super(props);

      this.state = {
        active: false,
      };

      // altă logică specifică constructorului
    }

  //definire metode
    handleFocus() {
      this.setState({ active: true });
    }
  }
  ```

- Module
  
  Inspirat din sistemele de module deja existente, CommonJS și AMD, ES6 vine cu propriul sistem de module. Evidențiem în rândurile următoare câteva utilizări ale sintaxei de import/export de module.

  ```
  //actionTypes.js
  export const CREATE_POST_SUCCESS = 'CREATE_POST_SUCCESS';
  export const EDIT_POST_SUCCESS = 'EDIT_POST_SUCCESS';
  export const DELETE_POST_SUCCESS = 'DELETE_POST_SUCCESS';
  export const LOAD_POSTS_SUCCESS = 'LOAD_POSTS_SUCCESS';

  //înafara actionTypes.js
  import * as type from './actionTypes';
  
  console.log(type.CREATE_POST_SUCCESS);
  ```

  ```
  //PostRow.js
  class PostRow extends React.Component { }
  
  export default PostRow;

  //înafara PostRow.js
  import PostRow from './PostRow';
  ```

- Destructuring assignment

  O sintaxă ce permite extragerea datelor din vectori sau obiecte.

  ```
  //react-router
  export IndexRedirect from './IndexRedirect'
  export Route from './Route'

  //înafara react-router
  import { Route, IndexRedirect } from 'react-router';
  ```

- Property shorthand

  Altă simplificare de sintaxă, este `property shorthand`. Diferența folosirii ei, se poate vedea în următorul fragment:
  
  ```
  //ES5
  function createMonster(name, power) {
    return { type: 'Monster', name: name, power: power };
  }
  ```
  
  ```
  //ES6
  function createMonster(name, power) {
    return { type: 'Monster', name, power };
  }
  ```
 
- Template string
  
  O modalitate mai ușoară de concatenare a string-urilor cu diverse variabile.

  ```
  const path = `${config.root}/dist/public`;
  ```

- Variabile const/let

  Înainte de ES6, *var* era modalitate de a declara o variabilă. Ea vine cu un comportament ambiguu, o variabila *var* fiind disponibilă 
pentru tot blocul funcției, deși a fost declarată în cadrul unui bloc condițional sau un *for*.
  În a rezolva acest comportament ambiguu, ES6 vine cu *let*, un identificator ce este dispnobil doar în blocul definit.
  Pentru variabile ce nu vor fi reasignate, ES6 aduce identificatorul *const*.
  
  În cadrul aplicației a fost folosit exclusiv *const/let* pentru că însăși folosirea *var* era interzisă printr-o regulă de *ESLint*.

### Compatibilitate

Standardul a fost definitivat în 2015. Din păcate, puține browsere sunt compatibile 100% cu noul standard. Chiar și-așa, în lumea web, trebuie tot timpul gândită compatibilitatea atât cu toate browserele, cât și cu versiuni anterioare.

Dedesubt, avem un tabel privind compatibilitatea browserelor cu noile standarde.

Totodată, ne interesează și suportul noului standard în Node.
Din păcate, de asemenea, versiunea folosită (4.x) nu suportă integral noul standard.

[Compatibilitate ES6](https://kangax.github.io/compat-table/es6/)

Datorită faptului că avem cod comun atât pe partea server, cât și client, preferabil codul ar trebui scris similar, atât pentru compatibilitate, cât și pentru consistență.

Principalul impediment în compatibilitate (client/server) îl constituie faptul că sistemul de module folosit de Node, CommonJS este diferit față de sistemul de module ES6. Din fericire, nu suntem singurii ce au întâmpinat această problemă. 

Există o soluție iar ea se numește Babel. Despre ea, vom discuta în rândurile următoare.