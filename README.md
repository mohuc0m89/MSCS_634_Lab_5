MSCS_634_Lab_5 – Clustering with Hierarchical and DBSCAN

Overview

This lab explores clustering techniques using Hierarchical Clustering and DBSCAN on the Wine dataset from the sklearn library. The goal is to understand how different clustering algorithms group data, how parameter choices affect results, and how to evaluate clustering performance using metrics and visualizations.

Objectives

•	Apply Hierarchical Clustering and DBSCAN algorithms
•	Visualize clusters using scatter plots and dendrograms
•	Evaluate clustering performance using:
•	Silhouette Score
•	Homogeneity Score
•	Completeness Score
•	Compare the effectiveness of both clustering methods

Dataset

The dataset used is the Wine dataset from sklearn. datasets, which contain chemical properties of different wine samples. It includes numerical features such as alcohol content, color intensity, and flavonoid levels.

Key Insights
Hierarchical Clustering

•	Successfully identified clear and well-separated clusters
•	Dendrogram helped visualize relationships between clusters
•	Performed well due to the structured nature of the dataset

DBSCAN

•	Struggled to identify meaningful clusters
•	Many points were grouped or treated as noise
•	Performance heavily depended on parameter tuning (eps, min_samples)

Comparison

•	Hierarchical Clustering worked better for this dataset
•	DBSCAN is more suitable for datasets with noise or irregular cluster shapes
•	Parameter selection significantly impacts clustering outcomes

Challenges & Decisions

•	Selecting the appropriate number of clusters for Hierarchical Clustering
•	Tuning DBSCAN parameters to avoid excessive noise or poor clustering
•	Ensuring proper data scaling, as clustering algorithms are sensitive to feature magnitudes
•	Interpreting clustering results without labeled data

Conclusion

This lab demonstrated that clustering performance depends heavily on both the dataset structure and algorithm choice. Hierarchical Clustering was more effective for the Wine dataset, while DBSCAN highlighted the importance of parameter tuning and dataset characteristics.

Repository Contents

•	clustering_lab.ipynb → Jupyter Notebook with implementation and analysis
•	README.md → Summary of lab objectives, results, and insights

