# Cyber_Attack_DBSCAN
Cyber Attack Detection using DBSCAN Unsupervised Machine Learning to identify suspicious network traffic patterns and anomalies.
# Cyber Attack Detection Using DBSCAN

This project focuses on identifying potential cyber attacks and unusual network activities using **DBSCAN (Density-Based Spatial Clustering of Applications with Noise)**, an unsupervised machine learning algorithm.

The project analyzes network traffic data using features such as connection duration, source and destination bytes, packet count, connection rate, failed login count, unique destination ports, and outbound data transfer rate.

Data preprocessing techniques, including logarithmic transformation and feature scaling, are applied to prepare the dataset for clustering. The DBSCAN algorithm is then used to group similar network activities and identify unusual observations as noise or potential anomalies.

### Key Features
- Cyber attack and network traffic analysis.
- Unsupervised machine learning using DBSCAN.
- Data preprocessing and feature scaling.
- K-distance graph for selecting the optimal epsilon value.
- Identification of clusters and noise points.
- PCA-based 2D cluster visualization.
- Cluster analysis using Python.

### Technologies Used
- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

### Objective
The main objective is to explore how unsupervised machine learning can help identify suspicious network patterns and potential cyber attacks without directly relying on labelled data during the clustering process.

**Algorithm:** DBSCAN (Density-Based Spatial Clustering of Applications with Noise)

**Project Type:** Machine Learning | Unsupervised Learning | Cybersecurity
