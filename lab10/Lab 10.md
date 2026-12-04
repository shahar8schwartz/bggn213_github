# Halloween Project
Shahar Schwartz

## Background

In this mini-project, you will explore FiveThirtyEight’s Halloween Candy
dataset. FiveThirtyEight, sometimes rendered as just 538, is an American
website that focuses mostly on opinion poll analysis, politics,
economics, and sports blogging. They recently ran a rather large poll to
determine which candy their readers like best. From their website:
“While we don’t know who exactly voted, we do know this: 8,371 different
IP addresses voted on about 269,000 randomly generated candy match-ups”.

So what is the top ranked snack-sized Halloween candy? What made some
candies more desirable than others? Was it price? Maybe it was just
sugar content? Were they chocolate? Did they contain peanuts or almonds?
How about crisped rice or other biscuit-esque component, like a Kit Kat
or malted milk ball? Was it fruit flavored? Was it made of hard candy,
like a lollipop or a strawberry bon bon? Was there nougat? What even is
nougat? I know I like nougat, but I still have no real clue what the
damn thing is.

Your task is to explore their candy dataset to find out answers to these
types of questions - but most of all your job is to have fun, learn by
doing hands on data analysis, and hopefully make this type of analysis
less frightening for the future! Let’s get started.

### 1.1 Learning Objectives

Building on your work with PCA in the previous labs (UK Foods, RNA-seq
and beast cancer biopsy analysis), this mini-project gives you the
opportunity to apply your data analysis skills to a new, tastier
dataset. By the end of this lab, you should be able to:

Import and explore an unfamiliar dataset to quickly characterize its
structure and identify variables requiring special handling; Create and
iteratively refine effective visualizations including ranked bar plots
and scatter plots with ggrepel() labels, and interactive plotly()
graphics to explore and communicate patterns in data; Generate and
interpret correlation matrices to identify relationships between
variables; Conduct principal component analysis (PCA) with appropriate
scaling, interpret variance explained, and create score plots (PC1 vs
PC2) to reveal clustering structure in high-dimensional data; Interpret
PCA loadings to understand which original variables drive separation
along principal components, connecting these back to the correlation
structure; Synthesize multiple analyses (exploration, correlation, PCA)
to draw substantive, data-driven conclusions.

## Importing candy data

First things first, let’s get the data from the FiveThirtyEight GitHub
repo. You can either read from the URL directly or download this
candy-data.csv file and place it in your project directory. Either way
we need to load it up with read.csv() and inspect the data to see
exactly what we’re dealing with.

``` r
candy_file <- "candy-data.csv"

candy = read.csv(candy_file, row.names=1)
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

\###What is in the dataset?

The dataset includes all sorts of information about different kinds of
candy. For example, is a candy chocolaty? Does it have nougat? How does
its cost compare to other candies? How many people prefer one candy over
another?

According to 538 the columns in the dataset include:

chocolate: Does it contain chocolate? fruity: Is it fruit flavored?
caramel: Is there caramel in the candy? peanutyalmondy: Does it contain
peanuts, peanut butter or almonds? nougat: Does it contain nougat?
crispedricewafer: Does it contain crisped rice, wafers, or a cookie
component? hard: Is it a hard candy? bar: Is it a candy bar? pluribus:
Is it one of many candies in a bag or box? sugarpercent: The percentile
of sugar it falls under within the data set. pricepercent: The unit
price percentile compared to the rest of the set. winpercent: The
overall win percentage according to 269,000 match-ups (more on this in a
moment).

We will take a whirlwind tour of this dataset and in the process answer
the questions highlighted in red throughout this page that aim to guide
your exploration process. We will then wrap up by trying Principal
Component Analysis (PCA) on this dataset to get yet more experience with
this important multivariate method. It will yield a kind of “Map of
Halloween Candy Space”. How cool is that! Let’s explore…

> Q1. How many different candy types are in this dataset?

``` r
dim(candy)
```

    [1] 85 12

There are 85 rows, so there’s 85 types of candy

> Q2. How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

There are 38 fruity candies in the dataset

\###What is your favorite candy?

One of the most interesting variables in the dataset is winpercent. For
a given candy this value is the percentage of people who prefer this
candy over another randomly chosen candy from the dataset (what 538 term
a match-up). Higher values indicate a more popular candy.

We can find the winpercent value for Twix by using its name to access
the corresponding row of the dataset. This is because the dataset has
each candy name as rownames (recall that we set this when we imported
the original CSV file). For example the code for Twix is:

``` r
candy["Twix", ]$winpercent
```

    [1] 81.64291

An alternate way to do this is with the help of the dplyr package that
we have seen previously:

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

         winpercent
    Twix   81.64291

> Q3. What is your favorite candy (other than Twix) in the dataset and
> what is it’s winpercent value?

``` r
candy |> 
  filter(row.names(candy)=="Skittles wildberry") |> 
  select(winpercent)
```

                       winpercent
    Skittles wildberry    55.1037

Well my FAVORITE is Hi-chew but seeing as that’s not there I went with
Skittles wildberry which has a win percent of 55.1

> Q4. What is the winpercent value for “Kit Kat”?

``` r
candy |> 
  filter(row.names(candy)=="Kit Kat") |> 
  select(winpercent)
```

            winpercent
    Kit Kat    76.7686

Kit kat win% is 76.8%

> Q5. What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy |> 
  filter(row.names(candy)=="Tootsie Roll Snack Bars") |> 
  select(winpercent)
```

                            winpercent
    Tootsie Roll Snack Bars    49.6535

49.7% winrate for Tootsie Roll Snack Bars

\###Side-note: the skimr::skim() function

There is a useful skim() function in the skimr package that can help
give you a quick overview of a given dataset. Let’s install this package
and try it on our candy data.

``` r
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

From your use of the skim() function use the output to answer the
following:

> Q6. Is there any variable/column that looks to be on a different scale
> to the majority of the other columns in the dataset?

Yes, winpercent is the only one that’s not between 0 and 1

> Q7. What do you think a zero and one represent for the
> candy\$chocolate column?

I think 0 corresponds to FALSE for the chocolate attribute and 1
corresponds to TRUE for the chocolate attribute. In layman’s terms it
asks whether the candy has chocolate or not

## Exploratory analysis

A good place to start any exploratory analysis is with a histogram. You
can do this most easily with the base R function hist(). Alternatively,
you can use ggplot() with geom_histogram(). Either works well in this
case and (as always) its your choice.

> Q8. Plot a histogram of winpercent values using both base R and
> ggplot2.

``` r
hist(candy$winpercent)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.2

``` r
ggplot(candy, aes(winpercent)) +
  geom_histogram(binwidth = 10)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-11-1.png)

> Q9. Is the distribution of winpercent values symmetrical?

I would say not, I think the plots are right tailed

> Q10. Is the center of the distribution above or below 50%?

``` r
median(candy$winpercent)
```

    [1] 47.82975

Median is below 50%, so the center of the distribtion is below 50%

> Q11. On average is chocolate candy higher or lower ranked than fruit
> candy?

``` r
chocolate_candy <- filter(candy, chocolate==1)
fruit_candy <- filter(candy, fruity==1)

mean(chocolate_candy$winpercent)
```

    [1] 60.92153

``` r
mean(fruit_candy$winpercent)
```

    [1] 44.11974

Mean of the chocolate candy winpercent = 61 percent, mean of the fruity
candy winpercent = 44 percent, so the mean is higher for chocolate candy
than fruity candy

> Q12. Is this difference statistically significant?

``` r
t.test(chocolate_candy$winpercent, fruit_candy$winpercent, alternative = "two.sided")
```

        Welch Two Sample t-test

    data:  chocolate_candy$winpercent and fruit_candy$winpercent
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

### Overall Candy Rankings

Let’s use the base R order() function together with head() to sort the
whole dataset by a variable/column of interest. Or if you have been
getting into the tidyverse and the dplyr package you can use the
arrange() function together with head() to do the same thing and answer
the following questions:

> Q13. What are the five least liked candy types in this set?

``` r
head(candy[order(candy$winpercent),], 5)
```

                       chocolate fruity caramel peanutyalmondy nougat
    Nik L Nip                  0      1       0              0      0
    Boston Baked Beans         0      0       0              1      0
    Chiclets                   0      1       0              0      0
    Super Bubble               0      1       0              0      0
    Jawbusters                 0      1       0              0      0
                       crispedricewafer hard bar pluribus sugarpercent pricepercent
    Nik L Nip                         0    0   0        1        0.197        0.976
    Boston Baked Beans                0    0   0        1        0.313        0.511
    Chiclets                          0    0   0        1        0.046        0.325
    Super Bubble                      0    0   0        0        0.162        0.116
    Jawbusters                        0    1   0        1        0.093        0.511
                       winpercent
    Nik L Nip            22.44534
    Boston Baked Beans   23.41782
    Chiclets             24.52499
    Super Bubble         27.30386
    Jawbusters           28.12744

The least popular are Nik L Nip, Boston Baked Beans, Chiclets, Super
Bubble, and Jawbusters

> Q14. What are the top 5 all time favorite candy types out of this set?

``` r
tail(candy[order(candy$winpercent),], 5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Snickers                          1      0       1              1      1
    Kit Kat                           1      0       0              0      0
    Twix                              1      0       1              0      0
    Reese's Miniatures                1      0       0              1      0
    Reese's Peanut Butter cup         1      0       0              1      0
                              crispedricewafer hard bar pluribus sugarpercent
    Snickers                                 0    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Twix                                     1    0   1        0        0.546
    Reese's Miniatures                       0    0   0        0        0.034
    Reese's Peanut Butter cup                0    0   0        0        0.720
                              pricepercent winpercent
    Snickers                         0.651   76.67378
    Kit Kat                          0.511   76.76860
    Twix                             0.906   81.64291
    Reese's Miniatures               0.279   81.86626
    Reese's Peanut Butter cup        0.651   84.18029

The favorites are Snickets, Kit Kat, Twix, Reese’s Miniatures, and
Reese’s Peanut Butter Cups

To examine more of the dataset in this vain we can make a barplot to
visualize the overall rankings. As always we will use an iterative
approach to building a useful visualization by getting a rough starting
plot and then refining and adding useful details in a step-wise process.

> Q15. Make a first barplot of candy ranking based on winpercent values.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, row.names(candy)) +
  geom_col()
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-17-1.png)

> Q16. This is quite ugly, use the reorder() function to get the bars
> sorted by winpercent?

``` r
my_cols <-  rep("black", nrow(candy))
my_cols
```

     [1] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [10] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [19] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [28] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [37] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [46] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [55] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [64] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [73] "black" "black" "black" "black" "black" "black" "black" "black" "black"
    [82] "black" "black" "black" "black"

``` r
ggplot(candy) + 
  aes(winpercent, reorder(row.names(candy), winpercent)) +
  geom_col(fill=my_cols)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-19-1.png)

``` r
my_cols <-  rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] <- "chocolate"
my_cols[as.logical(candy$bar)] <- "brown"
my_cols[as.logical(candy$fruity)] <- "red"
my_cols
```

     [1] "brown"     "brown"     "black"     "black"     "red"       "brown"    
     [7] "brown"     "black"     "black"     "red"       "brown"     "red"      
    [13] "red"       "red"       "red"       "red"       "red"       "red"      
    [19] "red"       "black"     "red"       "red"       "chocolate" "brown"    
    [25] "brown"     "brown"     "red"       "chocolate" "brown"     "red"      
    [31] "red"       "red"       "chocolate" "chocolate" "red"       "chocolate"
    [37] "brown"     "brown"     "brown"     "brown"     "brown"     "red"      
    [43] "brown"     "brown"     "red"       "red"       "brown"     "chocolate"
    [49] "black"     "red"       "red"       "chocolate" "chocolate" "chocolate"
    [55] "chocolate" "red"       "chocolate" "black"     "red"       "chocolate"
    [61] "red"       "red"       "chocolate" "red"       "brown"     "brown"    
    [67] "red"       "red"       "red"       "red"       "black"     "black"    
    [73] "red"       "red"       "red"       "chocolate" "chocolate" "brown"    
    [79] "red"       "brown"     "red"       "red"       "red"       "black"    
    [85] "chocolate"

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
ggsave(filename = "barplot.png", height = 30, width = 15, units = "cm")
```

![](barplot.png)

Now, for the first time, using this plot we can answer questions like:

> Q17. What is the worst ranked chocolate candy?

Sixlets

> Q18. What is the best ranked fruity candy?

Starburst

\###Taking a look at pricepercent

make a plot of winpercent vs the pricepercent variable. The pricepercent
variable records the percentile rank of the candy’s price against all
the other candies in the dataset. Lower values are less expensive and
higher values are more expensive.

To this plot we will add text labels so we can more easily identify a
given candy. There is a regular geom_label() that comes with ggplot2.
However, as there are quite a few candies in our dataset lots of these
labels will be overlapping and hard to read. To help with this we can
use the geom_text_repel() function from the ggrepel package.

``` r
library(ggrepel)

# How about a plot of win vs price
ggplot(candy) +
  aes(winpercent, pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 7)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-23-1.png)

> Q19. Which candy type is the highest ranked in terms of winpercent for
> the least money - i.e. offers the most bang for your buck?

It’s not a convex hull, but for my money I think Reese’s Miniatures is
the one that makes the most sense in terms of maximizing winpercent
while minimizing pricepercent

> Q20. What are the top 5 most expensive candy types in the dataset and
> of these which is the least popular?

``` r
tail(candy[order(candy$pricepercent),], 5)
```

                           chocolate fruity caramel peanutyalmondy nougat
    Hershey's Special Dark         1      0       0              0      0
    Mr Good Bar                    1      0       0              1      0
    Ring pop                       0      1       0              0      0
    Nik L Nip                      0      1       0              0      0
    Nestle Smarties                1      0       0              0      0
                           crispedricewafer hard bar pluribus sugarpercent
    Hershey's Special Dark                0    0   1        0        0.430
    Mr Good Bar                           0    0   1        0        0.313
    Ring pop                              0    1   0        0        0.732
    Nik L Nip                             0    0   0        1        0.197
    Nestle Smarties                       0    0   0        1        0.267
                           pricepercent winpercent
    Hershey's Special Dark        0.918   59.23612
    Mr Good Bar                   0.918   54.52645
    Ring pop                      0.965   35.29076
    Nik L Nip                     0.976   22.44534
    Nestle Smarties               0.976   37.88719

Most expensive are Hershey’s special dark, mr good bar, ring pop, nik l
nip, and nestle smarties. Of these, Nik L Nip is the leats popular.

\###Exploring the correlation structure

Before we dive into PCA in the next section, it’s worth pausing to look
more closely at the correlations between all pairs of variables.

We have already seen that being a chocolate candy tends to imply being
relatively expensive and popular - in other words, these variables are
positively correlated with one another. Here we will examine the
magnitude and direction of all variable pair combinations to see how
they relate to each other more broadly.

Side-note: This matters especially because PCA operates not on raw data
but on the relationships between variables. Specifically, it finds the
directions that capture the most co-variation in your data.

This is also why we will use scale=TRUE when calling prcomp() in the
next section: it ensures all variables contribute equally by working
from correlations (standardized and scale-free) rather than raw
covariances, which would be dominated by whichever variable happens to
have the largest numeric range. Can you guess which variable in our
dataset that would be?

An important point here is to think of the analysis below as a preview
of your upcoming PCA results: the patterns we spot here should reappear
in the loadings plot at the end of the next section.

The code below calculates the pairwise correlation between all variables
and views the results with the corrplot package to plot a correlation
matrix.

``` r
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-25-1.png)

``` r
cij
```

                      chocolate      fruity     caramel peanutyalmondy      nougat
    chocolate         1.0000000 -0.74172106  0.24987535     0.37782357  0.25489183
    fruity           -0.7417211  1.00000000 -0.33548538    -0.39928014 -0.26936712
    caramel           0.2498753 -0.33548538  1.00000000     0.05935614  0.32849280
    peanutyalmondy    0.3778236 -0.39928014  0.05935614     1.00000000  0.21311310
    nougat            0.2548918 -0.26936712  0.32849280     0.21311310  1.00000000
    crispedricewafer  0.3412098 -0.26936712  0.21311310    -0.01764631 -0.08974359
    hard             -0.3441769  0.39067750 -0.12235513    -0.20555661 -0.13867505
    bar               0.5974211 -0.51506558  0.33396002     0.26041960  0.52297636
    pluribus         -0.3396752  0.29972522 -0.26958501    -0.20610932 -0.31033884
    sugarpercent      0.1041691 -0.03439296  0.22193335     0.08788927  0.12308135
    pricepercent      0.5046754 -0.43096853  0.25432709     0.30915323  0.15319643
    winpercent        0.6365167 -0.38093814  0.21341630     0.40619220  0.19937530
                     crispedricewafer        hard         bar    pluribus
    chocolate              0.34120978 -0.34417691  0.59742114 -0.33967519
    fruity                -0.26936712  0.39067750 -0.51506558  0.29972522
    caramel                0.21311310 -0.12235513  0.33396002 -0.26958501
    peanutyalmondy        -0.01764631 -0.20555661  0.26041960 -0.20610932
    nougat                -0.08974359 -0.13867505  0.52297636 -0.31033884
    crispedricewafer       1.00000000 -0.13867505  0.42375093 -0.22469338
    hard                  -0.13867505  1.00000000 -0.26516504  0.01453172
    bar                    0.42375093 -0.26516504  1.00000000 -0.59340892
    pluribus              -0.22469338  0.01453172 -0.59340892  1.00000000
    sugarpercent           0.06994969  0.09180975  0.09998516  0.04552282
    pricepercent           0.32826539 -0.24436534  0.51840654 -0.22079363
    winpercent             0.32467965 -0.31038158  0.42992933 -0.24744787
                     sugarpercent pricepercent winpercent
    chocolate          0.10416906    0.5046754  0.6365167
    fruity            -0.03439296   -0.4309685 -0.3809381
    caramel            0.22193335    0.2543271  0.2134163
    peanutyalmondy     0.08788927    0.3091532  0.4061922
    nougat             0.12308135    0.1531964  0.1993753
    crispedricewafer   0.06994969    0.3282654  0.3246797
    hard               0.09180975   -0.2443653 -0.3103816
    bar                0.09998516    0.5184065  0.4299293
    pluribus           0.04552282   -0.2207936 -0.2474479
    sugarpercent       1.00000000    0.3297064  0.2291507
    pricepercent       0.32970639    1.0000000  0.3453254
    winpercent         0.22915066    0.3453254  1.0000000

A few things to notice about this correlation matrix plot. First, the
diagonal is always perfectly blue (correlation = 1.0) — every variable
is perfectly correlated with itself. Second, the matrix is symmetric:
the correlation between chocolate and bar is the same as between bar and
chocolate, so the upper and lower triangles are mirror images. Most
importantly, this matrix is exactly what PCA will decompose
mathematically. When we run prcomp() on scaled data, it is performing an
eigen-decomposition of this correlation matrix — finding the directions
(eigen-vectors) that explain the most variance (eigen-values). The
loading values you will see shortly are those eigen-vectors, and the
proportion of variance explained by each PC corresponds to its
eigen-value. The corrplot is therefore not just an exploratory tool, it
is the structure that PCA will summarize.

> Q22. Examining this plot what two variables are anti-correlated
> (i.e. have minus values)?

There’s a couple that match this pattern, chocolate and fruity seem
anti-correlated, as do bar and pluribus.

> Q23. Use your corrplot result to make a prediction: which variables do
> you expect will have the largest contributions (i.e. loadings) to PC1
> (i.e., drive the most separation between candies along the first
> principal component)?

I think it will be chocolate and fruity, those seem to correlate
visually with many different things.

\###Principal Component Analysis

Let’s apply PCA using the prcomp() function to our candy dataset
remembering to set the scale=TRUE argument.

Side-note: Feel free to examine what happens if you leave this argument
out (i.e. use the default scale=FALSE). Then examine the summary(pca)
and pca\$rotation\[,1\] component and see that it is dominated by
winpercent (which is after all measured on a very different scale than
the other variables).

``` r
pca <- prcomp(candy, scale = TRUE)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

Now we can plot our main PCA score plot of PC1 vs PC2 using our my_cols
colors for each candy:

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=my_cols)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-27-1.png)

We can make a much nicer plot by adding extra annotation data (like
candy names and winpercent values for example) but it is important to
note that ggplot works best when you supply an input data.frame that
includes a separate column for each of the aesthetics you would like
displayed in your final plot. To accomplish this we can make a new
data.frame here that contains our PCA results with all the rest of our
candy data. We will then use this for making our plots below

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x)
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-29-1.png)

Again we can use the ggrepel package and the function
ggrepel::geom_text_repel() to label up the plot with non overlapping
candy names:

> Q24. Complete the code to generate the “Halloween Candy PCA Space Map”
> above. Be sure to have legable labels along with a plot title and
> subtitle:

``` r
p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title = "Halloween Candy PCA Space",
       subtitle = "colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption = "Data from 538")
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-30-1.png)

``` r
#library(plotly)
#ggplotly(p)

#I think this line is messing with pdf exporting
```

N.B. Note that this plot is an “interactive plot”, you can mouse over
the points to obtain more information on them (called a “tooltip” in
nerd speak) and “pan” to select a sub-region of the plot to zoom in to
see more details. Give it try! Also note that this interactivity will
only work with HTML output and not in PDFs or MSWord documents for
example. This will become important later when you render your lab
report for GradeScope 😉

Let’s finish this section by taking a quick look at our PCA loadings. Do
these make sense to you? Notice the opposite effects of chocolate and
fruity and the similar effects of chocolate and bar (i.e. we already
know they are correlated).

> Q25. Complete the code to generate the loadings plot above. What
> original variables are picked up strongly by PC1 in the positive
> direction? Do these make sense to you? Where did you see this
> relationship highlighted previously?

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation), PC1)) +
  geom_col()
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-32-1.png)

> Q26. Based on your exploratory analysis, correlation findings, and PCA
> results, what combination of characteristics appears to make a
> “winning” candy? How do these different analyses (visualization,
> correlation, PCA) support or complement each other in reaching this
> conclusion?

It seems like chocolate bars seem to be a winning combination based on
this final PC1 analysis, with optional addition of peanut/almond,
caramel, and/or nougat. We know that chocolate candies do generally
better than fruity candies, and this PC1 helps us to identify what
properties have high correlation with chocolate (bar, peantyalmondy,
caramel, nougat).

\###PCA from Scratch on a mystery dataset

So far we have used R’s built-in prcomp() function to perform PCA. But
what is it actually doing mathematically? In this optional section we
will perform PCA “by hand” using matrix algebra and connect this back to
what prcomp() computes for us automatically. To make things concrete —
and a little more fun — we will use a mystery 3D dataset.

``` r
# Read a mystery 3D dataset - what could it be?
m <- read.csv("mystery.csv")
head(m)
```

         x    y    z
    1 40.6 28.3 -1.1
    2 40.1 30.4 -1.1
    3 40.7 31.1 -1.1
    4 42.0 30.4 -1.1
    5 43.5 28.3 -1.1
    6 37.5 28.3 14.5

Let’s start by visualizing the data as a scatter plot in 3D:

``` r
library(scatterplot3d)
scatterplot3d(m)
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-34-1.png)

> Q27. Hmm… can you tell what the mystery dataset represents from this
> 3D plot? Hint: It is something that goes well with chocolate in
> Barry’s opnion.

We find out EVENTUALLY that it’s tea, but we didn’t get there initially
so we need to go through the data

Perhaps it is not particularly clear yet so let’s perform PCA step by
step. Recall from our candy analysis that PCA operates on the covariance
structure of the data. Our first step is therefore to compute the
covariance matrix with the cov() function:

``` r
# Step 1: Compute the covariance matrix
cij <- cov(m)
cij
```

                 x           y           z
    x 2036.5727580 134.9131571  -0.2923907
    y  134.9131571 761.6970573   0.0343026
    z   -0.2923907   0.0343026 553.4070615

Side-note: Notice we are using cov() here rather than cor(). Because our
x, y, and z coordinates are all measured on the same scale (they are all
spatial dimensions of the same object), we do not need to standardize
them — so we work with the covariance matrix directly rather than the
correlation matrix. This is why we will not use scale=TRUE when we call
prcomp() later on when we check our work. Compare this to our candy
analysis where variables were on very different scales and scaling was
essential.

PCA finds the directions of maximum variance in the data by computing
the eigenvectors of the covariance matrix. The eigenvectors define the
new axes (principal components) and the corresponding eigenvalues tell
us how much variance each axis captures:

``` r
# Step 2: Eigen decomposition of the covariance matrix
ans <- eigen(cij)

eigenval <- ans$values   # variance captured by each PC
eigenvec <- ans$vectors  # the new axes (principal components)

# How much variance does each PC capture?
round(cumsum(eigenval) / sum(eigenval) * 100, 2)
```

    [1]  61.18  83.49 100.00

> Q28. What percentage of the total variance is captured by the first
> two principal components together? Does this seem like enough to get a
> meaningful 2D representation of a 3D object?

It’s 83.49, which should be enough to get some meaningful information
out of the PCA

As we have a large amount of variance captured in our first few PCs we
can get a useful lower dimensional representation (e.g. a 2D
representation with a PC1 vs PC2 plot) by “projecting” our original data
onto the first two eigenvectors or PCs.

This projection is simply a matrix multiplication — we are asking “where
does each data point land (or”score”) when we look at the data from the
direction of maximum variance?“:

``` r
# Step 3: Project data onto the top 2 eigenvectors
scores <- as.matrix(m) %*% eigenvec[, 1:2]

# Set some colnames for easier plotting
colnames(scores) <- c("PC1", "PC2")
```

``` r
ggplot(scores) +
  aes(PC1, PC2) +
  geom_point()
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-38-1.png)

> Q29. What is the mystery dataset? Does it make sense that PCA was able
> to recover a recognizable 2D view from 3D data? What has been “lost”
> in the reduction from 3D to 2D?

It’s a tea kettle! You lose the third dimension so it’s just a 2D object
now, which means no depth.

key-point Note that PCA was able to recover “better” axis of maximal
variance that allow us to plot a “better” (i.e. more recognizable) 2D
view from our original 3D data.

Finally, let’s verify our “by-hand” calculation against prcomp() and
plot these results with ggplot:

``` r
# Verify with prcomp() - note no scaling needed here
p <- prcomp(m)
summary(p)
```

    Importance of components:
                               PC1     PC2     PC3
    Standard deviation     45.2846 27.3418 23.5246
    Proportion of Variance  0.6118  0.2230  0.1651
    Cumulative Proportion   0.6118  0.8349  1.0000

And a nicer ggplot version:

``` r
ggplot(p$x) +
  aes(PC1, PC2) +
  geom_point(size=2, col="steelblue", alpha=0.5) +
  labs(title="Mystery dataset: PCA projection",
       subtitle="3D structure recovered in 2D") +
  theme_bw()
```

![](Lab-10_files/figure-commonmark/unnamed-chunk-40-1.png)

> Q30. Do the results from prcomp() match your manual eigen
> decomposition? The scores may differ in sign (direction) — this is
> normal and does not affect interpretation. Why do you think this is?

Yep seems like they match, we did all the under the hood steps of doing
a PCA above so just running prcomp() and getting the same results is not
surprising.
