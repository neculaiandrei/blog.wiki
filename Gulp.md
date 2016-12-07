Gulp este un tool pentru automatizare task-urilor bazat pe *stream*-uri. Alături de `Grunt` și `Webpack` reprezintă alegerile populare în acest domeniu.

Datorită experienței anterioare cu Gulp cât și datorită documentației vaste, acesta a fost ales în detrimentul `Webpack`.

La fel ca multe din librăriile folosite, Gulp de asemenea se instalează prin *npm*.

`npm install gulp --save`

API-ul definit de *Gulp* este foarte sumar expunând doar 4 funcții:

- `gulp.task` - definirea de task-uri gulp.
- `gulp.src` - citește fișierele dorite.
- `gulp.pipe` - pasează *stream*-urile mai departe.
- `gulp.dest` - determină folderul în care vom scrie fișierele.
- `gulp.watch` - urmăreșste fișierele dorite.

Doar cu aceste componente putem realiza un task care să copieze fișiere.

```
gulp.task('copyStyles', function() {
  // copy any files in styles/ to public/
  gulp.src('styles/*.*').pipe(gulp.dest('public'));
});
```

Pentru alte funcționalități mai complexe, comunitatea open source a creat o serie de pluginuri ce pot fi utilizate.

În continuare, avem un task mai complex din cadrul aplicației *Blog* ce compileaza fișierele Sass
în fișiere CSS și le copie într-un alt folder împreună cu *sourcemaps*-urile fișierelor.

```
const compileSass = () =>
  gulp.src('./src/app/styles/*.scss')
    .pipe(sourcemaps.init(true))
    .pipe(sass().on('error', sass.logError))
    .pipe(sourcemaps.write())
    .pipe(gulp.dest('./dist/public/styles'))
    .on('end', () => {
      util.log(util.colors.blue('Finished sass'));
    });

gulp.task('compile-sass', compileSass);
```

În task-ul anterior, pluginurile folosite au fost `gulp-sourcemaps`, `gulp-sass`, `gulp-util`.

