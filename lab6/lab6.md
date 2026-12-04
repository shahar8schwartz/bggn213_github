# lab 6
Shahar Schwartz

## Background

All functions in R have at least 3 things:

- A *name* (we pick this and use it to call the function)
- input *arguments* (one or more comma separated inputs)
- the *body* (the lines of R code that do the work)

## A first function

Let’s write a function to add some numbers

``` r
add <- function(x, y=0, z=0){
  x+y+z
}
```

We can test it out

``` r
add(1, 100)
```

    [1] 101

``` r
add(c(1,2,100),100)
```

    [1] 101 102 200

``` r
add(100)
```

    [1] 100

Function arguments can be *required* or *optional*. This just means they
have a default fall back value that is used if the user does not supply
one (like the y=0 bit above)

What if I wanted to run our ‘add()’ function on three inputs?

``` r
add(1, 100, 10)
```

    [1] 111

R has the ability to take any number of inputs that you don’t have to
spell out like our ‘x’, ‘y’, and ‘z’ via ‘…’

``` r
bigger_add <- function(x, ...){
  sum(...)
}
```

``` r
add_silly <- function(x, y=0, z=0){
  ans <- x + y + z
  x
  return(ans)
}
```

``` r
add_silly(1,100)
```

    [1] 101

We can explicitly return an output by tying ‘return(insert_output_here)’
in the body of the function, it’s good practice to do this when the goal
of a function is to return something even though it can return stuff
automatically

## A DNA sequence generator

Write a function to generate random nucleotide sequences of a user
specified length.

A useful function to get us started here is the base R function
‘sample()’ function.

``` r
sample(x=1:10, size=1)
```

    [1] 4

``` r
bases = c('A','T','C','G')
sample(bases, 5, replace=T)
```

    [1] "C" "T" "C" "G" "A"

This is out working snippet of code that does what we want, but we want
to turn it into a function

``` r
random_sequence_generator <- function(seq_length=50){
  x = c('A','T','C','G')
  return(sample(x, seq_length, replace=T))
}

random_sequence_generator(300)
```

      [1] "C" "C" "C" "C" "T" "A" "C" "T" "A" "A" "C" "A" "A" "T" "G" "A" "T" "G"
     [19] "T" "T" "G" "G" "G" "C" "T" "T" "A" "A" "C" "C" "G" "G" "T" "A" "T" "G"
     [37] "A" "C" "A" "A" "A" "G" "G" "C" "G" "T" "C" "T" "C" "G" "C" "G" "C" "A"
     [55] "G" "C" "C" "T" "C" "C" "A" "C" "C" "A" "C" "G" "A" "T" "A" "T" "T" "A"
     [73] "C" "A" "G" "A" "G" "G" "C" "A" "C" "A" "G" "C" "A" "G" "C" "G" "G" "T"
     [91] "A" "T" "T" "G" "A" "A" "G" "C" "G" "G" "A" "T" "C" "T" "A" "T" "C" "T"
    [109] "C" "A" "T" "G" "C" "C" "G" "G" "G" "C" "A" "A" "G" "A" "T" "C" "C" "T"
    [127] "A" "A" "G" "T" "G" "G" "C" "G" "C" "A" "A" "G" "T" "G" "T" "A" "G" "T"
    [145] "T" "T" "G" "C" "A" "T" "T" "A" "G" "C" "T" "C" "C" "G" "G" "A" "A" "C"
    [163] "C" "T" "C" "G" "T" "G" "C" "T" "G" "T" "C" "A" "C" "G" "T" "T" "G" "C"
    [181] "A" "A" "T" "G" "A" "C" "A" "T" "T" "G" "G" "A" "C" "C" "A" "A" "C" "G"
    [199] "G" "C" "A" "T" "T" "G" "A" "T" "A" "T" "A" "T" "A" "T" "C" "C" "A" "G"
    [217] "T" "T" "C" "C" "C" "T" "A" "T" "A" "A" "T" "A" "T" "T" "T" "T" "A" "C"
    [235] "C" "G" "C" "T" "G" "G" "A" "C" "C" "T" "T" "A" "T" "G" "A" "G" "A" "T"
    [253] "C" "C" "G" "G" "G" "G" "G" "T" "C" "T" "G" "A" "A" "C" "G" "C" "T" "C"
    [271] "T" "C" "T" "C" "C" "A" "T" "T" "T" "T" "A" "G" "G" "T" "G" "T" "C" "A"
    [289] "A" "G" "G" "T" "A" "G" "T" "C" "C" "G" "G" "A"

``` r
x <- random_sequence_generator(6)
x
```

    [1] "C" "C" "C" "C" "A" "G"

\###Optional format switch

At the moment, our function returns sequences like this: “C” “T” “C” “T”
“T” “G” (i.e. a multi-element character vector with one base per
element).

We may want it to look like this: \[“CTCTTG”\]

A base R function that might help us here is ‘paste()’

``` r
random_sequence_generator <- function(seq_length=50){
  bases = c('A','T','C','G')
  x = c(sample(bases, seq_length, replace=T))
  paste(x, collapse = "")
}

random_sequence_generator(50)
```

    [1] "TACAGACTAATGACAAACTGCATCGTTGTCCTTTTCTAGAGACGAGTCCT"

We want to allow the user to pick the format, for this we can use a T/F
kind of input argument

``` r
generate_dna <- function(seqlength=25, fasta=TRUE){
  n <- sample(c("A","C","G","T"), size=seqlength, replace=TRUE)
  if(fasta){
    id <- paste(">len", seqlength,  sep="")
    n <- (paste(n, collapse=""))
    cat(id, "\n", n, "\n")
  }
  return(n)
}
```

``` r
x <- generate_dna(6)
```

    >len6 
     TTAGGA 

``` r
x
```

    [1] "TTAGGA"

``` r
x <- generate_dna(6, fasta=FALSE)
x
```

    [1] "A" "T" "T" "A" "A" "C"

## Generating proteins

``` r
generate_protein <- function(protein_length=10, fasta=TRUE){
  aas = c("A","R","N","D","C","E","Q","G","H","I","L","K","M","F","P","S","T","W","Y","V")
  n <- sample(aas, size=protein_length, replace=TRUE)
  if(fasta){
    id <- paste(">len", protein_length,  sep="")
    n <- (paste(n, collapse=""))
    cat(id, "\n", n, "\n")
  }
  return(n)
}
```

``` r
new_protein <- generate_protein(8)
```

    >len8 
     VLCICLWV 

``` r
for (x in c(6:13)) {
  generate_protein(x)
}
```

    >len6 
     ANWYHG 
    >len7 
     YALEFPC 
    >len8 
     PPLKHLQA 
    >len9 
     NPKHDWRYR 
    >len10 
     RCFVPCQKQT 
    >len11 
     RFWARPECTRR 
    >len12 
     QIMAEWKCPNDP 
    >len13 
     EWPSALFELFTYA 

Another very R specific way to do this is with the ‘sapply()’ function

``` r
sapply(6:13, generate_protein)
```

    >len6 
     PWYDNR 
    >len7 
     QWGAGRN 
    >len8 
     HAREPYGE 
    >len9 
     AAQQSAMWF 
    >len10 
     KGILFKWSGP 
    >len11 
     YIRAAACAYSC 
    >len12 
     HQYYSGLIYIQW 
    >len13 
     SIKIIPGPLCLWN 

    [1] "PWYDNR"        "QWGAGRN"       "HAREPYGE"      "AAQQSAMWF"    
    [5] "KGILFKWSGP"    "YIRAAACAYSC"   "HQYYSGLIYIQW"  "SIKIIPGPLCLWN"

> Q. Are these sequences unique in nature?

Length %Cov %Ide Unique? 6) 100.00% 100.00% N 7) 100.00% 100.00% N 8)
100.00% 87.50% Y 9) 100.00% 88.89% Y 10) 100.00% 90.00% Y 11) 82% 88.89%
Y 12) 83% 90.00% Y 13) 85% 81.82% Y

The odds of creating a unique sequence is related to the total number of
possible permutations of amino acids that can exist in a peptide. The
number of permutations equals 20^(peptide length). You get past 1
billion permutations by n=7, and the permutations grow exponentially
from there, so it becomes exceedingly unlikely even in the bank of all
possible peptides that a match will be generated randomly past n=9 or
so.

Most MHC class II proteins probably also bind 9-mers for this reason.
Any lower than that would likely result in auto-immune activation. The
immune cells would likely bind to host proteins in addition to foreign
ones, causing many problems if the protein sequences were any smaller
than 8 or 9.
