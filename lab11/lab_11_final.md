# lab11
Shahar Schwartz

## Background

We ran AlphaFold2 from
[colabfold](https://colab.research.google.com/github/sokrypton/ColabFold/blob/main/AlphaFold2.ipynb#scrollTo=mbaIO9pWjaN0)

1.  Read all model AF2 files
2.  Calculate RMSD between all models
3.  Calculate RMSF between all residues of all models
4.  Examine AF2 scores pLDDT and PAE
5.  Calculate residue conservation scores for all residues

## HIV-Pr Monomer

We get a zip archive fild from colabfold that I have moved and unziped
in my project directory

### 1. Read all AF2 models

``` r
model_dir <- "HIVPr_monomer_94b5b/"
```

``` r
pdb_files <- list.files(model_dir, pattern=".pdb", full.names=T)
pdb_files
```

    [1] "HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
library(bio3d)
pdbs <- pdbaln(pdb_files, fit=T, exefile="msa")
```

    Reading PDB files:
    HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIVPr_monomer_94b5b/HIVPr_monomer_94b5b_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

### 2. RMSD

``` r
rd <- rmsd(pdbs)
```

    Warning in rmsd(pdbs): No indices provided, using the 99 non NA positions

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)

pheatmap(rd)
```

![](lab_11_final_files/figure-commonmark/unnamed-chunk-5-1.png)

### 3. RMSF per residue

``` r
rf <- rmsf(pdbs$xyz)
plot(rf, type="h")
```

![](lab_11_final_files/figure-commonmark/unnamed-chunk-6-1.png)

``` r
plot(pdbs$b[1,], typ="l")
points(pdbs$b[2,],typ="l",col="red")
points(pdbs$b[3,],typ="l",col="blue")
points(pdbs$b[4,],typ="l",col="purple")
points(pdbs$b[5,],typ="l",col="darkgreen")
```

![](lab_11_final_files/figure-commonmark/unnamed-chunk-7-1.png)

## 4. Score residue conservation

``` r
aln_file <- list.files(model_dir,pattern=".a3m", full.names=T)

aln <- read.fasta(aln_file, to.upper = T)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
s <- conserv(aln)
```

``` r
plot(s, typ="h")
```

![](lab_11_final_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
consensus(aln, cutoff = 0.9)$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
# library(bio3dview)
# 
# view.pdbs(pdbs)
```
