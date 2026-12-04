# class 9
Shahar Schwartz

\##Background

The [PDB database](http://www.rcsb.org/) is the main repository of
biomolecular data:

We can scrape the PDB statistics data from
https://www.rcsb.org/statistics/summary with the **datapasta** package

``` r
pdb
```

               Molecular.Type X-ray.▼    EM   NMR Integrative Multiple.methods
    1          Protein (only)  184948 25926 12907         365              232
    2 Protein/Oligosaccharide   10729  4048    34           8               11
    3              Protein/NA    9345  7539   288          27                8
    4     Nucleic acid (only)    3222   347  1599           3               15
    5                   Other     178    27    35           4                0
    6  Oligosaccharide (only)      11     1     6           0                1
    7                   Total  208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy.

``` r
#pdb[7,3] = total EM structures
#pdb[7,2] = total X-ray structures
#pdb[7,9] = total structures

round(100 * pdb[7,2] / pdb[7,9], 2)
```

    [1] 79.56

``` r
round(100 * pdb[7,3] / pdb[7,9], 2)
```

    [1] 14.46

``` r
round(100 * (pdb[7,2] + pdb[7,3]) / pdb[7,9], 2)
```

    [1] 94.02

percentage of total structures is roughly 94%

> Q2: What proportion of structures in the PDB are protein?

``` r
#pdb[1,9] = protein only
#pdb[7,9] = total structures

round(pdb[1,9]/pdb[7,9], 2)
```

    [1] 0.86

Protein proportion roughly equals 0.86

> Q3: What percent of all known protein sequences have a known protein
> structure?

``` r
round(100 * 224496/149430635, 2)
```

    [1] 0.15

0.15% have a known structure

## Mol-star viewer

An image form Mol-star of HIV-protease (or HIV-PR)

![HIV-PR is a homo-dimer with two chains](1HSG.png)

![Surface display showing active site cavity](1HSG_SDSASC.png)

> Q4: Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure?

Becuase hydrogen atoms are too small to be visualized with x-ray
crystalography, so we just see the oxygens

> Q5: There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have

Residue number = 308

> Q6: Generate and save a figure clearly showing the two distinct chains
> of HIV-protease along with the ligand. You might also consider showing
> the catalytic residues ASP 25 in each chain and the critical water (we
> recommend “Ball & Stick” for these side-chains). Add this figure to
> your Quarto document.

See above

> Discussion Topic: Can you think of a way in which indinavir, or even
> larger ligands and substrates, could enter the binding site?

\##Reading structural data in R

We can use the **bio3d package** to work with structural data in R:

``` r
library("bio3d")

hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
head(hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
pdb
```

               Molecular.Type X-ray.▼    EM   NMR Integrative Multiple.methods
    1          Protein (only)  184948 25926 12907         365              232
    2 Protein/Oligosaccharide   10729  4048    34           8               11
    3              Protein/NA    9345  7539   288          27                8
    4     Nucleic acid (only)    3222   347  1599           3               15
    5                   Other     178    27    35           4                0
    6  Oligosaccharide (only)      11     1     6           0                1
    7                   Total  208433 37888 14869         407              267
      Neutron Other  Total
    1      86    32 224496
    2       1     0  14831
    3       0     0  17207
    4       3     1   5190
    5       0     0    244
    6       0     4     23
    7      90    37 261991

> Q7: How many amino acid residues are there in this pdb object?

198 amino acid residues

> Q8: Name one of the two non-protein residues?

HOH/MK1

> Q9: How many protein chains are in this structure?

2

``` r
#library("bio3dview")

#asp <- atom.select(hiv, reson=25)

#view.pdb(hiv, highlight - asp, highlight.style = "spacefill")

#unfortunately this part of the code is difficult for me to run due to expired github tokens
```

> Q10. Which of the packages above is found only on BioConductor and not
> CRAN?

msa

> Q11. Which of the above packages is not found on BioConductor or
> CRAN?:

bio3dview

> Q12. True or False? Functions from the pak package can be used to
> install packages from GitHub and BitBucket?

TRUE

## Predict protein dynamics

Let’s predict the internal dynamics and flexibility of ADK

``` r
library("bio3d")


adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
adk
```

     Call:  read.pdb(file = "6s36")

       Total Models#: 1
         Total Atoms#: 1898,  XYZs#: 5694  Chains#: 1  (values: A)

         Protein Atoms#: 1654  (residues/Calpha atoms#: 214)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 244  (residues: 244)
         Non-protein/nucleic resid values: [ CL (3), HOH (238), MG (2), NA (1) ]

       Protein sequence:
          MRIILLGAPGAGKGTQAQFIMEKYGIPQISTGDMLRAAVKSGSELGKQAKDIMDAGKLVT
          DELVIALVKERIAQEDCRNGFLLDGFPRTIPQADAMKEAGINVDYVLEFDVPDELIVDKI
          VGRRVHAPSGRVYHVKFNPPKVEGKDDVTGEELTTRKDDQEETVRKRLVEYHQMTAPLIG
          YYSKEAEAGNTKYAKVDGTKPVAEVRADLEKILG

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.06 seconds.
     Diagonalizing Hessian...   Done in 0.64 seconds.

``` r
plot(m)
```

![](class9_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
#view.nma(m)

#can't run this because of the github package issue
```

``` r
mktrj(m, file="adk_dynamics.pdb")
```
