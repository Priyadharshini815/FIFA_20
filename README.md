FIFA 20 Player Segmentation Using Unsupervised Machine Learning
Below is the complete project documentation for your FIFA 20 project, including the project overview, objectives, dataset description, preprocessing, EDA, PCA, clustering algorithms, model evaluation, cluster interpretation, best model selection, and final conclusion. You can use this in your Jupyter Notebook or GitHub README.
1. Project Overview
The FIFA 20 Player Segmentation Using Unsupervised Machine Learning project aims to analyze and group football players based on their skills, abilities, performance attributes, and playing characteristics. The project uses unsupervised machine learning techniques to identify similarities between players without using predefined labels. Different clustering algorithms are implemented and compared to identify the most suitable model for player segmentation. The final clusters help understand different player profiles, such as midfielders, attackers, and defenders, based on their performance attributes.
2. Problem Statement
Football players have different skills, abilities, positions, and performance levels. Analyzing these attributes manually can be difficult when working with a large dataset. This project applies unsupervised machine learning algorithms to identify hidden patterns and group similar players based on their attributes. The aim is to discover meaningful player segments and compare clustering algorithms to select the best-performing model.
3. Project Objectives
The main objective of this project is to perform player segmentation using unsupervised machine learning. It involves analyzing player attributes, cleaning and preparing the dataset, identifying important features, applying feature scaling and dimensionality reduction, implementing different clustering algorithms, evaluating their performance using clustering metrics, and selecting the best model based on the overall evaluation.
4. Dataset Description
The project uses the FIFA 20 player dataset, which contains information about football players, including their age, nationality, club, position, overall rating, potential, physical attributes, and technical skills. The original dataset contains approximately 18,278 player records. Goalkeepers are separated from outfield players, and the final clustering analysis focuses on 16,242 outfield players.
5. Libraries Used
The project uses Python libraries such as Pandas and NumPy for data handling and numerical operations, Matplotlib and Seaborn for data visualization, Scikit-learn for preprocessing, dimensionality reduction, clustering, and evaluation, and YData Profiling for automated exploratory data analysis. The warnings library is also used to manage unnecessary warning messages.
6. Data Loading and Basic Checks
The FIFA 20 dataset is loaded into a Pandas DataFrame. Basic checks are performed to understand the dataset structure, including the number of rows and columns, data types, column names, missing values, duplicate records, and statistical information. These checks help identify data quality issues before preprocessing.
7. Data Cleaning and Preprocessing
Data cleaning is performed to improve dataset quality and prepare it for machine learning. Unnecessary columns are removed, missing values are checked and handled, duplicate records are identified, and inconsistent values are cleaned. Certain player attributes are converted into appropriate numerical formats. Categorical variables such as preferred foot and work rate are encoded into numerical values. Goalkeepers are separated because their skills differ from those of outfield players. Redundant summary attributes are also removed where necessary to avoid unnecessary duplication of information.
8. Exploratory Data Analysis (EDA)
Exploratory Data Analysis is performed to understand the characteristics and distribution of FIFA 20 players. A YData Profiling report is generated to examine the dataset automatically. Numerical and categorical features are analyzed using histograms, count plots, box plots, and other visualizations. Player attributes such as age, overall rating, potential, height, weight, and performance skills are explored. Correlation analysis is also performed to understand relationships between numerical features and identify useful attributes for clustering.
9. Feature Selection
Feature selection is performed to identify relevant player attributes for clustering. Important technical, physical, and performance-related features are selected to represent player characteristics. Unnecessary columns, identifiers, and redundant attributes are excluded so that the clustering algorithms can focus on meaningful player information.
10. Feature Scaling
Feature scaling is applied to bring numerical features onto a comparable scale. This is important because player attributes may have different numerical ranges, and clustering algorithms such as K-Means are sensitive to differences in feature magnitudes. StandardScaler is used to standardize the selected numerical features before applying dimensionality reduction and clustering.
11. Dimensionality Reduction Using PCA
Principal Component Analysis (PCA) is applied to reduce the dimensionality of the selected player attributes while retaining important information. In this project, PCA is used to retain approximately 95% of the explained variance, reducing the feature space to 34 principal components. This helps simplify the data representation and supports efficient clustering.
12. Clustering Algorithms Implemented
Four unsupervised machine learning algorithms are implemented and compared in this project.

K-Means Clustering: K-Means divides players into a predefined number of clusters by grouping players according to their similarity and distance from cluster centroids.

Hierarchical Clustering: Hierarchical or Agglomerative Clustering groups similar players by progressively combining smaller clusters into larger groups.

DBSCAN: Density-Based Spatial Clustering of Applications with Noise identifies dense groups of similar players and separates records that do not belong to dense regions as noise.

Gaussian Mixture Model (GMM): GMM uses probability distributions to assign players to clusters based on the likelihood that they belong to different groups.
13. Hyperparameter Tuning
Hyperparameter tuning is performed to identify suitable clustering configurations. Different parameter values are tested to improve the clustering results. For K-Means, different cluster counts and initialization settings are evaluated. For Hierarchical Clustering, linkage and cluster settings are considered. DBSCAN parameters such as epsilon and minimum samples are adjusted, while GMM configurations are evaluated using different component settings. The selected K-Means configuration uses 3 clusters and 20 initializations.
14. Model Evaluation and Comparison
The four clustering algorithms are evaluated using multiple metrics because unsupervised learning does not have a single accuracy score like supervised classification. The Silhouette Score measures how well-separated the clusters are, the Davies-Bouldin Index evaluates cluster similarity, the Calinski-Harabasz Index measures cluster separation, and stability analysis evaluates consistency across runs. NMI is also used to compare cluster assignments, and the noise percentage is considered for DBSCAN.
Model Evaluation Results
Model	Silhouette Score	Davies-Bouldin Index	Calinski-Harabasz Index
K-Means	0.2196	1.5313	2005.9159
GMM	0.2195	1.5312	2005.7467
Hierarchical	0.1743	1.6701	1664.9573
DBSCAN	0.1119	1.0768	5.5158
Additional Evaluation Results
Model	Stability ARI	NMI	Noise %	Average Rank
K-Means	0.9577	0.2943	0%	1.50
GMM	0.9449	0.2922	0%	2.00
Hierarchical	0.5027	0.3469	0%	2.67
DBSCAN	0.7750	0.0019	16.3%	3.33
Based on the overall comparison, K-Means achieves the best average rank of 1.50, making it the selected model. Although DBSCAN has a lower Davies-Bouldin Index, its other evaluation results are comparatively weaker. K-Means and GMM have similar Silhouette Scores, but K-Means performs better in the overall ranking and stability comparison.
15. Best Model Selection – K-Means Clustering
Based on the evaluation of all four algorithms, K-Means Clustering is selected as the best-performing model for this project. It achieves the highest overall ranking with an average rank of 1.50 and provides stable clustering results. The selected model groups the 16,242 outfield players into three clusters based on their skills, abilities, and performance attributes.
16. Cluster Analysis and Interpretation
The selected K-Means model identifies three player groups:
Cluster	Number of Players	Identified Player Profile
Cluster 0	5,906	Midfielder-oriented profile
Cluster 1	5,161	Attacker-oriented profile
Cluster 2	5,175	Defender-oriented profile
Cluster 0 – Midfielder-oriented profile: This group contains players with comparatively strong short passing and vision attributes, representing a midfielder-oriented performance profile.

Cluster 1 – Attacker-oriented profile: This group contains players with comparatively strong finishing and penalty attributes, representing an attacker-oriented performance profile.

Cluster 2 – Defender-oriented profile: This group contains players with comparatively strong tackling and sliding tackle attributes, representing a defender-oriented performance profile.

These are interpretations based on the characteristics of each cluster, rather than predefined labels used to train the model.
17. Visualizations
Different visualizations are used to understand and present the clustering results. These include feature distribution plots, correlation heatmaps, PCA visualizations, cluster distribution plots, cluster comparison graphs, and model evaluation comparison charts. These visualizations help explain how players are grouped and how the different clustering algorithms perform.
18. Project Outcomes
The project successfully applies four unsupervised machine learning algorithms to FIFA 20 player data and compares their performance using multiple evaluation metrics. The analysis identifies three player groups with different performance characteristics. K-Means is selected as the best overall model based on the average evaluation rank and stability results. The project demonstrates how clustering can be used to explore player similarities and discover patterns in football performance data.
19. Future Enhancement
The project can be further improved by including additional player performance statistics, testing other clustering algorithms, exploring different dimensionality reduction techniques, and developing an interactive dashboard to allow users to explore player groups. The resulting player segments could also be used as a starting point for exploratory scouting and player comparison.
20. Final Conclusion
The FIFA 20 Player Segmentation project focuses on analyzing and grouping football players based on their skills, abilities, and performance attributes using Unsupervised Machine Learning techniques. The project includes data cleaning, exploratory data analysis, feature selection, feature scaling, and dimensionality reduction using PCA. Four clustering algorithms—K-Means, Hierarchical Clustering, DBSCAN, and Gaussian Mixture Model (GMM)—are implemented and evaluated using multiple performance metrics. Based on the overall comparison, K-Means Clustering is selected as the best-performing model, achieving an average rank of 1.50 and identifying three player groups among 16,242 outfield players. The results demonstrate how Unsupervised Machine Learning can discover patterns and similarities between players, supporting player segmentation, football performance analysis, and exploratory scouting. Although the clustering results show useful patterns, the Silhouette Score of approximately 0.22 indicates that the separation between clusters is moderate and could be improved in future work.
