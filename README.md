# SGGW-Thesis-Latex
The LaTeX class "SGGW-thesis.cls" together with the thesis "main.tex" written in LaTeX with the use of this class was created by Łukasz Adamczyk as the part of his engineer thesis in 2017. This repository is supposed to provide better versioning and ease of contribution.

The project is continuously maintained by several Authors. For detailed information on changes, which go far beyond the original thesis, see the main.pdf file, subsection "Zmiany" in the Appendix A "Poradnik pisania prac dyplomowych".

The commands provided by the class are named in English (excluding the flags explained below), but the thesis in LaTeX and the whole project is written in Polish. An English version in the early stage of development can be found at https://lchmiel.pl/stud.html#ClassLaTeXSGGW.

This project is also available at https://lchmiel.pl/stud.html#KlasaLaTeXSGGW. 

# Basic instructions
## Changing thesis type header
To change the header containing thesis type, after the 
```latex
\documentclass{SGGW-thesis}
```

set one of the flags to true

```latex
\INZYNIERSKAtrue % set by default
```
```latex
\LICENCJACKAtrue
```
```latex
\MAGISTERSKAtrue
```

## Changing the footer for the faculty
To change the footer containing the faculty, after the 
```latex
\documentclass{SGGW-thesis}
```

set one of the flags to true

```latex
\WIItrue  % for "Wydział Informatyki i Inżynierii"
\WZIMtrue % for "Wydział Zastosowań Informatyki i Matematyki"
```

Names of other departments may be introduced as needed. 


## Changing text alignment and font family

As a preparation for changes resulting from Regulation 120 of the Rector of SGGW of 15.12.2026, versus Regulation 100 of 22.09.2021, several options to the class were introduced. Options in square brackets are defaults at present.

[justify], flushleft - text alignment

[serif], sansserif - font type

[zarzadzenie100], zarzadzenie120 - regulation number

At present, no option is equivalent to justify, serif: as previously, Regulation 100.

```latex
\documentclass{SGGW-thesis} % previous standards
\documentclass[zarzadzenie100]{SGGW-thesis} % previous standards
\documentclass[zarzadzenie120]{SGGW-thesis} % new standards (in preparation)
\documentclass[flushleft]{SGGW-thesis} % flush to left, font as previously
\documentclass[sansserif]{SGGW-thesis} % sans serif font family, alignment as previously
```

Other reasonable combinations are admissible.
