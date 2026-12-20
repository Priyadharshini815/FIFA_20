FIFA 20 – Unsupervised Machine Learning Project

Below is a neatly organized description of each topic in your FIFA 20 Player Performance Analysis project, following the sections in your Jupyter Notebook.
1. Project Overview
This project uses Unsupervised Machine Learning to analyze FIFA 20 football players and group them based on their technical skills, physical abilities, and playing characteristics. Different clustering algorithms are implemented and compared to identify meaningful player groups and understand similarities between players.
2. Problem Statement
Football clubs evaluate players using several attributes, including attacking skills, defending abilities, passing, speed, stamina, and physical strength. Analyzing these attributes individually can make player comparison difficult. This project uses clustering techniques to group players with similar skill profiles and support player analysis, scouting, recruitment, and squad planning.
3. Domain Analysis
Domain: Sports and Football Analytics

The project focuses on football player performance analysis using FIFA 20 data.

The major attributes include:
- Personal Attributes: Age, nationality, club, preferred foot and playing position.
- Attacking Attributes: Finishing, crossing, heading accuracy and short passing.
- Skill Attributes: Dribbling, ball control, curve and long passing.
- Movement Attributes: Acceleration, sprint speed, agility and balance.
- Power Attributes: Shot power, jumping, stamina and strength.
- Mentality Attributes: Vision, aggression, positioning and interceptions.
- Defending Attributes: Marking, standing tackle and sliding tackle.
4. Target Attribute
This is an Unsupervised Machine Learning project, so there is no predefined target variable. The clustering algorithms automatically generate cluster labels based on similarities between player attributes. These clusters are subsequently interpreted using player skill profiles and actual playing positions.
5. Importing Libraries
The project uses Python libraries for data processing, visualization, feature engineering, dimensionality reduction, clustering and model evaluation.
- NumPy: Numerical calculations.
- Pandas: Data loading and manipulation.
- Matplotlib: Graphical visualization.
- Seaborn: Statistical visualization.
- YData Profiling: Automated exploratory data analysis.
- Scikit-learn: Feature scaling, PCA, clustering and evaluation metrics.
6. Loading the Dataset
The FIFA 20 player dataset is loaded using Pandas. It contains information about 18,278 football players, including their personal details, clubs, playing positions, overall ratings and different performance attributes.
7. Basic Checks
Basic checks are performed to understand the dataset structure and quality. These include:
- Checking dataset dimensions.
- Viewing the first and last records.
- Checking column names and data types.
- Identifying missing values.
- Checking duplicate records.
- Understanding numerical and categorical columns.
8. Data Cleaning
Data cleaning is performed to improve dataset quality before applying machine learning algorithms. The process includes handling missing values, removing duplicate records, checking inconsistent values, preparing player position information and separating goalkeepers from outfield players.

Dataset separation:
- Total players: 18,278
- Goalkeepers separated: 2,036
- Outfield players retained: 16,242
Goalkeepers are analyzed separately because their specialist attributes differ significantly from those of outfield players.
9. Exploratory Data Analysis (EDA)
EDA is performed to understand player characteristics, distributions, relationships and patterns in the dataset before model development.
9.1 Profile Report
An automated EDA report is generated using YData Profiling to examine dataset statistics, missing values, distributions, correlations and potential data-quality issues.
9.2 Univariate Analysis – Numerical Columns
Numerical attributes are analyzed individually using histograms, distribution plots and descriptive statistics to understand player age, ratings, physical abilities and skill distributions.
9.3 Univariate Analysis – Categorical Columns
Categorical attributes such as nationality, club, preferred foot and playing positions are examined using count plots and frequency distributions.
9.4 Correlation Analysis
A correlation heatmap is created to identify relationships between player skill attributes. Highly correlated features are examined to understand redundancy and support the decision to apply PCA.
10. Feature Engineering
Feature engineering involves selecting and preparing relevant player attributes for clustering. The project focuses on technical, attacking, defending, movement, power and mentality features. The selected features help the algorithms identify similarities between outfield players based on their playing characteristics.
11. Feature Scaling – StandardScaler
StandardScaler is applied to standardize the selected numerical features. This ensures that attributes contribute on comparable scales during distance-based clustering and prevents features with larger numerical values from dominating the results.
12. Dimensionality Reduction – PCA
Principal Component Analysis (PCA) is applied to reduce feature redundancy and transform correlated attributes into uncorrelated principal components. The number of components is selected to retain at least 95% of the explained variance while reducing the dimensionality of the dataset.
13. Model Training
Four Unsupervised Machine Learning algorithms are implemented to identify groups of players with similar skill characteristics.
13.1 K-Means Clustering
K-Means divides players into a predefined number of clusters based on similarities in their attributes. The Elbow Method and evaluation metrics are used to identify a suitable number of clusters.

13.2 Hierarchical (Agglomerative) Clustering
Hierarchical clustering groups similar players by progressively combining smaller clusters into larger groups. Different linkage methods and cluster numbers are tested to identify suitable configurations.

13.3 DBSCAN Clustering
DBSCAN identifies clusters based on the density of nearby data points. It also identifies outliers or noise points that do not belong to any cluster. Different epsilon and minimum-sample values are tested.

13.4 Gaussian Mixture Model (GMM)
Gaussian Mixture Model uses probability distributions to identify player groups. Different component numbers and covariance types are evaluated to find a suitable clustering configuration.

13.5 Choosing the Optimal Number of Clusters
Different cluster numbers and model configurations are compared using clustering quality, stability, interpretability and coverage to select the most suitable settings.

13.6 Best Settings for Each Model
The best-performing configuration for each clustering algorithm is selected based on the evaluation results.

14. Model Evaluation
All four clustering algorithms are evaluated using multiple performance metrics.
Evaluation metric	Purpose
Silhouette Score	Measures cluster separation and compactness.
Davies-Bouldin Index	Measures similarity between clusters; lower is better.
Calinski-Harabasz Index	Measures separation between clusters.
Stability (ARI)	Measures consistency of clustering results.
NMI	Measures association between generated clusters and actual player positions.
Coverage	Measures how many players are assigned to clusters rather than noise.
These metrics provide a comprehensive comparison rather than relying on a single evaluation score.
15. Cluster Interpretation
The generated clusters are analyzed using skill profiles, heatmaps, player positions and cluster summaries. This helps identify the characteristics that distinguish each group and understand the playing styles represented by the clusters.
16. Practical Meaning of Player Clusters
The identified player groups are interpreted based on their dominant skill characteristics.
- Midfielders: Strong short passing, vision and ball-control characteristics.
- Attackers: Strong finishing, positioning and penalty-related characteristics.
- Defenders: Strong tackling, marking and interception characteristics.
These are analytical cluster descriptions, not official player positions.
17. Final Model Selection
Selected best model
K-Means Clustering – 3 Clusters

Based on the overall average ranking of the evaluation criteria, K-Means with three clusters is selected as the best-performing model.
Metric	K-Means result
Number of clusters	3
Silhouette Score	0.2196
Davies-Bouldin Index	1.5313
Calinski-Harabasz Index	2005.9159
Stability (ARI)	0.9577
Noise	0%
K-Means provides strong stability, complete player coverage and competitive clustering quality compared with the other algorithms.
18. Model Comparison Graph
A final line graph is generated to compare the normalized evaluation scores of K-Means, Hierarchical Clustering, DBSCAN and GMM. This visualization makes it easier to understand the strengths and weaknesses of each algorithm and supports the final model selection.

A second graph compares silhouette scores against different cluster numbers to examine clustering performance during model tuning.
19. Conclusion
This project successfully applies Unsupervised Machine Learning to FIFA 20 player data. After data cleaning, feature engineering, StandardScaler and PCA, four clustering algorithms are trained and evaluated. Based on the overall evaluation and average ranking, K-Means with three clusters is selected as the best model. The 16,242 outfield players are grouped into three skill-based categories, interpreted as midfielders, attackers and defenders. The project demonstrates how clustering techniques can identify player similarities and provide useful insights for football analytics, player scouting and squad planning.
20. Limitations and Future Scope
Limitations:
- FIFA 20 ratings may not fully represent real-world football performance.
- Clustering results depend on selected features.
- Player roles can overlap between different groups.
- PCA may not preserve every useful clustering pattern.
- Results from one FIFA edition may not generalize to other editions.
Future Scope:
- Analyze FIFA datasets from multiple editions.
- Include real-world match statistics.
- Develop an interactive player-analysis dashboard.
- Build a player similarity and recommendation system.
- Validate the generated clusters with football experts.
21. Challenges Faced
1. Handling a large dataset containing thousands of players.
2. Selecting relevant features for clustering.
3. Identifying the optimal number of clusters.
4. Tuning DBSCAN parameters.
5. Reducing feature redundancy using PCA.
6. Comparing multiple clustering algorithms.
7. Interpreting generated clusters using football-related characteristics.
