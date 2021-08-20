By default, citations with `hyperref` don't look good at all.

Here's some options for better output, derived from [this thread](https://tex.stackexchange.com/questions/100905/best-practice-for-hyperref-link-colours).

This turns all links "MidnightBlue":

``` tex
\usepackage[dvipsnames]{xcolor}
\newcommand\myshade{85}

\hypersetup{
 colorlinks = true,
 allcolors = MidnightBlue!\myshade!black,
}
```

![Screenshot from 2021-06-03 08-01-44](https://user-images.githubusercontent.com/1134/120641784-0b376f00-c442-11eb-9ec0-aed48c7fe724.png)


Or if you want different colors for different links:

``` tex
\newcommand\myshade{85}
\colorlet{mylinkcolor}{violet}
\colorlet{mycitecolor}{YellowOrange}
\colorlet{myurlcolor}{Aquamarine}

\hypersetup{
  linkcolor  = mylinkcolor!\myshade!black,
  citecolor  = mycitecolor!\myshade!black,
  urlcolor   = myurlcolor!\myshade!black,
  colorlinks = true,
}
```

![Screenshot from 2021-06-03 08-41-28](https://user-images.githubusercontent.com/1134/120646517-9ebf6e80-c447-11eb-87a5-a3bfc7581733.png)


