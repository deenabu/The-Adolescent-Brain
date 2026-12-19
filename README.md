# The Adolescent Brain

Deena Abubaker

Programming for Psychologists\
19.12.2026\
Neurosynth page: https://neurosynth.org/analyses/terms/adolescents/

## About

This project shows which brain regions are linked to adolescents, using meta-analysis data from 455 fMRI studies on Neurosynth. The notebook finds the MRI files automatically, plots the adolescents brain map on top of an anatomical scan, and plots a histogram of the map’s positive values. It was made for the Programming for Psychologists course at VU Amsterdam.

## Contents

| File | What it is |
| --- | --- |
| brain\_map.ipynb | The notebook with all code and both figures |
| anatomical.nii.gz | Structural MRI scan from Neurosynth |
| adolescents\_uniformity-test\_z\_FDR\_0.01.nii.gz | Functional map from Neurosynth |
| adolescents\_brain\_map.png | The brain map figure |
| adolescents\_histogram.png | The histogram figure |
| pull\_request.png | Screenshot of pull request to another student |

## Setup

Conda environment name: adolescents

## Python packages

- Python 3.12
- nilearn
- nibabel
- matplotlib
- numpy
