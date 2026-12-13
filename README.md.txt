# Structure-Based Discovery and Bioisosteric Optimization of Natural Product-Derived Compounds Targeting BRAF V600E

## 1. Project Overview

This project describes a structure-based computational drug discovery investigation aimed at identifying and optimising natural product-derived compounds against the BRAF V600E mutant kinase.

A natural product library containing more than 70,000 compounds was subjected to pharmacophore-guided virtual screening. The five leading natural-product candidates were subsequently evaluated using molecular docking and MM/GBSA calculations.

One candidate, designated Lead 1, was selected as the parent scaffold for further optimization using the BioReplace functionality in Schrödinger Maestro. Eighteen analogues were generated, and five prioritised analogues were evaluated using molecular docking and MM/GBSA. ADMET predictions were performed for the five original natural-product candidates and the five prioritised analogues.

Finally, DFT calculations were performed on the parent lead and two prioritised analogues to investigate changes in their electronic properties following bioisosteric modification.

**Target:** Human BRAF V600E mutant kinase  
**Protein structure:** PDB ID 7P3V  
**Crystallographic reference ligand:** 5I4  
**Crystallographic resolution:** 2.37 Å

## 2. Research Objectives

1. Screen a large natural product library for compounds with pharmacophoric features relevant to BRAF V600E.
2. Identify and evaluate the five leading natural-product candidates.
3. Select a parent lead for structure-based bioisosteric optimization.
4. Generate and evaluate analogues using Maestro BioReplace.
5. Compare the predicted binding characteristics of the parent compound and prioritized analogues.
6. Evaluate the predicted ADMET properties of the five original candidates and five prioritised analogues.
7. Investigate the electronic properties of the parent lead and best two prioritised analogues using DFT calculations.

## 3. Computational Workflow

The computational investigation followed this sequence:

1. Natural product library screening using a seven-feature pharmacophore.
2. Selection of compounds satisfying at least four pharmacophore features.
3. LigPrep preparation of the selected compounds.
4. Glide HTVS, SP and XP molecular docking.
5. Selection and documentation of the five leading natural-product candidates.
6. MM/GBSA binding-energy estimation.
7. Selection of Lead 1 as the parent scaffold.
8. Bioisosteric optimisation using Maestro BioReplace.
9. LigPrep preparation and docking evaluation of generated analogues.
10. MM/GBSA evaluation of prioritised analogues.
11. ADMETlab 3.0 prediction for the five original candidates and five prioritised analogues.
12. Spartan 14 DFT calculations on Lead 1, Analogue 8 and Analogue 13.

## 4. Pharmacophore-Guided Virtual Screening

A natural product library containing 70,000 compounds was screened against a seven-feature pharmacophore hypothesis.

Compounds satisfying at least four of the seven pharmacophore features were retained for further investigation.

### Screening summary

| Parameter | Result |
|---|---:|
| Initial natural product library | 70,000 |
| Pharmacophore features | 7 |
| Minimum features required | 4 |
| Compounds passing pharmacophore screening | 97 |
| LigPrep-generated structures | 244 |

The 97 selected compounds were subjected to LigPrep preparation, producing 244 prepared structures for subsequent molecular docking.

## 5. Molecular Docking of the Five Leading Natural Products

Molecular docking was performed against the prepared BRAF V600E receptor using Glide HTVS, SP and XP protocols.

The five leading natural-product candidates were selected for further evaluation.

### 5.1 Docking and MM/GBSA results

| Compound | Glide XP score (kcal/mol) | MM/GBSA ΔG (kcal/mol) |
|---|---:|---:|
| Lead 1 | −9.133 | −66.73 |
| Lead 2 | −9.095 | −56.59 |
| Lead 3 | −8.979 | −67.72 |
| Lead 4 | −8.845 | −48.10 |
| Lead 5 | −8.826 | −33.74 |
| Crystallographic ligand 5I4 | −13.210 | −95.04 |

Lead 1 produced the most favourable Glide XP docking score among the five natural-product candidates and was selected as the parent scaffold for subsequent bioisosteric optimisation.

Lead 3, however, produced a slightly more favourable MM/GBSA estimate than Lead 1. Thus, Lead 1's selection was based on its docking ranking rather than superiority across every computational endpoint.

The crystallographic ligand 5I4 produced more favourable docking and MM/GBSA values than the five natural-product candidates.

### 5.2 Docking validation

The crystallographic ligand 5I4 was redocked into the prepared BRAF V600E receptor to evaluate the ability of the docking protocol to reproduce its experimental binding pose.

**Redocking RMSD: 0.9746 Å**

This supports successful reproduction of the reference binding pose under the applied preparation and docking conditions. It does not establish the experimental binding affinity or inhibitory activity of the screened compounds.

## 6. Selection of Parent Lead and Bioisosteric Optimization

Lead 1 was selected as the parent compound for further medicinal chemistry optimization.

Its chemical structure was subjected to bioisosteric replacement using Maestro BioReplace, generating 18 structural analogues.

The generated analogues were subsequently prepared using LigPrep and evaluated through molecular docking.

Five prioritised analogues were selected for further comparison:

- Analogue 8
- Analogue 13
- Analogue 10
- Analogue 14
- Analogue 2

### 6.1 Medicinal Chemistry and Structural Modification

The parent lead contains two substituted aromatic phenyl rings connected by a conjugated dienone-containing linker. Its structure incorporates hydroxy and methoxy substituents that contribute to its hydrogen-bonding potential and electronic characteristics.

Bioisosteric optimisation introduced alternative aromatic and heteroaromatic ring systems while modifying the molecular distribution of heteroatoms and the arrangement of the linker.

The prioritised analogues illustrate several structural modification strategies.

**Analogue 8 — Nitrogen-containing heteroaromatic replacement**

Analogue 8 introduces a nitrogen-containing heteroaromatic ring containing hydroxy and methoxy substituents. This replaces one of the parent scaffold's substituted phenyl ring systems with a more heteroatom-rich aromatic unit.

The introduction of ring nitrogen atoms changes the electronic distribution and potential hydrogen-bond acceptor characteristics of the scaffold.

**Analogue 13 — Thiophene-based replacement**

Analogue 13 introduces a sulfur-containing five-membered heteroaromatic ring (thiophene) bearing hydroxy and methoxy substituents.

This modification changes the aromatic ring size and heteroatom composition while retaining a substituted aromatic framework and the conjugated linker system.

**Analogue 10 — Nitrogen-containing carbonyl heterocycle**

Analogue 10 introduces a nitrogen-containing carbonyl heterocycle with an NH group and methoxy substitution.

This modification introduces additional hydrogen-bonding functionality and changes the electronic characteristics of the aromatic region.

**Analogue 14 — Substituted thiophene replacement**

Analogue 14 incorporates a hydroxy- and methoxy-substituted thiophene ring. The replacement changes the parent aromatic ring system and modifies the conjugated scaffold.

**Analogue 2 — Methoxy-substituted nitrogen heterocycle**

Analogue 2 introduces a nitrogen-containing carbonyl heterocycle with methoxy substitution, providing a different heteroaromatic arrangement from the original parent scaffold.

### 6.2 Structure–Activity Relationship Considerations

The structural modifications provide a basis for examining the relationship between heteroaromatic ring identity, molecular electronic properties and predicted binding characteristics.

The principal medicinal chemistry considerations include:

- **Heteroatom incorporation:** Introducing nitrogen or sulfur into the aromatic framework changes the electronic distribution and potential intermolecular interaction sites.
- **Hydrogen-bonding characteristics:** Hydroxy, methoxy, ring nitrogen and carbonyl-containing groups influence the potential hydrogen-bond donor and acceptor characteristics of the analogues.
- **Aromatic ring replacement:** Replacing a six-membered phenyl ring with a five-membered thiophene or a nitrogen-containing heterocycle changes ring size, geometry and electronic distribution.
- **Linker arrangement:** Changes in the orientation and attachment of the linker can influence molecular conformation and the spatial presentation of functional groups.
- **Predicted binding behaviour:** Differences in XP docking and MM/GBSA estimates provide computational evidence for evaluating how these structural modifications may influence predicted receptor interactions.

These are computational structure–property and structure–binding observations. They should not be described as experimentally established structure–activity relationships because biological activity measurements were not performed.

## 7. Docking Evaluation of Prioritised Analogues

The parent lead and five prioritised analogues were compared using Glide XP docking and MM/GBSA calculations.

### 7.1 Glide XP docking results

| Compound | Glide XP score (kcal/mol) |
|---|---:|
| Parent lead | −9.133 |
| Analogue 8 | −10.437 |
| Analogue 13 | −10.166 |
| Analogue 10 | −10.160 |
| Analogue 14 | −10.118 |
| Analogue 2 | −9.866 |
| Crystallographic ligand 5I4 | −13.210 |

All five prioritised analogues produced more favourable XP docking scores than the parent lead.

Analogue 8 produced the most favourable XP score among the generated analogues.

### 7.2 MM/GBSA results

| Compound | MM/GBSA ΔG (kcal/mol) |
|---|---:|
| Parent lead | −66.73 |
| Analogue 8 | −69.10 |
| Analogue 13 | −71.89 |
| Analogue 10 | −59.02 |
| Analogue 14 | −67.57 |
| Analogue 2 | −70.07 |
| Crystallographic ligand 5I4 | −95.04 |

Analogue 13 produced the most favourable MM/GBSA estimate among the generated analogues, followed by Analogue 2 and Analogue 8.

The results indicate that the two leading analogues demonstrate different computational strengths: Analogue 8 in Glide XP docking and Analogue 13 in MM/GBSA estimation.

These scores are computational estimates and do not constitute experimentally measured binding affinities.

## 8. ADMET Prediction

ADMET prediction was performed using ADMETlab 3.0.

The evaluation covered:

- The five original natural-product candidates (Leads 1–5).
- The five prioritized bioisosteric analogues (Analogues 8, 13, 10, 14 and 2).

One LigPrep-generated structure per compound was submitted for prediction.

The assessment was used to investigate predicted physicochemical, pharmacokinetic and toxicity-related characteristics and to compare the original natural-product candidates with their prioritised analogues.

The original ADMETlab output is provided in:

`05_ADMET/`

All reported properties represent in silico predictions and require experimental validation.

## 9. Density Functional Theory Calculations

DFT calculations were performed using Spartan 14 for three compounds:

1. Parent lead (Lead 1).
2. Analogue 8.
3. Analogue 13.

The calculations included geometry optimization and evaluation of electronic properties.

The following parameters were recorded:

- Total electronic energy.
- Aqueous-phase energy.
- Solvation energy.
- Dipole moment.
- HOMO energy.
- LUMO energy.
- HOMO–LUMO energy gap.
- Estimated ionisation energy.
- Estimated electron affinity.
- Electronegativity.
- Chemical potential.
- Chemical hardness.
- Chemical softness.
- Electrophilicity index.

### 9.1 DFT Results

| Descriptor | Parent lead | Analogue 8 | Analogue 13 |
|---|---:|---:|---:|
| Total energy (Hartree) | −1189.54509 | −1221.63597 | −1510.28309 |
| Aqueous energy (Hartree) | −1189.55722 | −1221.65420 | −1510.30447 |
| Solvation energy (kJ/mol) | −34.48 | −42.87 | −56.14 |
| Dipole moment (Debye) | 1.21 | 3.07 | 6.47 |
| HOMO (eV) | −5.49 | −5.51 | −5.03 |
| LUMO (eV) | −2.02 | −2.01 | −2.00 |
| HOMO–LUMO gap (eV) | 3.47 | 3.50 | 3.03 |
| Estimated ionization energy (eV) | 5.490 | 5.510 | 5.030 |
| Estimated electron affinity (eV) | 2.020 | 2.010 | 2.000 |
| Electronegativity (eV) | 3.755 | 3.760 | 3.515 |
| Chemical potential (eV) | −3.755 | −3.760 | −3.515 |
| Chemical hardness (eV) | 1.735 | 1.750 | 1.515 |
| Chemical softness (eV⁻¹) | 0.576 | 0.571 | 0.660 |
| Electrophilicity index (eV) | 4.063 | 4.039 | 4.078 |

### 9.2 Global Reactivity Descriptor Calculations

The global reactivity descriptors were estimated from the HOMO and LUMO energies using Koopmans-based approximations:

- Ionisation energy: IE ≈ −E(HOMO)
- Electron affinity: EA ≈ −E(LUMO)
- Electronegativity: χ = (IE + EA)/2
- Chemical potential: μ = −χ
- Chemical hardness: η = (IE − EA)/2
- Chemical softness: S = 1/η
- Electrophilicity index: ω = χ²/(2η)

These values are approximate orbital-energy-derived descriptors and are not independent ΔSCF calculations.

### 9.3 Interpretation of DFT Results

Analogue 13 exhibited the smallest HOMO–LUMO gap (3.03 eV), the highest dipole moment (6.47 Debye) and the highest calculated chemical softness (0.660 eV⁻¹).

Analogue 8 exhibited the highest chemical hardness (1.750 eV) and a HOMO–LUMO gap of 3.50 eV.

These differences indicate that bioisosteric modification altered the predicted electronic characteristics of the parent scaffold.

The HOMO–LUMO gap should not be used independently to infer binding affinity, biological activity or overall drug-likeness.

Absolute total electronic energies should also not be used to rank the stability of molecules with different molecular compositions.

### 9.4 HOMO, LUMO and MEP Visualisations

HOMO, LUMO and molecular electrostatic potential (MEP) visualisations were generated for the parent lead, Analogue 8 and Analogue 13.

The images are compiled in a Microsoft Word document:

`07_Figures/BRAF_DFT_Orbital_and_MEP_Visualizations.docx`

## 10. Limitations and Future Directions

This study is a computational investigation and has not established experimental BRAF V600E inhibitory activity.

The major limitations include:

1. Molecular docking and MM/GBSA calculations provide computational estimates rather than experimental binding affinities.
2. ADMETlab predictions require experimental pharmacokinetic and toxicity validation.
3. DFT-derived global reactivity descriptors are approximate orbital-energy-based estimates.
4. Molecular dynamics simulations were not performed because of computational resource limitations.
5. Experimental kinase inhibition assays are required to establish whether the prioritized compounds inhibit BRAF V600E.

Future work may include molecular dynamics simulations, experimental kinase inhibition assays, further medicinal chemistry optimisation and experimental validation of predicted ADMET characteristics.

## 11. Repository Structure

```text
BRAF_V600E_Bioisosteric_Optimization/
│
├── 01_Pharmacophore/
├── 02_Docking/
├── 03_MMGBSA/
├── 04_Bioisosteric_Optimization/
├── 05_ADMET/
├── 06_DFT/
├── 07_Figures/
│   └── BRAF_DFT_Orbital_and_MEP_Visualizations.docx
│
└── README.md
```

## 12. Software and Computational Tools

- Schrödinger Maestro
- Glide HTVS, SP and XP
- LigPrep
- BioReplace
- Prime MM/GBSA
- ADMETlab 3.0
- Spartan 14

## 13. Conclusion

This study integrated pharmacophore-guided virtual screening, molecular docking, MM/GBSA estimation, bioisosteric optimisation, ADMET prediction and DFT calculations to investigate natural product-derived compounds targeting BRAF V600E.

Five leading natural-product candidates were identified and evaluated. Lead 1 was selected as the parent scaffold for bioisosteric optimisation, resulting in 18 generated analogues and the prioritisation of five candidates for further computational evaluation.

Among the prioritised analogues, Analogue 8 demonstrated the most favourable Glide XP docking score, whereas Analogue 13 produced the most favourable MM/GBSA estimate.

DFT calculations on the parent lead, Analogue 8 and Analogue 13 revealed differences in their predicted electronic properties following structural modification.

The findings provide a computational foundation for further investigation of the selected compounds. Experimental studies are necessary to establish their actual inhibitory activity, binding affinity and pharmacological potential.

**Research status:** Computational investigation completed. Molecular dynamics simulations and experimental validation remain future work.