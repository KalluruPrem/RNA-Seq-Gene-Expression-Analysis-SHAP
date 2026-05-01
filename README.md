# RNA-Seq-Gene-Expression-Analysis-SHAP
Machine learning analysis of RNA-seq gene expression data with SHAP-based model interpretability to identify important genes influencing predictions.

## Project Overview

This project applies machine learning to RNA-seq (RNA sequencing) data to predict biological conditions and identify important genes responsible for those predictions.

In addition to building predictive models, the project focuses on interpretability using SHAP (SHapley Additive exPlanations) to understand how individual genes influence model decisions.

This project is designed to be understandable even for readers without a biology background.

## What is RNA-seq?

RNA-seq (RNA sequencing) is a technique used to measure gene activity inside cells.

Every cell in the body contains the same DNA, but not all genes are active at the same time. RNA-seq helps us understand:

* Which genes are active
* How strongly they are expressed
* How gene activity changes under different conditions (e.g., healthy vs diseased)

In simple terms:
RNA-seq converts biological information into numerical data that can be analyzed using machine learning.

## What does the dataset represent?

* Each row represents a biological sample (e.g., a patient or experiment)
* Each column represents a gene
* Values indicate how active (expressed) each gene is in that sample

There is also a target label, such as:

* Disease vs Healthy
* Different biological conditions

This makes it suitable for classification tasks.

## Why is RNA-seq important?

Understanding gene expression helps in:

* Identifying disease-related genes
* Understanding biological mechanisms
* Supporting drug discovery
* Personalizing treatments

However, RNA-seq datasets are typically:

* High-dimensional (thousands of genes)
* Complex
* Difficult to interpret

This is where machine learning becomes useful.


## What is being done in this project?

This project combines biology and machine learning in the following way:

1. Use gene expression data as input features
2. Train machine learning models to predict a condition
3. Evaluate model performance
4. Use SHAP to interpret which genes influence predictions


## Methodology

### 1. Data Loading and Exploration

* Loaded RNA-seq dataset
* Inspected structure and basic statistics

### 2. Data Preprocessing

* Handled missing values (if any)
* Scaled or normalized data where required

### 3. Train-Test Split

* Split dataset into training and testing sets to evaluate model performance

### 4. Model Training

* Trained machine learning models such as:

  * Random Forest
  * Gradient Boosting / XGBoost

These models are chosen because they:

* Handle high-dimensional data well
* Capture non-linear relationships
* Provide feature importance

## Why these models?

RNA-seq data is complex and not linearly separable.

Tree-based models like Random Forest and XGBoost are useful because:

* They can model complex interactions between genes
* They work well with large numbers of features
* They are robust to noise


## Evaluation Metrics

Models were evaluated using:

* Accuracy Score
* Precision, Recall, F1-score

These metrics help assess how well the model predicts biological conditions.

## What is SHAP and why is it used?

SHAP (SHapley Additive exPlanations) is a method used to interpret machine learning models.

Machine learning models can make accurate predictions, but often behave like “black boxes.”

SHAP helps answer:

* Which features (genes) are most important?
* How does each gene influence a prediction?

## What does SHAP do in this project?

SHAP provides:

1. Global Interpretation

   * Identifies the most important genes overall

2. Local Interpretation

   * Explains individual predictions

3. Direction of impact

   * Shows whether a gene increases or decreases the likelihood of a condition

## Results

* The model successfully learned patterns in gene expression data
* SHAP analysis identified key genes influencing predictions
* These genes may have biological significance

## Visualizations

The project includes:

* SHAP summary plot (overall gene importance)
* Feature importance plot
* Model performance comparison

These help in understanding both model behavior and biological insights.

## Author
Kalluru Prem
