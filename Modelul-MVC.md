Observăm faptul că creearea unei aplicaţii web aduce în discuţie o serie de limbaje de programare şi tehnologii: 
HTML, CSS, Javascript, un limbaj de programare pentru server (ASP.NET, PHP, Node.js, etc), cât şi reţinerea datelor 
într-o bază de date.

O aplicaţie web de dimensiuni considerabile, solicită utilizarea tuturor acestor limbaje. Cu cât aplicaţia devine 
din ce în ce mai complexă, cu atât adăugarea de noi facilităţi şi module, fără a modifica major structura 
deja existentă este mai dificilă. 
Astfel organizarea codului este prioritară. 

În orice aplicaţie, cu atât mai mult, într-o aplicaţie web, codul ajunge să-ţi fie propriul duşman. 
Termenul spaghetti-code este folosit adesea în aplicaţiile web şi nu numai, când calitatea codului este una precară 
iar menţinerea codului devine anevoioasă. 
Soluţia standard în aplicaţiile web pentru a rezolva partial această problemă, o reprezintă organizarea 
proiectului într-o manieră MVC (Model-View-Controller).

![Modelul MVC](https://s23.postimg.org/yg6re0c6z/mvc.gif)

*Modelul* reprezintă datele şi organizarea acestora. Spre exemplu, într-o aplicaţie, modelul poate reprezenta datele 
stocate într-o bază de date, care apoi pot fi manipulate în codul aplicaţiei, prin intermediul unor clase, 
ce mapează tabele definite în baza de date. Aceasta este singura responsabilitate a modelului,
de a prezenta modul de organizare a datelor.

*View*-ul reprezintă interfaţa ce este prezentată utilizatorului. Interfaţa va folosi modelul pentru a transmite 
datele necesare utilizatorului.

*Controller*-ul face legătura dintre cele două prezentate anterior. Orice eveniment ce este declanşat de interfaţă, 
prin intermediul utilizatorului va fi preluat de controller.
Acesta va şti ce măsuri trebuiesc luate şi va actualiza atât interfaţa cât şi modelul.