# CoRGi User Documentation

## Welcome to CoRGi (Comparative Regulatory Genomics)

CoRGi is a web-based platform for analyzing and comparing regulatory genomics across three species: **Homo sapiens** (human), **Mus musculus** (house mouse), and **Macaca mulatta** (rhesus macaque). This tool enables researchers to explore regulatory elements, transcription factor binding sites (TFBS), genetic variants, and conservation patterns across species.

**Note:** This website is not yet available for public viewing.

---

## Table of Contents

1. [Getting Started](#getting-started)
2. [Gene Browser](#gene-browser)
3. [Gene Comparison](#gene-comparison)
4. [Understanding the Data](#understanding-the-data)
5. [Tips and Best Practices](#tips-and-best-practices)
6. [Troubleshooting](#troubleshooting)

---

## Getting Started

### Navigation

CoRGi has three main pages accessible from the navigation bar at the top:

- **Home** - Overview and quick-start guide
- **Gene Browser** - Interactive genomic browser for detailed exploration
- **Gene Comparison** - Conservation analysis and comparative data

### Available Genes

CoRGi currently supports analysis of three genes:
- **DRD4** (Dopamine Receptor D4)
- **CHRNA6** (Cholinergic Receptor Nicotinic Alpha 6 Subunit)
- **ALDH1A3** (Aldehyde Dehydrogenase 1 Family Member A3)

---

## Gene Browser

The Gene Browser is an interactive tool for exploring regulatory elements and sequences across species with multiple layers of genomic annotation.

### Step 1: Select a Gene

When you first open the Gene Browser, select one of the three available genes from the dropdown menu. The browser will load the genomic sequence and all associated regulatory elements for that gene across all three species.

### Step 2: Configure Filters

At the top of the browser, you'll find a **collapsible filter bar** that controls which elements are displayed. This bar can be expanded or collapsed using the pull tab to maximize viewing space.

#### Filter Categories:

**Regulatory Elements**
- Toggle **Enhancers** on/off
- Toggle **Promoters** on/off

**TFBS (Transcription Factor Binding Sites)**
- Select individual TFBS from the list
- Use **"Select All"** to quickly enable all TFBS
- Deselect specific sites you don't need

**Variants**
- Choose which genetic variant categories to display
- Use **"Select All"** to enable all variant types
- Filter to specific variant categories as needed

**Applying Filter Changes**
- After making your selections, click the **"Update View"** button at the bottom of the filter bar
- The browser will refresh to show only your selected elements
- The filter bar can be collapsed to save screen space while browsing

### Step 3: Explore the Browser Interface

#### Main Visualization Area

The browser displays aligned genomic sequences for all three species (Human, Mouse, Macaque) simultaneously, allowing direct visual comparison.

**Key Visual Features:**

- **Color-Coded Elements** - Each element type has a distinct color:
  - Enhancers: Red
  - Promoters: Blue
  - TFBS: Various colors (see legend)
  - Variants: Gray
  - Nucleotides: Green (A), Red (T), Orange (G), Blue (C)
  - Conservation: Blue highlighting (conserved), Pink highlighting (divergent)

- **Legend** - A color legend appears on the page showing what each color represents

#### Variant Sidebar

On the left side of the browser, there's a **variant sidebar** that provides quick navigation to specific variants.

**How to Use:**
- **Hover** over the sidebar to expand it and view all variant locations
- Variants are organized by:
  - Species (Human, Mouse, Macaque)
  - Variant type
- **Click** on any variant in the sidebar to automatically zoom to that location in the browser
- The sidebar can be collapsed by moving your mouse away

#### Zoom and Navigation Controls

**Zoom to Specific Region:**
1. Enter **minimum** and **maximum** genomic coordinates in the input fields
2. Click the zoom button to focus on that region
3. The view updates across all three species simultaneously

**Reset View:**
- Click the **"Reset to Gene"** button to return to the full gene view
- This is useful after zooming in to multiple regions

**Interactive Elements:**
- **Click** on any regulatory element (enhancer, promoter, TFBS) in the visualization
- The browser automatically zooms to that element at 100bp resolution
- This provides a detailed view of the element and surrounding sequence

#### Nucleotide View

CoRGi provides different levels of detail based on your zoom level:

- **Wide View (>1000bp):** Shows element positions without individual nucleotides
- **Bar View (≤1000bp):** Displays nucleotides as colored vertical bars
- **Letter View (≤100bp):** Shows individual nucleotide letters (A, T, G, C) in color

This progressive detail helps you analyze both large-scale patterns and specific sequence details.

#### Conservation Highlighting

When viewing aligned sequences, CoRGi highlights conservation patterns:

- **Blue highlighting:** Indicates conserved positions across all three species
- **Pink highlighting:** Indicates divergent positions where species differ
- **Hover over nucleotides:** View position and conservation information for specific bases

This visual highlighting helps quickly identify regions under selective pressure versus those showing species-specific variation.

---

## Gene Comparison

The Gene Comparison page provides evolutionary conservation analysis using two complementary scoring methods.

### Step 1: Access Conservation Data

Navigate to the **Gene Comparison** page from the top navigation bar.

**Available Resources:**
- **Visual Histograms** - View distribution plots of conservation scores (Phastweb produced) for each gene
- **Download Options** - Export scores for any histogram to the right of each gene presented

### Step 2: Understanding Conservation Scores

CoRGi provides two types of conservation scores, each offering different insights into evolutionary patterns:

#### PhastCons Scores

**What it measures:** The probability that a nucleotide is conserved relative to the 100 way vertebrate analysis by phastweb's phylogenetic tree

**Interpretation:**
- Scores range from 0 to 1
- **High scores (close to 1):** Indicate the nucleotide is likely under selective pressure and functionally important because it was more conserved
- **Low scores (close to 0):** Suggest less evolutionary constraint because less conserved
- PhastCons is particularly good at identifying **contiguous conserved regions** like regulatory elements

**Use cases:**
- Identifying conserved regulatory elements
- Finding regions under purifying selection
- Detecting functional non-coding sequences

#### PhyloP Scores

**What it measures:** Evidence for both conservation and accelerated evolution

**Interpretation:**
- Scores can be positive or negative
- **Positive scores:** Indicate conservation (slower evolution than expected)
- **Negative scores:** Suggest accelerated evolution (faster evolution than expected)
- **Scores near zero:** Evolution consistent with neutral drift
- PhyloP provides **per-nucleotide** resolution and can detect both types of selection

**Use cases:**
- Finding rapidly evolving lineage-specific changes
- Identifying both conserved and non-conserved sites
- Detecting positive selection signals

### Step 3: Visualizing Conservation Data

**Histograms:**
- Each gene has histogram visualizations showing the distribution of PhastCons and PhyloP scores
- The x-axis shows the human base pair sequence
- The y-axis shows the scores for each base pair position
- These distributions help you understand overall conservation patterns for each gene

### Step 4: Downloading Gene-Specific Data

For more detailed analysis, you can download raw conservation data:

**How to Download:**
1. Locate the gene of interest on the Gene Comparison page
2. Click the **"Download CSV"** button next to that gene
3. The file will download with the format: `{GeneName}_conservation_scores.csv`

**CSV File Contents:**
- **Nucleotide:** Genomic position
- **PhastCons Score:** Conservation probability (0-1)
- **PhyloP Score:** Conservation/acceleration value

**Use Cases:**
- Import into statistical software (R, Python, Excel)
- Create custom visualizations
- Perform statistical tests on conservation patterns
- Integrate with other genomic datasets
- Correlate conservation with experimental data

### Step 5: Accessing Overlap BED data for CRF and gene comparison

- **Spreadsheet Link** - Click the link at the top of the page to access comprehensive overlap data in spreadsheet format (not conservation score that the histograms display)
- These data use BEDtools intersect commands "-woa" for maximized conservation of data while adding columns of context for how much overlap exists 
- -F and -f values minimized to 1E-9 to include any and all overlaps
- Utilization is key for concise analysis of CRF distributions that compact what the genome browser can visually display

### Step 6: Interpreting Results

**Highly Conserved Regions:**
- High PhastCons scores + positive PhyloP scores
- Likely functionally important
- Often correspond to:
  - Promoter regions
  - Enhancers
  - Transcription factor binding sites
  - Other regulatory elements
  - functional codons

**Rapidly Evolving Regions:**
- Negative PhyloP scores
- May indicate:
  - Lineage-specific adaptations
  - Relaxed selective constraints
  - Species-specific regulatory changes

**Neutral Regions:**
- Low PhastCons scores
- PhyloP scores near zero
- Less likely to be functionally constrained

**Overlaps:**
- Users can download all overlap data concise as an easily usable CSV with all positions of overlap across any gene despite many overlaps 
- Easily convertable for plotting of any Bioinformatic capacity
---

## Understanding the Data

### Species Alignment

CoRGi displays genomic sequences from three species aligned based on:
- Orthologous gene sequences
- Conserved synteny
- Sequence homology

The three species represent:
- **Human (Homo sapiens):** Target species for many biomedical studies
- **Mouse (Mus musculus):** Common model organism, ~80 million years divergence from humans
- **Macaque (Macaca mulatta):** Non-human primate, ~25 million years divergence from humans

### Regulatory Elements

**Enhancers:**
- Distal regulatory elements that increase gene transcription
- Can be located far from the gene they regulate
- Often show tissue-specific or developmental-stage-specific activity
- Color: Red

**Promoters:**
- Core regulatory regions near the transcription start site
- Bind RNA polymerase and general transcription factors
- Control basal gene expression
- Color: Blue

### TFBS (Transcription Factor Binding Sites)

- Short DNA sequences (typically 6-20bp) recognized by specific transcription factors
- Can be located in promoters, enhancers, or other regulatory regions
- Conservation of TFBS across species suggests functional importance
- Each TFBS type has a unique color in the browser

### Variants

Genetic variants displayed in CoRGi include:
- Single nucleotide polymorphisms (SNPs)
- Insertions/deletions (indels)
- Other structural variations

Variants are organized by:
- Species (which species contains the variant)
- Type (category of genetic variation)

---

## Tips and Best Practices

### Effective Browser Usage

1. **Start Broad, Then Zoom In**
   - Begin with the full gene view to understand overall structure
   - Identify regions of interest
   - Zoom in progressively for detailed analysis

2. **Use the Variant Sidebar**
   - Hover to see all variants at a glance
   - Click variants to quickly navigate to specific locations
   - Compare variant positions across species

3. **Filter Strategically**
   - If the view is cluttered, disable some element types
   - Focus on one category at a time (e.g., only enhancers, or only specific TFBS)
   - Remember to click "Update View" after changing filters

4. **Leverage Interactive Features**
   - Click on elements to auto-zoom to 100bp resolution
   - Use this to quickly examine specific regulatory sites in detail

5. **Compare Across Species**
   - Look for elements present in all three species (highly conserved)
   - Note species-specific elements (may indicate lineage-specific regulation)
   - Examine sequence differences in aligned regions

### Conservation Analysis Workflow

1. **Initial Exploration**
   - Download conservation scores for your gene of interest
   - Review histogram distributions to understand overall patterns

2. **Identify Regions of Interest**
   - Look for peaks in PhastCons scores (conserved elements)
   - Note regions with high positive or negative PhyloP scores
   - Cross-reference with regulatory element positions from the Gene Browser

3. **Detailed Analysis**
   - Export data for statistical analysis
   - Correlate conservation scores with:
     - Regulatory element positions
     - Variant locations
     - Gene expression data (from external sources)
     - Disease associations (from external databases)

4. **Integration with Browser**
   - Use the Gene Browser to visually examine conserved regions
   - Check if conserved regions correspond to annotated regulatory elements
   - Investigate sequence-level details in highly conserved areas

### Research Applications

**Comparative Genomics:**
- Identify evolutionarily conserved regulatory mechanisms
- Discover lineage-specific regulatory innovations
- Study regulatory evolution across mammalian species

**Functional Annotation:**
- Prioritize regulatory elements for experimental validation
- Predict functionally important non-coding regions
- Guide mutagenesis experiments

**Disease Research:**
- Identify variants in conserved regulatory regions
- Predict functional impact of genetic variations
- Understand regulatory mechanisms in disease genes

**Evolutionary Biology:**
- Study patterns of regulatory evolution
- Identify regions under selection
- Compare conservation across different genes

---

## Troubleshooting

### Common Issues

**The browser is not loading:**
- Check your internet connection
- Refresh the page
- Ensure you're using a modern web browser (Chrome, Firefox, Safari, or Edge)

**I changed filters but don't see updates:**
- Make sure you clicked the **"Update View"** button after making filter selections
- Wait a moment for the browser to reload with new settings

**The view is too cluttered:**
- Collapse the filter bar to gain more viewing space
- Disable some element types using the filters
- Zoom in to focus on specific regions
- Use fewer TFBS or variant categories

**I can't see nucleotides:**
- Nucleotides only appear at certain zoom levels
- Zoom to ≤1000bp to see nucleotide bars
- Zoom to ≤100bp to see nucleotide letters

**The variant sidebar is in my way:**
- Move your mouse away from the sidebar to collapse it
- It will automatically collapse when not in use

**CSV download isn't working:**
- Check your browser's download settings
- Ensure pop-ups are not blocked
- Try a different browser if issues persist

**Conservation histograms aren't displaying:**
- Refresh the Gene Comparison page
- Check browser console for errors
- Ensure JavaScript is enabled

### Browser Compatibility

CoRGi works best on:
- **Chrome** (version 90+)
- **Firefox** (version 88+)
- **Safari** (version 14+)
- **Edge** (version 90+)

**Note:** Older browsers may not support all features.

### Getting Help

If you encounter issues not covered in this documentation:

1. Check the [CoRGi GitHub repository](https://github.com/WesterfieldCRL/CRG-browser) for known issues
2. Open an issue on GitHub with:
   - Description of the problem
   - Steps to reproduce
   - Browser and operating system information
   - Screenshots if applicable

---

## About CoRGi

CoRGi is developed by undergraduate students in Baylor University's Department of Computer Science as part of a comparative regulatory genomics research project. The platform is freely available for academic and research use.

### Data Sources

We collected our data from the following sources:

- **Ensembl** - https://useast.ensembl.org/index.html
- **MGAP (Macaque Genome Annotation Portal)** - https://mgap.ohsu.edu/
- **GWAS Catalog** - https://www.ebi.ac.uk/gwas/
- **Mouse Genome Informatics** - https://www.informatics.jax.org/
- **UCSC Genome Browser** - https://genome.ucsc.edu/
- **PHAST (PhastCons/PhyloP)** - http://compgen.cshl.edu/phastweb
- **BEDTools** - https://github.com/arq5x/bedtools2
- **MotifMap** - https://motifmap.ics.uci.edu/
- **MEME Suite** - https://meme-suite.org/meme/


Additional data was provided by our supervisor, Dr. Mary Lauren Benton.

**Data Types:**
- Genomic sequences from public databases
- Regulatory element annotations from bioinformatics pipelines
- Conservation scores computed using PhastCons and PhyloP
- Variant data from population genomics studies
- TFBS predictions from MotifMap

**Citation:**
If you use CoRGi in your research, please cite the project appropriately and acknowledge the developers.

**Feedback:**
The development team welcomes questions, comments, and suggestions! Feel free to reach out through the GitHub repository.

---

## Quick Reference

### Gene Browser Shortcuts

| Action | Method |
|--------|--------|
| Select gene | Dropdown menu at top |
| Filter elements | Use filter bar, then click "Update View" |
| Zoom to region | Enter min/max coordinates |
| Reset view | Click "Reset to Gene" |
| Navigate to variant | Hover sidebar, click variant |
| Zoom to element | Click element in visualization |
| View nucleotides | Zoom to ≤100bp |
| Collapse filters | Click pull tab on filter bar |

### Gene Comparison Shortcuts

| Action | Method |
|--------|--------|
| Access spreadsheet | Click link at top of page |
| View histograms | Scroll through page |
| Download gene data | Click "Download CSV" by gene name |
| Interpret conservation | Check PhastCons (0-1) and PhyloP (+/-) |

### Color Guide

| Element | Color |
|---------|-------|
| Enhancers | Red |
| Promoters | Blue |
| Variants | Gray |
| Nucleotide A | Green |
| Nucleotide T | Red |
| Nucleotide G | Orange |
| Nucleotide C | Blue |
| TFBS | Various (see legend) |
| Conserved positions | Blue highlighting |
| Divergent positions | Pink highlighting |

---

**Last Updated:** November 2025
**Version:** 1.0
