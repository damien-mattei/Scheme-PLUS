![Scheme+ by Damien Mattei](https://github.com/damien-mattei/Scheme-PLUS-for-Guile/blob/main/Scheme%2Bio_fichiers/Scheme%2B.png)

# Scheme+

Author: Damien MATTEI

Scheme+ is available for twenty-four Scheme implementations: Racket, Guile, Kawa, CHICKEN, Chez Scheme, Gambit, MIT Scheme, Loko Scheme, Gauche, Larceny, s7, Gerbil, Cyclone, Sagittarius, Chibi, Skint, Kaappi, IronScheme, Mosh, Ypsilon, TR7, Scheme48, Foment and Picrin.

Download, clone or install:

[Scheme+ for Racket](https://github.com/damien-mattei/Scheme-PLUS-for-Racket)
([package](https://pkgs.racket-lang.org/package/Scheme-PLUS-for-Racket): `raco pkg install Scheme-PLUS-for-Racket`).
One package contains Scheme+, the readers SRFI 105 (curly infix) and SRFI 110 (sweet-expressions), and the languages
curly-infix and infix-sweet.\
[Scheme+ for Guile](https://github.com/damien-mattei/Scheme-PLUS-for-Guile)\
[Scheme+ for Kawa](https://github.com/damien-mattei/Scheme-PLUS-for-Kawa)\
[Scheme+ for CHICKEN](https://github.com/damien-mattei/Scheme-PLUS-for-Chicken)
(egg: `chicken-install scheme-plus`)\
[Scheme+ for Chez Scheme](https://github.com/damien-mattei/Scheme-PLUS-for-Chez)\
[Scheme+ for Gambit](https://github.com/damien-mattei/Scheme-PLUS-for-Gambit)\
[Scheme+ for MIT Scheme](https://github.com/damien-mattei/Scheme-PLUS-for-MIT)\
[Scheme+ for Loko Scheme](https://github.com/damien-mattei/Scheme-PLUS-for-Loko)\
[Scheme+ for Gauche](https://github.com/damien-mattei/Scheme-PLUS-for-Gauche)\
[Scheme+ for Larceny](https://github.com/damien-mattei/Scheme-PLUS-for-Larceny)\
[Scheme+ for s7](https://github.com/damien-mattei/Scheme-PLUS-for-s7)\
[Scheme+ for Gerbil](https://github.com/damien-mattei/Scheme-PLUS-for-Gerbil)\
[Scheme+ for Cyclone](https://github.com/damien-mattei/Scheme-PLUS-for-Cyclone)\
[Scheme+ for Sagittarius](https://github.com/damien-mattei/Scheme-PLUS-for-Sagittarius)\
[Scheme+ for Chibi](https://github.com/damien-mattei/Scheme-PLUS-for-Chibi)\
[Scheme+ for Skint](https://github.com/damien-mattei/Scheme-PLUS-for-Skint)\
[Scheme+ for Kaappi](https://github.com/damien-mattei/Scheme-PLUS-for-Kaappi)\
[Scheme+ for IronScheme](https://github.com/damien-mattei/Scheme-PLUS-for-IronScheme)\
[Scheme+ for Mosh](https://github.com/damien-mattei/Scheme-PLUS-for-Mosh)\
[Scheme+ for Ypsilon](https://github.com/damien-mattei/Scheme-PLUS-for-Ypsilon)\
[Scheme+ for TR7](https://github.com/damien-mattei/Scheme-PLUS-for-TR7)\
[Scheme+ for Scheme48](https://github.com/damien-mattei/Scheme-PLUS-for-Scheme48)\
[Scheme+ for Foment](https://github.com/damien-mattei/Scheme-PLUS-for-Foment)\
[Scheme+ for Picrin](https://github.com/damien-mattei/Scheme-PLUS-for-Picrin)

<br>

Documentation (for Racket, but most of it applies to the other implementations):

[Scheme+ manual](https://docs.racket-lang.org/Scheme-PLUS-for-Racket/index.html)
([mirror](https://damien-mattei.github.io/Scheme-PLUS-for-Racket/Scheme-PLUS-for-Racket.html))

<br>

Older version:

[Scheme+ for Racket for R6RS](https://github.com/damien-mattei/Scheme-PLUS-for-Racket-R6RS) (version 9.7, no longer
maintained)


Highlight syntax for Emacs and Aquamacs, add this to your config file:

```lisp
(font-lock-add-keywords 'scheme-mode
  '(("\\<\\(todo\\)" 1 font-lock-warning-face prepend)
    ("\\<\\(define\\|def\\|return\\|return-rec\\|<-\\|condx\\|then\\|else\\)\\>" . font-lock-keyword-face)))
```


The diagrams below and in [doc/images](https://github.com/damien-mattei/Scheme-PLUS/tree/main/doc/images) (their
LibreOffice Draw sources are in [doc](https://github.com/damien-mattei/Scheme-PLUS/tree/main/doc)) may not be up to date
and may be incomplete: the source code is the reference.

![Scheme+ schema](https://github.com/damien-mattei/Scheme-PLUS/blob/main/doc/images/schema-scheme%2B.jpg "Scheme+ schema")

<br>
<br>

![Scheme+ schema](https://github.com/damien-mattei/Scheme-PLUS/blob/main/doc/images/infix-with-precedence-to-prefix-V8.jpg "Scheme+ infix with precedence to prefix schema")

<br>
<br>

![Scheme+ schema](https://github.com/damien-mattei/Scheme-PLUS/blob/main/doc/images/annot.jpg "Scheme+ type annotation and inference schema")



