# CONFMIN: Confidence-Aware Multi-Objective Optimization for Minority Evidence Preservation in Crowdsourced Annotation Aggregation

## Overview

Crowdsourced annotation aggregation commonly relies on majority voting or confidence-weighted approaches to determine the final label for an observation. Although these methods can provide a useful consensus, they may overlook valuable minority annotations, particularly when a smaller group of annotators provides correct evidence that differs from the dominant opinion.

**CONFMIN** presents a confidence-aware multi-objective optimization approach to crowdsourced annotation aggregation, with particular emphasis on preserving potentially informative minority evidence while maintaining the reliability of the final aggregated decisions.

The research investigates how annotation confidence, annotator reliability, consensus strength, and minority evidence can be incorporated into an optimization-based aggregation framework. Rather than treating majority agreement as the only indicator of correctness, the proposed approach examines the trade-off between reliable consensus and the preservation of meaningful minority contributions.

## Research Objectives

The repository supports the computational investigation of the following objectives:

1. Examine the relationship between annotation confidence, annotator reliability, and aggregation accuracy.
2. Investigate whether minority annotations contain useful evidence that conventional aggregation methods may overlook.
3. Develop a confidence-aware multi-objective optimization framework for annotation aggregation.
4. Compare the proposed approach with conventional aggregation strategies.
5. Evaluate the sensitivity of aggregation outcomes to objective weights and minority-evidence preservation constraints.

## Methodological Framework

The proposed framework considers multiple dimensions of annotation evidence:

- **Annotation confidence:** The confidence associated with individual annotations.
- **Annotator reliability:** The estimated reliability of annotators based on available evaluation evidence.
- **Consensus support:** The degree of agreement among annotators for a particular label.
- **Minority evidence:** The confidence-adjusted contribution of annotations that do not belong to the dominant consensus group.
- **Optimization trade-off:** The balance between reliable consensus and the preservation of potentially informative minority evidence.

The multi-objective formulation is investigated through an optimization-based decision process. Its purpose is to identify an aggregation outcome that considers both the strength of the available evidence and the possibility that minority annotations may contain useful information.

The experimental analysis also examines how different objective-weight and preservation-budget configurations influence the resulting aggregation decisions.

## Repository Structure

```text
CONFMIN/
│
├── CONFMIN_final.ipynb
│
├── datasets/
│   └── Research datasets
│
├── MOMEPM_Experimental_Results/
│   └── Experimental outputs, tables and figures
│
└── README.md
```

## Computational Implementation

The main implementation is provided in the Jupyter notebook:

**`CONFMIN_final.ipynb`**

The notebook contains the computational workflow for data preparation, annotation analysis, confidence and reliability assessment, aggregation, optimization, comparative evaluation, and experimental output generation.

The `datasets` directory contains the data used in the computational investigation.

The `MOMEPM_Experimental_Results` directory stores the experimental outputs generated for analysis and interpretation.

## Running the Notebook

The implementation is intended to be reproducible using Python and Google Colab.

### Option 1: Google Colab

1. Open [Google Colab](https://colab.research.google.com/).
2. Select **File → Open notebook → GitHub**.
3. Enter the repository URL:

   `https://github.com/sandeepbitmba/CONFMIN`

4. Open `CONFMIN_final.ipynb`.
5. Follow the notebook instructions for loading the datasets and executing the computational workflow.
6. Run the notebook cells sequentially.
7. Examine the generated experimental outputs and figures.

### Option 2: Local Jupyter Environment

Clone the repository:

```bash
git clone https://github.com/sandeepbitmba/CONFMIN.git
```

Move into the repository directory:

```bash
cd CONFMIN
```

Install the principal computational packages, if they are not already available:

```bash
pip install numpy pandas matplotlib seaborn scipy scikit-learn jupyter
```

Launch Jupyter Notebook:

```bash
jupyter notebook
```

Open `CONFMIN_final.ipyn
