# Class 7: Machine Learning 1
Shahar Schwartz

## Background

Today we will explore some unsupervised machine learning methods that
are very popular bioinformatics, include clustering and dimensionality
reduction methods.

## K-means clustering

The main function in base R for K-means is called “kmeans()”

Before going too deep lets make up some data to cluster where we know
what the answer should be. For this we can use the ‘rnorm()’ function.

``` r
hist(rnorm(10000))
```

![](lab7_files/figure-commonmark/unnamed-chunk-1-1.png)

> Q. Return 30 numbers centered at +3 taken from the normal distribution
> combined with another normal distribution centered at -3, again with
> normal distribution

``` r
x <- c(rnorm(30, mean=3), rnorm(30, mean=-3))
x
```

     [1]  2.1639636  3.2317385  1.5937745  2.7310892  1.6791354  0.9810458
     [7]  3.1069977  3.8318389  5.7011962  2.0785256  4.0193899  1.6707262
    [13]  2.1050751  2.7700266  2.7605615  2.5517699  2.5588261  4.3138367
    [19]  2.5964928  2.0353711  3.2068978  3.0985746  2.6924690  3.1545816
    [25]  4.5560687  2.9636697  3.0439625  2.6442235  4.2118274  2.4567638
    [31] -2.1037310 -3.1755036 -4.5305297 -3.4820377 -5.7037945 -3.4156070
    [37] -2.4966424 -2.4034229 -3.0080707 -2.2462320 -3.0279215 -3.4740168
    [43] -2.4601360 -3.1426559 -1.8941935 -2.6821521 -3.1813926 -3.6236111
    [49] -2.4388494 -1.7481668 -2.6195374 -0.9094453 -2.9132350 -1.9993684
    [55] -0.9962680 -3.5093799 -3.4515285 -3.9086055 -2.5020587 -3.0893699

``` r
z <- cbind(x=x, y=rev(x))
z
```

                   x          y
     [1,]  2.1639636 -3.0893699
     [2,]  3.2317385 -2.5020587
     [3,]  1.5937745 -3.9086055
     [4,]  2.7310892 -3.4515285
     [5,]  1.6791354 -3.5093799
     [6,]  0.9810458 -0.9962680
     [7,]  3.1069977 -1.9993684
     [8,]  3.8318389 -2.9132350
     [9,]  5.7011962 -0.9094453
    [10,]  2.0785256 -2.6195374
    [11,]  4.0193899 -1.7481668
    [12,]  1.6707262 -2.4388494
    [13,]  2.1050751 -3.6236111
    [14,]  2.7700266 -3.1813926
    [15,]  2.7605615 -2.6821521
    [16,]  2.5517699 -1.8941935
    [17,]  2.5588261 -3.1426559
    [18,]  4.3138367 -2.4601360
    [19,]  2.5964928 -3.4740168
    [20,]  2.0353711 -3.0279215
    [21,]  3.2068978 -2.2462320
    [22,]  3.0985746 -3.0080707
    [23,]  2.6924690 -2.4034229
    [24,]  3.1545816 -2.4966424
    [25,]  4.5560687 -3.4156070
    [26,]  2.9636697 -5.7037945
    [27,]  3.0439625 -3.4820377
    [28,]  2.6442235 -4.5305297
    [29,]  4.2118274 -3.1755036
    [30,]  2.4567638 -2.1037310
    [31,] -2.1037310  2.4567638
    [32,] -3.1755036  4.2118274
    [33,] -4.5305297  2.6442235
    [34,] -3.4820377  3.0439625
    [35,] -5.7037945  2.9636697
    [36,] -3.4156070  4.5560687
    [37,] -2.4966424  3.1545816
    [38,] -2.4034229  2.6924690
    [39,] -3.0080707  3.0985746
    [40,] -2.2462320  3.2068978
    [41,] -3.0279215  2.0353711
    [42,] -3.4740168  2.5964928
    [43,] -2.4601360  4.3138367
    [44,] -3.1426559  2.5588261
    [45,] -1.8941935  2.5517699
    [46,] -2.6821521  2.7605615
    [47,] -3.1813926  2.7700266
    [48,] -3.6236111  2.1050751
    [49,] -2.4388494  1.6707262
    [50,] -1.7481668  4.0193899
    [51,] -2.6195374  2.0785256
    [52,] -0.9094453  5.7011962
    [53,] -2.9132350  3.8318389
    [54,] -1.9993684  3.1069977
    [55,] -0.9962680  0.9810458
    [56,] -3.5093799  1.6791354
    [57,] -3.4515285  2.7310892
    [58,] -3.9086055  1.5937745
    [59,] -2.5020587  3.2317385
    [60,] -3.0893699  2.1639636

``` r
plot(z)
```

![](lab7_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
k <- kmeans(z, 2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1 -2.871249  2.883681
    2  2.883681 -2.871249

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 55.3055 55.3055
     (between_SS / total_SS =  90.0 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

> Q. How do you get at the main clustering result (i.e. the “clustering
> vector”)

``` r
k$centers
```

              x         y
    1 -2.871249  2.883681
    2  2.883681 -2.871249

> Q. Make a results figure showing our data colored by cluster
> membership and for bonus points add the cluster centers in a different
> color

``` r
plot(z, col=k$cluster)
points(k$centers, col="blue", pch=12, cex=4)
```

![](lab7_files/figure-commonmark/unnamed-chunk-7-1.png)

> Q. Run K-means again and cluster into 4 groups and show the results
> figure as above

``` r
k4 <- kmeans(z, 4)
plot(z, col=k4$cluster)
points(k4$centers, col="blue", pch=12, cex=4)
```

![](lab7_files/figure-commonmark/unnamed-chunk-8-1.png)

> Q. Run kmeans with different values of ‘centers’ between 1 and 10

``` r
ans <- NULL

for(i in 1:10){
  ki <- kmeans(z, i)
  plot(z, col=ki$cluster)
  ans <- c(ans, ki$tot.withinss)
}
```

![](lab7_files/figure-commonmark/unnamed-chunk-9-1.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-2.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-3.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-4.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-5.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-6.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-7.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-8.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-9.png)

![](lab7_files/figure-commonmark/unnamed-chunk-9-10.png)

``` r
plot(ans, type = "b")
```

![](lab7_files/figure-commonmark/unnamed-chunk-10-1.png)

## Hierarchical clustering

The main function for Hierarchical Clustering in base R is called
‘hclust()’.

This function does not take our “raw” data for clustering rather you
must provide it with a “distance matrix” computed from your data.

``` r
d <- dist(z, diag = T, upper = T)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

there is a plot function for hclust results

``` r
plot(hc)
```

![](lab7_files/figure-commonmark/unnamed-chunk-12-1.png)

We can “cut” our tree at a given height to yield groupings
(i.e. clusters). In R we do this with the ‘cutree()’

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 2 2 2 2 2

We can also run cutree with “k=2” instead of a give “h=” height value.

``` r
grps <- cutree(hc, k=2)
grps
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 2 2 2 2 2

> Q. Make a results figure of our data “z” colored by our Hierarchical
> CLustering results

``` r
plot(z, col=grps)
```

![](lab7_files/figure-commonmark/unnamed-chunk-15-1.png)

## Principal Component Analysis (PCA)

Here we play with some silly data on the unhealthy eating habits of
folks from the UK.

### Data import

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url)
```

``` r
rownames(x) <- x[,1]
x <- x[,1]
x
```

     [1] "Cheese"              "Carcass_meat "       "Other_meat "        
     [4] "Fish"                "Fats_and_oils "      "Sugars"             
     [7] "Fresh_potatoes "     "Fresh_Veg "          "Other_Veg "         
    [10] "Processed_potatoes " "Processed_Veg "      "Fresh_fruit "       
    [13] "Cereals "            "Beverages"           "Soft_drinks "       
    [16] "Alcoholic_drinks "   "Confectionery "     

``` r
url <- "https://tinyurl.com/UK-foods"
x <- read.csv(url, row.names = 1)
```

``` r
barplot(as.matrix(x), beside=T, col=rainbow(nrow(x)))
axis(4, at=c(100,1000))
```

![](lab7_files/figure-commonmark/unnamed-chunk-19-1.png)

A plot that is somewhat useful is a pairs plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](lab7_files/figure-commonmark/unnamed-chunk-20-1.png)

for a heatmap we can use the **pheatmap** package

``` r
library(pheatmap)

pheatmap( as.matrix(x) )
```

![](lab7_files/figure-commonmark/unnamed-chunk-21-1.png)

## PCA to the rescue

The main function i “base R” for PCA is called ‘prcomp()’

For this function we will want to take the transpose of our data so we
analyze the foods.

``` r
pca <- prcomp(t(x))
```

We can see how well our PCs are doing

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 3.176e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.2

Let’s make our main PC plot results figure

``` r
ggplot(pca$x) +
  aes(PC1, PC2) +
  geom_point(col=c("orange","red","blue","darkgreen"))
```

![](lab7_files/figure-commonmark/unnamed-chunk-25-1.png)

Finally, let’s plot the variable “loadings” i.e. how the original
variables contribute to the PC1

``` r
ggplot(pca$rotation)+
  aes(PC1, rownames(pca$rotation))+
  geom_col()
```

![](lab7_files/figure-commonmark/unnamed-chunk-26-1.png)
