# class18
Shahar Schwartz

\##Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium Bordetella pertussis (Figure
1). People of all ages can be infected leading to violent coughing fits
followed by a characteristic high-pitched “whoop” like intake of breath.
Children have the highest risk for severe complications and death.
Recent estimates from the WHO indicate that ~16 million cases and
200,000 infant deaths are due to pertussis annually (Black et al. 2010).

\##1. Investigating pertussis cases by year

The United States Centers for Disease Control and Prevention (CDC) has
been compiling reported pertussis case numbers since 1922 in their
National Notifiable Diseases Surveillance System (NNDSS). A CSV format
archival file of this data is available here. You can view and obtain
the latest version of this data on the NNDSS portion of the CDC website.

> Q1. Using either the archival file (pertussis.csv) or the most recent
> data on the NNDSS assign the CDC pertussis case number data to a data
> frame called cdc and use ggplot to make a plot of cases numbers over
> time. To this plot add a line for the introduction of the first
> pertussis vaccine in 1946. You can use the geom_vline() function to
> add this line. See example below.

``` r
library(ggplot2)
```

    Warning: package 'ggplot2' was built under R version 4.6.2

``` r
library(tidyverse)
```

    Warning: package 'tidyverse' was built under R version 4.6.2

    Warning: package 'forcats' was built under R version 4.6.2

    Warning: package 'lubridate' was built under R version 4.6.2

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ lubridate 1.9.5     ✔ tibble    3.3.1
    ✔ purrr     1.2.2     ✔ tidyr     1.3.2
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
cdc <- read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
Pertussus_plot <- ggplot(cdc, aes(x = Year, y = Cases)) +
  geom_line() +
  geom_point() +
  geom_vline(xintercept = 1946, linetype = "dashed", color = "red") +
  labs(title = "Pertussis Cases Over Time",
       x = "Year",
       y = "Number of Cases") +
  theme_minimal()

Pertussus_plot
```

![](class18_files/figure-commonmark/unnamed-chunk-2-1.png)

\##2. A tale of two vaccines (wP & aP)

Two types of pertussis vaccines have been developed: whole-cell
pertussis (wP) and acellular pertussis (aP). The first vaccines were
composed of ‘whole cell’ (wP) inactivated bacteria. The latter aP
vaccines use purified antigens of the bacteria (the most important
pertussis components for our immune system, see Figure 2). These aP
vaccines were developed to have less side effects than the older wP
vaccines and are now the only form administered in the United States.

For motivated readers there is a nice historical account of the wP to aP
vaccine switch in the US in Klein (2014) (Klein 2014)

Let’s return to our CDC data plot and examine what happened after the
switch to the acellular pertussis (aP) vaccination program.

> Q2. Using the ggplot geom_vline() function add lines to your previous
> plot for the 1992 switch to the aP vaccine (DTaP), along with the
> roll-out of “booster shots” in 2005 (Tdap). You can also add a line
> for your birthday or any other notable event that you think might be
> relevant. See example in the hint below. What do you notice about case
> numbers around these events?

``` r
Pertussus_plot + 
  geom_vline(xintercept = 1946, linetype = "dashed", color = "blue") +
  geom_vline(xintercept = 1992, linetype = "dashed", color = "red") +
  geom_vline(xintercept = 2005, linetype = "dashed", color = "green") +
  labs(title = "Pertussis Cases Over Time with Vaccine Introduction and Switches",
       x = "Year",
       y = "Number of Cases") +
  theme_minimal()
```

![](class18_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q3. Describe in your own words what happened after the introduction of
> the aP vaccine? Do you have a possible explanation for the observed
> trend? Discuss this with your classmates and/or instructor.

The aP vaccine didn’t seem to cause a huge difference in terms of a bump
in cases right away. It could be that the bump right before 2005 was due
to the aP vaccine being less effective over time than the whole
bacterial vaccine, thus why the booster is required. Also though, it
seems like if the goal was to introduce a vaccine that didn’t have any
bacterial cells in it, it seems the TDaP vaccine mostly did it’s job in
the moment but failed in that it doesn’t last as long when it comes to
granting immunity for longer.

Additional points for discussion: How are vaccines currently approved?

Typically we first examine ‘Correlates of protection’ which are things
that can be measured within weeks or months after vaccination, and which
are thought to correlate with increased protection from disease. For the
aP vaccine this was an induction of antibodies against pertussis toxin
(PT) in infants at equivalent levels to those induced by the wP vaccine.
The aP vaccines also had less side effects (reduction of sore arms,
fever and pain). Testing for protection induced by a new vaccine
requires a lot of people exposed to the pathogen (like in a pandemic).
It is impossible to discover a effect 10 years post vaccination in the
current trial system. It is unclear what differentiates people that have
been primed with aP vs. wP long term. The CMI-PB project is an attempt
to make data on this question open and examinable by all.

\##3. Exploring CMI-PB data

Why is this vaccine-preventable disease on the upswing? To answer this
question we need to investigate the mechanisms underlying waning
protection against pertussis. This requires evaluation of
pertussis-specific immune responses over time in wP and aP vaccinated
individuals.

The CMI-PB project aims to provide the scientific community with this
very information. In particular, CMI-PB tracks and makes freely
available long-term humoral and cellular immune response data for a
large number of individuals who received either DTwP or DTaP combination
vaccines in infancy followed by Tdap booster vaccinations (Figure 3).

These samples are collected from the same individuals over multiple
time-points both before and after they receive a booster Tdap shot
(Figure 4).

The CMI-PB project has made all of this data freely available to the
scientific community via a web accessible API from their website:
https://www.cmi-pb.org/

The CMI-PB API (like most APIs) sends responses in JSON format. Briefly,
JSON data is formatted as a series of key-value pairs, where a
particular word (“key”) is associated with a particular value. An
example of the JSON format for Ab titer data is shown below:

{ “specimen_id”:1, “isotype”:“IgG”, “is_antigen_specific”:true,
“antigen”:“PT”, “ab_titer”:68.5661390514946, “unit”:“IU/ML”,
“lower_limit_of_detection”:0.53 }

To read these types of files into R we will use the read_json() function
from the jsonlite package. Note that if you want to do more advanced
querys of APIs directly from R you will likely want to explore the more
full featured rjson package. The big advantage of using jsonlite for our
current purposes is that it can simplify JSON key-value pair arrays into
R data frames without much additional effort on our part.

``` r
# Allows us to read, write and process JSON data
library(jsonlite)
```

    Warning: package 'jsonlite' was built under R version 4.6.2

    Attaching package: 'jsonlite'

    The following object is masked from 'package:purrr':

        flatten

Let’s now read the main subject database table from the CMI-PB API. You
can find out more about the content and format of this and other tables
here: https://www.cmi-pb.org/blog/understand-data/

``` r
subject <- read_json("https://www.cmi-pb.org/api/subject", simplifyVector = TRUE) 
```

``` r
head(subject, 3)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset

> Q4. How many aP and wP infancy vaccinated subjects are in the dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

There are 85 wP vaccinated subjects and 87 aP vaccinated subjects in the
dataset.

> Q5. How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

112 female and 60 male subjects/patients are in the dataset.

> Q6. What is the breakdown of race and biological sex (e.g. number of
> Asian females, White males etc…)?

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

                                            Female Male

American Indian/Alaska Native 0 1 Asian 32 12 Black or African American
2 3 More Than One Race 15 4 Native Hawaiian or Other Pacific Islander 1
1 Unknown or Not Reported 14 7 White 48 32

\##Side-Note: Working with dates

``` r
library(lubridate)
```

What is today’s date (at the time I am writing this obviously)

``` r
today()
```

    [1] "2026-12-04"

How many days have passed since new year 2000

``` r
today() - ymd("2000-01-01")
```

    Time difference of 9834 days

What is this in years?

``` r
time_length( today() - ymd("2000-01-01"),  "years")
```

    [1] 26.92402

Note that here we are using the ymd() function to tell lubridate the
format of our particular date and then the time_length() function to
convert days to years.

> Q7: Using this approach determine (i) the average age of wP
> individuals, (ii) the average age of aP individuals; and (iii) are
> they significantly different?

``` r
wP <- time_length(today() - ymd(subject$year_of_birth[subject$infancy_vac == "wP"]), "years")
aP <- time_length(today() - ymd(subject$year_of_birth[subject$infancy_vac == "aP"]), "years")
wP_mean_age <- mean(wP)
aP_mean_age <- mean(aP)
wP_mean_age
```

    [1] 37.57008

``` r
aP_mean_age
```

    [1] 28.81937

``` r
t.test(wP, aP)
```

        Welch Two Sample t-test

    data:  wP and aP
    t = 12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
      7.407351 10.094058
    sample estimates:
    mean of x mean of y 
     37.57008  28.81937 

wP mean = 37.6 years, aP mean = 28.8 years, values ARE significant
(p-value = 2.2e-16)

> Q8: Determine the age of all individuals at time of boost?

``` r
boost_age <- time_length(ymd(subject$date_of_boost) - ymd(subject$year_of_birth), "years")
mean(boost_age)
```

    [1] 26.09105

mean boost age = 26.1 years

> Q9: With the help of a faceted boxplot or histogram (see below), do
> you think these two groups are significantly different?

``` r
print(length(wP))
```

    [1] 85

``` r
wP_plot <- ggplot(data.frame(age = wP)) +
  aes(age) +
  geom_histogram(binwidth = 1) +
  labs(
    title = "wP vaccinated individuals age distribution",
    x = "age (years)",
    y = "count"
  ) +
  coord_cartesian(xlim = c(0, 80)) +
  theme_minimal()

aP_plot <- ggplot(data.frame(age = aP)) +
  aes(age) +
  geom_histogram(binwidth = 1) +
  labs(
    title = "aP vaccinated individuals age distribution",
    x = "age (years)",
    y = "count"
  ) +
  coord_cartesian(xlim = c(0, 80)) +
  theme_minimal()

wP_plot
```

![](class18_files/figure-commonmark/unnamed-chunk-16-1.png)

``` r
aP_plot
```

![](class18_files/figure-commonmark/unnamed-chunk-16-2.png)

I do think the groups are significantly different, the aP group is much
younger than the wP group.

\##Joining multiple tables

Read the specimen and ab_titer tables into R and store the data as
specimen and titer named data frames.

``` r
# Complete the API URLs...
specimen <- read_json("https://www.cmi-pb.org/api/specimen", simplifyVector = TRUE) 
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE) 
```

To know whether a given specimen_id comes from an aP or wP individual we
need to link (a.k.a. “join” or merge) our specimen and subject data
frames. The excellent dplyr package (that we have used previously) has a
family of join() functions that can help us with this common task:

> Q10. Complete the code to join specimen and subject tables to make a
> new merged data frame containing all specimen records along with their
> associated subject details:

``` r
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
dim(meta)
```

    [1] 1503   13

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset

I went with inner join

> Q11. Now using the same procedure join meta with titer data so we can
> further analyze this data in terms of time of visit aP/wP, male/female
> etc.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    20

> Q12. How many specimens (i.e. entries in abdata) do we have for each
> isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

IgE IgG IgG1 IgG2 IgG3 IgG4 6698 7265 11993 12000 12000 12000

\##4. Examine IgG Ab titer levels

Now using our joined/merged/linked abdata dataset filter() for IgG
isotype.

``` r
igg <- abdata |> filter(isotype == "IgG")
head(igg)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgG                TRUE      PT   68.56614       3.736992
    2           1     IgG                TRUE     PRN  332.12718       2.602350
    3           1     IgG                TRUE     FHA 1887.12263      34.050956
    4          19     IgG                TRUE      PT   20.11607       1.096366
    5          19     IgG                TRUE     PRN  976.67419       7.652635
    6          19     IgG                TRUE     FHA   60.76626       1.096457
       unit lower_limit_of_detection subject_id actual_day_relative_to_boost
    1 IU/ML                 0.530000          1                           -3
    2 IU/ML                 6.205949          1                           -3
    3 IU/ML                 4.679535          1                           -3
    4 IU/ML                 0.530000          3                           -3
    5 IU/ML                 6.205949          3                           -3
    6 IU/ML                 4.679535          3                           -3
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             0         Blood     1          wP         Female
    3                             0         Blood     1          wP         Female
    4                             0         Blood     1          wP         Female
    5                             0         Blood     1          wP         Female
    6                             0         Blood     1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4                Unknown White    1983-01-01    2016-10-10 2020_dataset
    5                Unknown White    1983-01-01    2016-10-10 2020_dataset
    6                Unknown White    1983-01-01    2016-10-10 2020_dataset

> Q13. Complete the following code to make a summary boxplot of Ab titer
> levels (MFI) for all antigens:

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](class18_files/figure-commonmark/unnamed-chunk-22-1.png)

> Q14. What antigens show differences in the level of IgG antibody
> titers recognizing them over time? Why these and not others? To help
> address this question you can modify your simple boxplot code above to
> facet by visit (i.e. a proxy for the time of sample collection) and
> limit the x-axis to 0-75 MFI units.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, color = infancy_vac) +
  geom_boxplot() + 
    xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class18_files/figure-commonmark/unnamed-chunk-23-1.png)

We can attempt to examine differences between wP and aP here by setting
color and/or facet values of the plot to include infancy_vac status (see
below). However these plots tend to be rather busy and thus hard to
interpret easily.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class18_files/figure-commonmark/unnamed-chunk-24-1.png)

Another version of this plot adding infancy_vac to the faceting:

``` r
igg |>
ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(infancy_vac, visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](class18_files/figure-commonmark/unnamed-chunk-25-1.png)

> Q15. Filter to pull out only two specific antigens for analysis and
> create a boxplot for each. You can chose any you like. Below I picked
> a “control” antigen (“OVA”, that is not in our vaccines) and a clear
> antigen of interest (“FIM2/3”, one of the key virulence factors
> produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("OVA", "FHA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(MFI_normalised, antigen, col=infancy_vac ) +
    geom_boxplot(show.legend = FALSE) +
    facet_wrap(vars(visit), nrow=2) +
  theme_bw()
```

![](class18_files/figure-commonmark/unnamed-chunk-26-1.png)

> Q16. What do you notice about these two antigens time courses? What
> other antigens follow this trend of FIM2/3 and why?

FHA seems to spike in MFI for different antigens than OVA. Those spikes
seem to correlate pretty well with spikes for FIM2/3 which indicates the
two are being activated by the same conditions.

> Q17. Do you see any clear difference in aP vs. wP responses?

There may be one but not that I can see with the naked eye, the data
seems pretty comparable based on my initial observations.

Lets finish this section by looking at the 2021 dataset IgG PT antigen
levels time-course:

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](class18_files/figure-commonmark/unnamed-chunk-27-1.png)

\##5. Obtaining CMI-PB RNASeq data

For RNA-Seq data the API query mechanism quickly hits the web browser
interface limit for file size. We will present alternative download
mechanisms for larger CMI-PB datasets in the next section. However, we
can still do “targeted” RNA-Seq querys via the web accessible API.

For example we can obtain RNA-Seq results for a specific ENSEMBLE gene
identifier or multiple identifiers combined with the & character:

For example use the following URL
https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7
The link above is for the key gene involved in expressing any IgG1
antibody, namely the IGHG1 gene. Let’s read available RNA-Seq data for
this gene into R and investigate the time course of it’s gene expression
values.

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

``` r
meta <- inner_join(specimen, subject)
```

    Joining with `by = join_by(subject_id)`

``` r
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

> Q18. Make a plot of the time course of gene expression for IGHG1 gene
> (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2)
```

![](class18_files/figure-commonmark/unnamed-chunk-30-1.png)

> Q19.: Change your last plot to use x axis of
> planned_day_relative_to_boost and filter to include only days less
> than 100. What do you notice about the expression of this gene
> (i.e. when is it at it’s maximum level)?

``` r
ggplot(ssrna) +
  aes(planned_day_relative_to_boost, tpm, group=subject_id) +
  geom_point() +
  geom_line(alpha=0.2) +
  xlim(-30, 100) 
```

    Warning: Removed 28 rows containing missing values or values outside the scale range
    (`geom_point()`).

    Warning: Removed 28 rows containing missing values or values outside the scale range
    (`geom_line()`).

![](class18_files/figure-commonmark/unnamed-chunk-31-1.png)

Seems to max out at around 10 days for most patients and then declines.

> Q20. Does this pattern in time match the trend of antibody titer data?
> If not, why not? What peaks first gene expression or antibody levels?

Seems like not perfectly, it seems like the antibody titers spike a few
days after the expression data does
