# Visual Concept Mind Maps (Native GitHub Mermaid Diagrams)

GitHub automatically renders every diagram below as an interactive visual mind map or flowchart.

## 1. Complete Sequential B.Tech. Biotechnology & GATE-BT Concept Map
```mermaid
mindmap
  root((B.Tech. Biotech & GATE-BT))
    Stage 1: Quantitative Core
      Linear Algebra & Calculus
      Differential Equations
      Probability & Biostatistics
      Python & Linux CLI
    Stage 2: General Biology
      Biochemistry & Enzymes
      Cell Structure & Transport
      Microbiology & Metabolism
    Stage 3: Molecular & Genetics
      Classical & Molecular Genetics
      Replication & Transcription
      Operons & Epigenetics
      Protein & RNA Folding
    Stage 4: Biological Engineering
      Mass & Energy Balances
      Bioreactor Kinetics
      Mass Transfer kLa
      Downstream Chromatography
    Stage 5: Applied Biotech
      Immunology & Diagnostics
      Plant Tissue Culture & Transgenics
      Animal Cell Culture & Vaccines
      Microbial Bioprocessing
    Stage 6: rDNA, CompBio & NGS
      Cloning, PCR & CRISPR
      BLAST & Sequence Alignment
      NGS FASTQ QC & Mapping
      RNA-Seq & Variant Calling
      AlphaFold Structural AI
    Stage 7: Masters & Frontier
      GATE-BT & GAT-B
      Global M.Sc. & Ph.D.
      iGEM & Bio-Ventures
```

## 2. End-to-End Next-Generation Sequencing (NGS) & CompBio Pipeline
```mermaid
flowchart LR
    A[Biological Sample\nDNA / RNA Extraction] --> B[Library Prep &\nIllumina / Nanopore Sequencing]
    B --> C[Raw Reads\nFASTQ + Phred Q-Scores]
    C --> D[Quality Control &\nAdapter Trimming\nFastQC / fastp]
    D --> E[Reference Alignment\nBWA-MEM / STAR / minimap2]
    E --> F1[Variant Calling\nVCF / bcftools / GATK]
    E --> F2[Transcriptomics\nCounts / DESeq2 / Pathway]
    E --> F3[De Novo Assembly &\nMetagenomics]
    F1 --> G[Biological Interpretation\nAlphaFold DB / Pathway / Validation]
    F2 --> G
    F3 --> G
```

## 3. Master's & Global Research Launchpad
```mermaid
flowchart TD
    S[B.Tech. Biotechnology\nCBSH, GBPUAT] --> E1[National Exams\nGATE-BT / GAT-B / CSIR-NET]
    S --> E2[Research Portfolio\nGene Rider Sprints + GitHub + Preprint]
    S --> E3[Global Applications\nGRE / IELTS + SOP + Faculty Outreach]
    E1 --> M1[IITs / IISc / NITs\nM.Tech. & Direct Ph.D.]
    E2 --> M2[Global Masters & Ph.D.\nNUS / ETH / MIT / EMBL / Max Planck]
    E3 --> M2
    E2 --> M3[Deep-Tech & Bio-Ventures\nBIRAC BIG / Nucleate / Biotech R&D]
```
