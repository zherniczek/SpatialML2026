# Beyond the Historical: Spatial Voting Typologies in Poland

## Project Overview

This project investigates the spatial structure of electoral behaviour in Poland using the GeoElections Poland dataset. The study aims to determine whether voting patterns are geographically structured and whether spatial machine learning techniques can identify meaningful electoral regions.

## Research Objective

The primary objective of this project is to identify and characterize spatial voting typologies in Poland.

Research questions:
1. Do electoral outcomes exhibit spatial autocorrelation?
2. Are there geographically coherent electoral regions within Poland?
3. Can spatial clustering identify meaningful voting typologies?
4. How do electoral regions differ in terms of party support and turnout?
5. Can machine learning models explain and classify electoral typologies?
6. Does incorporating spatial information improve model performance?

## Methodology

### Stage 1: Spatial Exploratory Analysis
- Choropleth maps
- Queen contiguity neighbours
- Global Moran's I
- Moran scatterplots
- Local Moran's I (LISA)

### Stage 2: Spatial Feature Engineering
- Spatial lags of party vote shares
- Spatial lag of turnout
- Number of neighbours

### Stage 3: PCA
- Dimensionality reduction
- Identification of political dimensions

### Stage 4: Electoral Typology Construction
- PAM clustering
- Silhouette analysis
- Spatially constrained clustering (SKATER / ClustGeo)

### Stage 5: Spatial Machine Learning
Target: electoral typology (cluster membership)

Models:
- Decision Tree
- Random Forest
- Artificial Neural Network

### Stage 6: Evaluation
- Silhouette score
- Accuracy
- Precision
- Recall
- F1-score
- Residual Moran's I

## Expected Contribution

The project integrates spatial statistics and machine learning to identify and explain electoral typologies in Poland.

## Expected Results

- Positive spatial autocorrelation
- Meaningful electoral regions
- Geographically coherent clusters
- Strong Random Forest performance
- Evidence that spatial information improves modelling
