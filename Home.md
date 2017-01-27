gh-pages contiene lo que se muestra en el site del proyecto akobashikawa.github.io/xl-website

Una forma de copiar el contenido de un branch en un subdirectorio de gh-pages:

```
$ git checkout gh-pages
$ git archive bootstrap-sept | tar -x -C ./
```

O, a un subdirectorio de gh-pages:

```
$ git archive bootstrap-sept | tar -x -C sept/
```
