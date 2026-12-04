# Lab 15
Shahar Schwartz

nano: a very basic text editor pwd: print working directory ls: list
files and directories cd: change directory rm: remove cp: copy files or
directories: ‘cp SOURCE DESTINATION’ mv: move files or directories: ‘cp
SOURCE DESTINATION’ less: view files (scrollable)

\#KEY = “bggn213_SS.pem” \#SERVER =
ubuntu@ec2-184-35-250-181.us-west-2.compute.amazonaws.com

\#ssh -i \$KEY \$SERVER \#scp -i \$KEY
\$SERVER:/home/ubuntu/work/results.txt

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

The star selects all the .faa.gz files instead of just one at a time

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

By running “grep -c”\>” mouse.1.protein.faa” I get 57055, so there are
57055 sequences in the mouse.1.protein.faa file.

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

It prints out the first two mouse genes again

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

It appends the output to the file instead of overwriting it.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

95

> Q6: From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim("results.txt", header=FALSE)

# Set the colnames
colnames(res) <- c("qseqid", "sseqid", "pident",
                   "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart",
                   "send", "evalue", "bitscore")

nrow(res)
```

    [1] 52447

52447

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.2

``` r
ggplot(res, aes(x=bitscore)) +
  geom_histogram(binwidth=10, fill="blue", color="black") +
  labs(title="Histogram of Bitscore Values", x="Bitscore", y="Frequency") +
  theme_minimal()
```

![](class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

Min. 1st Qu. Median Mean 3rd Qu. Max. 26.2 184.0 225.0 223.3 266.0 897.0

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x=pident, y=bitscore)) +
  geom_point(alpha=0.5) +
  labs(title="Percent Identity vs Bitscore", x="Percent Identity", y="Bitscore") +
  theme_minimal()
```

![](class15_files/figure-commonmark/unnamed-chunk-3-1.png)

I don’t know if there’s a straightforward relationship persay but it
does look like there’s generally a positive correlation of some kind

> Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(x=pident*length, y=bitscore)) +
  geom_point(alpha=0.1) +
  geom_smooth(method="lm", color="red") +
  labs(title="Percent Identity vs Bitscore with Trend Line", x="Percent Identity*Alignment Length", y="Bitscore") +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](class15_files/figure-commonmark/unnamed-chunk-4-1.png)

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(x=pident*length, y=-log10(evalue))) +
  geom_point(alpha=0.1) +
  geom_smooth(method="lm", color="red") +
  labs(title="-log(E-value) vs Percent Identity*Alignment Length with Trend Line", x="Percent Identity*Alignment Length", y="-log(E-value)") +
  theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](class15_files/figure-commonmark/unnamed-chunk-5-1.png)
