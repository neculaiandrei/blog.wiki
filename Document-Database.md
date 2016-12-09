Atunci când bazele de date relaționale au fost introduse în anii 1970, schemele
de date erau simple. Din acest motive, avea sens ca datele să aibă relații între ele.
Deoarece datele erau legate între ele, ele puteau fi interogate folosind SQL.

Însă, mediul de programare s-a schimbat în ultimii zeci de ani:
- Apariția *cloud computing* - bazele de date pot fi extinse pe mai multe servere cu ușurinta.
Într-o bază de date complexă, acest lucru este dificil deoarece *query*-urile necesită
tabele multiple pentru a da un răspuns, consumând mult timp (join-uri distribuite)
- Nevoia stocării de date nestructurate - bazele de date SQL sunt eficiente pentru a stoca
date structurate însă sunt ineficiente pentru date nestructurate, ce nu se conformează unui
model existent.

Astfel au apărut necesitatea unui alt model pentru a stoca datele, cu apariția bazelor de date
*Document*. Într-o astfel de bază de date, fiecare obiect și toate datele asociate sunt grupate
într-un document. Stocând așa datele, avem următoarele avantaje:
- Logica aplicației este mai ușor de scris.
- Datele nestructurate pot fi mai ușor stocate.