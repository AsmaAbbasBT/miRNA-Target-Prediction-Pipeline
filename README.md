# miRNA-Target-Prediction-Pipeline
Title

Computational Prediction of miRNA–mRNA Interactions and Regulatory Network Construction

Overview

This project focuses on predicting microRNA targets using computational tools and constructing regulatory networks to explore post-transcriptional gene regulation.

Background

I developed this workflow when I was analysing miRNA involvement in disease pathways and during my WYMV miRNA research project. miRNAs are key regulators, and predicting their targets can reveal mechanisms linked to cancer, viral resistance, and developmental processes.

Objectives

-Evaluate miRNA–mRNA binding potential

-Use multiple prediction tools for reliability

-Integrate results into a regulatory network

-Visualise using Cytoscape

-Provide a reproducible notebook for others to use

Methods

-Input mRNA FASTA file

-Run through miRNA prediction tools (TargetScan, miRanda, psRNATarget)

-Filter predictions by score, free energy, and conservation

-Import results into Cytoscape

-Construct a network showing high-confidence interactions

Results 

-Identified high-confidence interactions involving disease-related genes

-Network clusters highlighted regulatory hotspots

-Integrated results matched known literature patterns

Tools & Skills Demonstrated

-Python scripting

-miRNA target prediction tools

-Network biology

-Data filtration

-Cytoscape visualisation

-Biological interpretation

How to Run

Open the .ipynb notebook in Google Colab. All tools are called via commands or APIs where possible.
