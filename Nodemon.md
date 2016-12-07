Din pluginurile *gulp* instalate, unul vital în dezvoltarea aplicației este *Nodemon*.
Dacă atunci când apare o schimbare în codul client este necesar doar să recompilăm codul, atunci când
apare o schimbare în codul server, serverul trebuie oprit și apoi repornit pentru schimbările
să aibă efectiv.

Deși e posibil dezvoltarea aplicației fără acest plugin, el aduce un plus considerabil în productivitate
prin repornirea automată a serverului la orice modificare.

Dedesubt am atașat definirea task-ului în *gulp*:

```
gulp.task('server-watch', () =>
  nodemon({
    script: './dist/server.js',
    exec: 'node --debug',
    ext: 'js',
    watch: 'src',
    tasks: ['server-build'],
    ignore: ['node_modules/**', 'src/app/**'],
  })
);
```

Parametrii pasați sunt următorii:
- `script` - fișierul de intrare pentru pornirea serverului.
- `exec` - programul ce trebuie executat.
- `ext` - extensiile ce vor fi urmărite pentru modificări.
- `watch` - folder ce trebuie urmărit.
- `tasks` - ce task-uri trebuiesc efectuate la detectarea unei modificări.
- `ignore` - ce fișiere trebuie ignorate.

*Nodemon* se îmbină convenabil cu debuggerul din VSCode, deoarece acesta are o opțiune `restart`
ce setată cu `true` reporneste debuggerul dacă procesul a repornit, cu un *timeout* de 10 secunde
timp suficient ca task-ul *gulp* să fie terminat.