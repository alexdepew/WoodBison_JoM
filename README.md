# Time for a change? Contemporary genetic differentiation and structure in remnant and reintroduced populations of wood bison (_Bison bison athabascae_): Journal of Mammalogy manuscript
### 🦬 Repository for all datasets and code associated with population genetics analyses (genetic structure, admixture, and diversity) of all wild wood bison populations in Canada using a microsatellite dataset compiled between 1986 - 2025.
Authors: Alexander P. Depew, Gregory A. Wilson,  Christina M. McCosker, Christopher J. Lewis, Mark C. Ball, David W. Johns, Thomas S. Jung, Terry Armstrong, Naima Jutha, Christopher J. Kyle
#### Primary Contact: Alex Depew, email: adepew004@gmail.com

## Description of datafiles
`Bison_Genotypes_Raw(CORRECTED).csv` Microsatellite genotype data of wood and plains bison used in this study.\
<br>
`Cleaned_data_2026.07.16.csv` Filtered sample list for use in this study.\
<br>
`Final_dataset_2026.07.17.csv` Dataset of microsatellite genotypes following sample filtering and locus quality control.\
<br>
`Ball_2016_Samples.csv` List of samples used in the _Ball et al. 2016_ publication, used in this study to assign sample metadata to assist in binning sample collection years.

## R Quarto Scripts
#### See below flowchart for order of scripts
### Sample_Filtering.qmd
Isolate populations of interest from raw genotype data, filter low-quality samples, remove duplicate genotypes.
<br>
### Locus_QC.qmd
Quality control on data: remove loci with significant missing data, test for Hardy-Weinberg Equilibrium, Linkage Disequilibrium, Null alleles, Allelic Dropout
<br>
### Global_Population_Structure,qmd
Cluster based analyses (PCA, _STRUCTURE_) for all samples from predefined populations of wood bison.
<br>
### WBNP_Population_Structure.qmd
Cluster based analyses (PCA, _STRUCTURE_, DAPC) for samples from Wood Buffalo National Park metapopulation.
<br>
### Genetic_Diversity_Fst.qmd
Calculate genetic distance (WC 1984 F<sub>_ST_</sub>) and genetic diversity metrics (Heterozygosity, Allelic Richness) within _a priori_ defined populations, and genetic groups defined through clustering analyses.

### Sample_Size_Map.qmd
Plot shapefiles of wood bison populations with sample sizes per sampling cohort.
## External Programs used
`FreeNA` - Used to estimate null allele frequency and assess impact of null alleles on population differentiation.
<br>
`Microdrop` - Used to evaluate the potential for allelic dropout in the data.
<br>
`STRUCTURE` - Used for investigating genetic structure.
<br>

## R Code Flowchart
<img width="2202" height="3939" alt="Microsat (4)" src="https://github.com/user-attachments/assets/08f0772b-0d2b-4b34-a75a-335c64a37e31" />
