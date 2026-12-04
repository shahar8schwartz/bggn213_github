# lab17
Shahar Schwartz

``` r
mxl <- read.csv("MXL.csv")
head(mxl)
```

      Sample..Male.Female.Unknown. Genotype..forward.strand. Population.s. Father
    1                  NA19648 (F)                       A|A ALL, AMR, MXL      -
    2                  NA19649 (M)                       G|G ALL, AMR, MXL      -
    3                  NA19651 (F)                       A|A ALL, AMR, MXL      -
    4                  NA19652 (M)                       G|G ALL, AMR, MXL      -
    5                  NA19654 (F)                       G|G ALL, AMR, MXL      -
    6                  NA19655 (M)                       A|G ALL, AMR, MXL      -
      Mother
    1      -
    2      -
    3      -
    4      -
    5      -
    6      -

``` r
table(mxl$Genotype..forward.strand.) * 100 / nrow(mxl)
```

        A|A     A|G     G|A     G|G 
    34.3750 32.8125 18.7500 14.0625 

``` r
expr <- read.table("sample_exp.txt")
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
nrow(expr)
```

    [1] 462

462 samples in total

``` r
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

The distributions of the different genotype sample sizes are are A/A
108, A/G 246, G/G 121

Now to calculate the median expression for each genotype group, we can
use the `aggregate` function.

``` r
aggregate(exp ~ geno, data = expr, FUN = median)
```

      geno      exp
    1  A/A 31.24847
    2  A/G 25.06486
    3  G/G 20.07363

So median expression is A/A 31.25, A/G 25.06, G/G 20.07

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.2

``` r
ggplot(expr) + aes(x=geno, y=exp, colour = geno) + geom_boxplot(notch = TRUE) + geom_jitter(width = 0.1) + theme_classic() + labs(x = "Genotype", y = "Expression")
```

![](lab17_files/figure-commonmark/unnamed-chunk-8-1.png)
