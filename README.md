# CSC2042S - Assignment 4: Neural Networks

Author: Sonwabile Qhinga 
Student Number: QHNSON001

## Project Overview

This project focuses on the optimisation of a Neural Network for image classification. The primary goal was to build a Multi-Layer Perceptron (MLP) to classify clothing items from the Fashion-MNIST dataset.

The assignment involved several key steps:
1.  Processing and loading the dataset.
2.  Building and training a baseline neural network to establish a performance benchmark.
3.  Designing and running a hyperparameter optimisation experiment to investigate the effects of learning rate, optimizer, and dropout.
4.  Analysing the experimental results to identify the best model configuration and interpret the findings.

## Submitted Files

The submitted archive `QHNSON001.tar.xz` contains the following files:

1.  Assignment4.ipynb
    *   Description: This Jupyter Notebook contains all the Python code for the assignment. It is fully documented with Markdown cells and comments, and is structured to follow the assignment tasks sequentially: Data Processing, Building and Training a Baseline Model, Hyperparameter Optimisation Experiment, and finally, Analysis and Report which generates all tables and visualisations.

2.  Assignment4_Report.pdf
    *   Description: This is the formal report (5 pages or less) that describes the design decisions, presents the experimental results in tables, and provides a detailed discussion and analysis of the findings, including all required visualisations (bar chart, loss curves, and confusion matrix).

3.  README.md
    *   Description: This file, providing an overview of the project, a description of the submitted files, and instructions for setup and execution.

## Setup Instructions

To run the code and reproduce the results, please follow these steps.

### 1. Prerequisites

The code was written in Python and relies on standard data science and machine learning libraries. Ensure you have a Python environment (e.g., via Anaconda or `venv`) with the following libraries installed:

*   `torch`
*   `torchvision`
*   `numpy`
*   `pandas`
*   `scikit-learn`
*   `matplotlib`
*   `seaborn`

You can install all required dependencies using pip:
```bash
pip install torch torchvision numpy pandas scikit-learn matplotlib seaborn

## Running the Code

Uncompress the Archive: First, uncompress the submitted archive file (QHNSON001.tar.xz) to a local directory.
Open the Jupyter Notebook: Open the Assignment4_Notebook.ipynb file using a Jupyter environment, such as Jupyter Lab, Jupyter Notebook, or Visual Studio Code with the Python and Jupyter extensions.
Execute the Cells: Run the cells sequentially from top to bottom.
Note on Data: The Fashion-MNIST dataset does not need to be submitted. The script in the notebook will automatically download the dataset into a local ./data directory the first time it is executed.
The notebook will train the baseline model, run all 18 hyperparameter experiments, and then generate the results table and all three required visualisations.