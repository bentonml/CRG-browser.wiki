# CoRGi User Documentation

CoRGi is a website for analyzing comparative regulatory genomics between the following species: 
*Macaca mulatta* (rhesus macaque), *Mus musculus* (house mouse), and *Homo sapiens* (human).  
It includes different pages for viewing and comparing genetic code.  
This website is not yet available for public viewing.

When you first open CoRGi, you should see our **Home** page.  
We have three other main pages: **Genome Browser**, **Genome Comparison**, and **Regulatory Comparison**.

---

## Genome Browser

The Genome Browser page allows you to view and compare aligned DNA sequences across the three species for selected genes:
**DRD4**, **ALDH1A3**, and **CHRNA6**.

### How to use:
1. Select a gene from the dropdown menu.  
2. View the aligned sequences displayed for all three species.  
3. Each nucleotide is color-coded:  
   - A (green)  
   - T (red)  
   - G (orange)  
   - C (blue)  
4. Conserved positions are highlighted in blue; divergent positions in pink.  
5. Hover over nucleotides to see position and conservation information.  
6. Click and drag on the zoom bar to focus on specific regions.  
7. Use navigation buttons to move through the sequence.

---

## Genome Comparison

The Genome Comparison page provides tools for comparing gene expression patterns and evolutionary divergence across species.

### How to use:
1. Select two species from the dropdown menus.  
2. View the comparative analysis between the selected species.

---

## Regulatory Comparison

The Regulatory Comparison page displays regulatory elements and conservation analysis for each gene.

### How to use:
1. Click a gene button (**DRD4**, **ALDH1A3**, or **CHRNA6**) to load regulatory element data.  
2. View regulatory elements displayed as colored shapes along the gene sequence for each species.  
3. Hover over shapes to see element details (type, position, etc.).  
4. Scroll down to view the conservation analysis table.  
5. The table shows PhastCons and PhyloP histograms for each gene.  
6. Histogram bars are colored by nucleotide:  
   - A (green)  
   - T (red)  
   - G (orange)  
   - C (blue)

---

## Data Websites

We collected our data from the following sources:

- [https://useast.ensembl.org/index.html](https://useast.ensembl.org/index.html)  
- [https://www.informatics.jax.org/](https://www.informatics.jax.org/)  
- [https://genome.ucsc.edu/](https://genome.ucsc.edu/)  
- [http://compgen.cshl.edu/phastweb](http://compgen.cshl.edu/phastweb)  
- [https://github.com/arq5x/bedtools2](https://github.com/arq5x/bedtools2)  
- [https://motifmap.ics.uci.edu/](https://motifmap.ics.uci.edu/)  
- [https://mgap.ohsu.edu/](https://mgap.ohsu.edu/)

Additional data was provided by our supervisor, *Dr. Mary Lauren Benton*.
