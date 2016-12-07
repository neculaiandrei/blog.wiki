Va dura o perioadă până când ES6, va fi pe deplin suportat de toate browserele. Însă putem scrie în sintaxa ES6 de acum și să folosim Babel pentru *compilarea** codului din ES6 in ES5. Babel nu introduce vreun cost adițional, iar codul produs este în mare parte lizibil.

### Instalare

În cadrul aplicației, am folosit un plugin gulp pentru Babel. Astfel am putut automatiza procesul de compilare, de fiecare dată când un fișier este modificat.

`npm install --save gulp-babel`

### Utilizare

În cadrul scriptului gulp, avem definit un task `server-build` care compilează toate fișierele Javascript din folderul `src`.

```
gulp.src(['./src/**/*.js'])
  .pipe(sourcemaps.init())
  .pipe(babel({ presets: ['es2015'] }))
  .pipe(gulp.dest('./dist'))
```

Totodată, un task asemănător avem și pentru compilarea codului client.

\* Termenul adecvat este *transpile*, altfel spus transformarea codului dintr-un limbaj într-un alt limbaj.

