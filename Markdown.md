Un *markup language* este un sistem de adnotare a unui document astfel încât să dea o nouă însemnătate textului.
HTML, XML, Markdown sunt toate exemple de *markup language*.

Markdown este un *markup language* ușor de folosit creat pentru a fi ușor de convertit în HTML.
El este folosit pentru a scrie text formatat fără a avea un editor puternic.
Popularitatea acestuia a crescut în ultima vreme, prin prisma ușurinței de utilizare și este un tool preferat
în lumea programării pentru a scrie documentație. El introducere o serie de simboluri precum '*', '#' sau '`'
ce permit cu ușurință formatarea textului.

Pentru o scurtă introducere în sintaxa Markdown, am adăugat dedesubt câteva exemple:

```
# H1
## H2
Emphasis, aka italics, with *asterisks* or _underscores_.
[I'm an inline-style link](https://www.google.com)

```

> # H1
> ## H2
> 
> Emphasis, aka italics, with *asterisks* or _underscores_.
> 
> [I'm an inline-style link](https://www.google.com)


Deși nu este decât o parte vitală pentru scopul acestei aplicații, *markdown* este un feature
ce îmbogățește considerabil aplicația.

În cadrul aplicației, conținutul unui blog poate conține text formatat *markdown*. 
Conținutul poate fi editat. Un *live-preview* este disponibil în timpul editării textului.

Uneorii cititori unui blog doresc să descarce postarea într-un format PDF.
*Markdown* fiind ușor transformabil în HTML, permite cu ușurință generarea unui fișier PDF, deoarece există numeroase
variante de conversie HTML -> PDF.

Pentru funcționalitatea de *preview* a fost folosită librăria *react-markdown*, iar pentru generarea PDF
a fost folosit *markdown-pdf*. Dedesubt am atașat codul relevant pentru cele două funcționalități, precum și
un screenshot cu *live-preview*.

```
import Markdown from 'react-markdown';

<Markdown
  className="blog-textarea-input__preview"
  source={this.props.text}
/>;
```

```
markdownPdf()
  .from
  .string(post.content)
  .to
  .buffer(undefined, (err, buffer) => {
    res.type('application/pdf');
    res.end(buffer, 'binary');
  });
```

![LivePreview.png](https://s28.postimg.org/ibem0qeyl/Capture.png)


