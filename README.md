# Motif Objects in Biopython

This project demonstrates how to **create, analyze, and interpret sequence motifs** using the `Bio.motifs` module in Biopython. A **sequence motif** is a recurring pattern in DNA, RNA, or protein sequences that often has a biological function, such as a transcription factor binding site.

---

## 📌 Project Overview

The project covers:

1. Creating motifs from DNA sequence instances.  
2. Exploring motif properties such as instances, counts, consensus, anticonsensus, and degenerate consensus.  
3. Demonstrating Biopython’s built-in functionalities for motif analysis.  

---

## ⚙️ Requirements

Install the required library before running the notebook:

```bash
pip install biopython
```

---

## 🧬 Code Explanation

### 1. Importing Required Modules
```python
from Bio import motifs
from Bio.Seq import Seq
```
- `Bio.motifs` provides tools for motif analysis.  
- `Seq` is used to represent DNA sequences.

---

### 2. Creating DNA Motif Instances
```python
instances=[
    Seq("TACAAAATGATGATGTAGTAGTA"),
    Seq("TACGCAGATTAGTAGTAGTAGTA"),
    Seq("TACACATAGTATCGTGCTAGTCA"),
    Seq("TACCCATATAGCTAGCTGATCGA"),
    Seq("AACCCAGTAATGATGTATATAGT"),
    Seq("AATGCATGATTTAGATGATATGT"),
    Seq("AATGCAGAGTCTACTGTACTACG")
]
```
- A list of DNA sequences is created.  
- These sequences share similarities that will define the motif.  

---

### 3. Creating the Motif
```python
m = motifs.create(instances)
print(m)
```
- `motifs.create()` generates a motif object from the given sequences.  
- Printing `m` shows the aligned instances used to define the motif.  

---

### 4. Accessing Instances
```python
m.instances
```
- Retrieves the individual sequences that form the motif.  
- Note: The `instances` attribute is **deprecated**; Biopython suggests using `m.alignment.sequences`.  

---

### 5. Generating Position Count Matrix
```python
print(m.counts)
```
- Displays how many times each nucleotide (`A`, `C`, `G`, `T`) appears at each position in the motif.  
- For example, at column 0: `A=3, C=0, G=0, T=4`.  

```python
m.counts['A']
```
- Retrieves counts of nucleotide **A** across all positions.  

```python
m.counts[:,3]
```
- Retrieves counts for all nucleotides at position 3.  

---

### 6. Consensus Sequence
```python
m.consensus
```
- Provides the **most common nucleotide** at each position in the motif.  
- Represents the "average" or dominant sequence pattern.  

---

### 7. Anticonsensus Sequence
```python
m.anticonsensus
```
- Provides the **least common nucleotide** at each position.  
- Represents the sequence least likely to occur in the motif.  

---

### 8. Degenerate Consensus Sequence
```python
m.degenerate_consensus
```
- Represents motif positions using **IUPAC ambiguity codes**, indicating multiple possible nucleotides.  
- Example: `W` means either `A` or `T`.  
- Useful for describing motifs with variable but biologically significant positions.  

---

## 📊 Example Output

### Counts Matrix
```
A: 3.00 7.00 0.00 2.00 1.00 ...
C: 0.00 0.00 5.00 2.00 6.00 ...
G: 0.00 0.00 0.00 3.00 0.00 ...
T: 4.00 0.00 2.00 0.00 0.00 ...
```

### Consensus Sequences
```
Consensus: TACGCAGAGTTGAAGTAGAAAGA
Anticonsensus: CCATGCCCCCCAGCCACCGCCAC
Degenerate consensus: WACVCAKWDWNKWNKKNDWWNBW
```

---

## 🔬 Working Principle

- **Motifs** represent conserved regions in biological sequences.  
- **Counts matrix** shows nucleotide frequency at each position.  
- **Consensus** highlights the most likely pattern.  
- **Anticonsensus** highlights the least likely pattern.  
- **Degenerate consensus** accounts for variability using IUPAC nucleotide codes.  

These principles are fundamental in **bioinformatics**, especially in studying transcription factor binding sites, promoter regions, and conserved domains.  

---

## 📂 File Structure

```
.
├── Motif_Biopython.ipynb   # Jupyter notebook with motif analysis
└── README.md               # Project documentation
```

---

## ✍️ Author

- Developed as a **Biopython practice project** for understanding **sequence motif analysis**.
