# One Health Antimicrobial Resistance (AMR) Tracking in *Salmonella enterica*

## Project Objective
Antimicrobial resistance (AMR) in *Salmonella enterica* is a major **One Health** challenge, as resistant strains and mobile resistance genes circulate across food-producing animals, the environment, and human clinical populations. 

This project analyzes **12,533 *Salmonella enterica* isolates** from the NCBI Pathogen Detection Isolates Browser to:
1. Standardize raw isolation metadata into four One Health sectors (**Human**, **Poultry**, **Livestock**, and **Environment/Water**).
2. Quantify and compare the prevalence of top **acquired** AMR genes and point mutations across sectors.
3. Test for statistically significant sector-level differences using Pearson's Chi-Square test.
4. Map **AMR gene co-occurrence networks** to identify multi-drug resistance (MDR) gene clusters.

---

## Dataset & Preprocessing
* **Source:** [NCBI Pathogen Detection Isolates Browser](https://www.ncbi.nlm.nih.gov/pathogens/isolates/) (*Salmonella enterica*, 1-month window: Nov–Dec 2026, filtered for high-confidence `COMPLETE` and `POINT` AMR genotypes).
* **Sample Size:** 12,533 total isolates; **12,162 isolates** retained after mapping into the four core One Health groups:
  * **Human:** 11,072 isolates
  * **Poultry:** 536 isolates
  * **Livestock (Cattle/Swine):** 312 isolates
  * **Environment/Water:** 242 isolates
* **Filtering Intrinsic Genes:** Because the chromosomal efflux pump genes `mdsA` and `mdsB` are intrinsic to *Salmonella enterica* (>99% prevalence), they were excluded from the prevalence, statistical, and network analyses to focus strictly on **acquired** resistance determinants.

---

## Key Findings

### 1. Acquired AMR Gene Prevalence Across One Health Sectors
![AMR Gene Prevalence Heatmap](figures/amr_prevalence_heatmap.png)

* **Poultry isolates carry distinct, high-prevalence resistance profiles:** Tetracycline (`tet(A)`: 43.1%), fluoroquinolone point mutation (`gyrA_D87Y`: 35.1%), aminoglycoside (`aadA1`: 31.9%), and sulfonamide (`sul1`: 31.7%) resistance are markedly elevated in poultry compared to other sectors.
* **Human clinical isolates show a dominant sulfonamide/aminoglycoside/beta-lactam signature:** Led by `sul2` (30.5%), `aph(6)-Id` (29.9%), `aph(3'')-Ib` (29.7%), `tet(B)` (25.6%), and `blaTEM-1` (23.8%).
* **Cross-sector overlap:** Core resistance genes such as `sul2`, `aph(6)-Id`, `aph(3'')-Ib`, and `tet(A)` appear across all four sectors—including surface water and livestock—highlighting shared environmental and food-chain reservoirs.

### 2. Statistical Association (Chi-Square Test)
All 15 top acquired AMR genes showed highly significant associations with One Health sector ($p < 0.001$). The strongest sector-specific differentiators were:
* **`aadA1`** ($\chi^2 = 402.15, p = 7.56 \times 10^{-87}$)
* **`sul1`** ($\chi^2 = 376.08, p = 3.36 \times 10^{-81}$)
* **`gyrA_D87Y`** ($\chi^2 = 345.78, p = 1.22 \times 10^{-74}$)
* **`tet(A)`** ($\chi^2 = 322.97, p = 1.06 \times 10^{-69}$)
* **`blaTEM-1`** ($\chi^2 = 194.33, p = 7.08 \times 10^{-42}$)

### 3. AMR Gene Co-occurrence Network
![AMR Gene Co-occurrence Network](figures/amr_cooccurrence_network.png)

* The co-occurrence network (linking genes appearing together in $\ge 5\%$ of isolates) reveals a tightly connected **Multi-Drug Resistance (MDR) backbone** linking `sul2`, `aph(6)-Id`, `aph(3'')-Ib`, `tet(B)`, and `blaTEM-1`.
* This cluster reflects well-documented mobile genetic elements (such as IncHI2 and IncA/C plasmids) capable of transferring multi-drug resistance simultaneously across hosts.

---

## Repository Structure
```text
salmonella-one-health-amr/
├── data/
│   └── isolates.tsv              # NCBI Pathogen Detection metadata table
├── notebooks/
│   └── 01_amr_analysis.ipynb     # Full cleaning, statistical analysis, and visualization notebook
├── figures/
│   ├── amr_prevalence_heatmap.png
│   └── amr_cooccurrence_network.png
├── requirements.txt              # Python dependencies
└── README.md
```

---

## How to Run Locally
```bash
git clone [https://github.com/UsoroEmmanuel/salmonella-one-health-amr.git](https://github.com/UsoroEmmanuel/salmonella-one-health-amr.git)
cd salmonella-one-health-amr
pip install -r requirements.txt
jupyter notebook notebooks/01_amr_analysis.ipynb
```

---

## Limitations & Future Work
* **Sampling Bias:** Public NCBI submissions are heavily skewed toward human clinical surveillance from high-income regions (11,072 human vs. 1,090 non-human isolates in this window).
* **Genotype vs. Phenotype:** Presence of an AMR gene does not always guarantee phenotypic resistance; future work will integrate AST (Antimicrobial Susceptibility Testing) phenotypes where available.
* **Next Steps:** Incorporate geographic mapping (`Location`) and SNP cluster phylogenetics (`SNP cluster`) to trace specific transmission events between poultry, livestock, and human cases.