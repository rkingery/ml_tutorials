# Notebook Summaries

This document provides a summary of each Jupyter notebook tutorial in the repository.

---

## Core Knowledge

### 1. Basics (Part 1): Python, Jupyter, and Math (`basics.ipynb`)

**Topics:** Jupyter Notebook usage (markdown cells, Python cells, LaTeX math rendering), Python fundamentals including arithmetic operators, variables and types (int, float, string, list, dict, set), format strings, indexing and slicing, logical operators and conditionals (if/elif/else), for loops, the `range` and `enumerate` functions, nested loops, list appending, and list comprehensions.

**Key Libraries:** Python standard library only.

**Takeaway:** A ground-up introduction to Jupyter Notebook and Python for absolute beginners, covering all the programming basics needed before starting ML.

**Status:** Work in progress (later sections have empty cells).

---

### 2. Basics (Part 2): Arrays, Dataframes, and Plotting (`arrays.ipynb`)

**Topics:** NumPy array creation, indexing, shape inspection, and initialization methods. Array algebra (element-wise vs. matrix multiplication). Broadcasting rules (scalar, vector, matrix). Statistical functions (`mean`, `std`, `median`, `min`, `max`), mathematical functions (`exp`, `log`, `sin`, `cos`), and linear algebra (`determinant`, `norm`, `eigenvalues`, `SVD`, solving linear systems). Axis-based operations and data normalization. Pandas basics: loading CSVs, `head`, `info`, handling missing values (`isna`, `dropna`, `fillna`), dropping duplicates, column selection, type casting, value replacement, boolean indexing, column arithmetic, and conversion to NumPy. Matplotlib basics: line plots, scatter plots, histograms, and box plots.

**Key Libraries:** NumPy, Pandas, Matplotlib.

**Dataset:** Titanic (for the Pandas section).

**Takeaway:** A comprehensive introduction to the three foundational Python libraries (NumPy, Pandas, Matplotlib) used in virtually all ML workflows.

---

### 3. Binary Classification (`classification.ipynb`)

**Topics:** Supervised binary classification using scikit-learn. Synthetic 2D Gaussian mixture data generation. Train/test splitting (80/20). Four classification algorithms: Logistic Regression (sigmoid function, linear decision boundary), K-Nearest Neighbors (majority vote, effect of k), Random Forest (ensemble of decision trees), and Gradient Boosting Machine (sequential error-correcting trees). Model evaluation via confusion matrix and accuracy. Decision boundary visualization.

**Key Libraries:** NumPy, Matplotlib, scikit-learn (LogisticRegression, KNeighborsClassifier, RandomForestClassifier, GradientBoostingClassifier).

**Takeaway:** Teaches the standard scikit-learn fit/predict/evaluate workflow across four algorithms, with visual comparison of decision boundaries to build intuition for how each classifier partitions feature space.

---

### 4. Regression (`regression.ipynb`)

**Topics:** Supervised regression as learning a continuous functional relationship. Five regression algorithms applied to synthetic cubic polynomial data: Linear Regression, KNN Regression, Random Forest Regression, MLP (Neural Network) Regression, and Gradient Boosting Regression. Evaluation metrics: R-squared and Mean Squared Error (MSE). Visual comparison of learned curves.

**Key Libraries:** NumPy, Matplotlib, scikit-learn (LinearRegression, KNeighborsRegressor, RandomForestRegressor, MLPRegressor, GradientBoostingRegressor).

**Takeaway:** Demonstrates five regression approaches with consistent API patterns, teaching learners when each method excels (e.g., GBMs for strong defaults, neural nets for smooth curves) and the distinction between regression and classification metrics.

---

### 5. Dimensionality Reduction (`dimension_reduction.ipynb`)

**Topics:** Three use cases of dimensionality reduction (compression, denoising, visualization). Data normalization (StandardScaler vs. MinMaxScaler). Five DR techniques applied to MNIST: PCA (with explained variance elbow plot), Isomap, Locally Linear Embedding (LLE), t-SNE, and UMAP. Trade-offs between linear vs. non-linear methods, speed vs. quality, deterministic vs. stochastic approaches.

**Key Libraries:** NumPy, Matplotlib, scikit-learn (PCA, Isomap, LocallyLinearEmbedding, MinMaxScaler), MulticoreTSNE, UMAP.

**Dataset:** MNIST (5,000 image subsample, 784 dimensions).

**Takeaway:** Hands-on comparison of five DR algorithms on a real high-dimensional dataset, teaching learners to choose the right technique for their use case (PCA for speed/compression, UMAP for visualization).

---

### 6. Clustering (`clustering.ipynb`)

**Topics:** Unsupervised clustering as finding latent structure in data. Four clustering algorithms on PCA-reduced MNIST: K-Means (with elbow plot for selecting k), Gaussian Mixture Models (elliptical clusters, generative modeling), Hierarchical/Agglomerative Clustering (with dendrogram visualization), and DBSCAN (density-based, automatic cluster discovery). Comparison of cluster assignments against ground truth digit labels.

**Key Libraries:** NumPy, Matplotlib, scikit-learn (KMeans, GaussianMixture, AgglomerativeClustering, DBSCAN, PCA), UMAP, SciPy (dendrogram/linkage).

**Dataset:** MNIST (5,000 image subsample).

**Takeaway:** Teaches four major clustering approaches with their respective strengths and weaknesses, emphasizing that clustering is not a substitute for supervised classification and that no single algorithm works best on all data.

---

### 7. Unbalanced Data and Supervised Anomaly Detection (`supervised_anomalies.ipynb`)

**Topics:** Anomaly detection as imbalanced binary classification. Why accuracy is misleading for imbalanced data. Evaluation metrics: precision, recall, F1 score, AUC. Five resampling strategies: Random Undersampling, Cluster Centroids (undersampling), Random Oversampling, SMOTE (synthetic minority oversampling), and ADASYN (adaptive synthetic sampling). Comparison showing oversampling consistently outperforms undersampling, with ADASYN achieving the best results (F1 = 0.74). Supervised baseline on balanced data achieves F1 = 0.90.

**Key Libraries:** NumPy, Matplotlib, Pandas, scikit-learn (RandomForestClassifier, StandardScaler), imbalanced-learn (SMOTE, ADASYN, RandomOverSampler, RandomUnderSampler, ClusterCentroids), MulticoreTSNE.

**Dataset:** Spam classification dataset (57 features, artificially imbalanced to ~3.2% positive class).

**Takeaway:** Demonstrates why standard classification fails on imbalanced data and provides practical solutions via resampling, while emphasizing that collecting real balanced data always outperforms synthetic approaches.

---

### 8. End-to-End ML (Part 1): Exploratory Data Analysis (`eda.ipynb`)

**Topics:** A systematic EDA checklist: data dimensions, column types (numerical, ordinal, categorical), missing values, duplicates, class balance, summary statistics, and feature correlations. Per-column analysis of the Titanic dataset. Cross-tabulation for categorical features. Scatter plots for numerical features. Spearman correlation heatmap. Key findings: passenger class and sex are the strongest survival predictors.

**Key Libraries:** Pandas, Matplotlib, Seaborn (heatmap).

**Dataset:** Titanic (891 passengers, 12 columns).

**Takeaway:** Provides a reusable methodology for exploring any new dataset, teaching learners to systematically identify data quality issues, feature types, and predictive signals before modeling.

---

### 9. End-to-End ML (Part 2): Data Cleaning and Feature Engineering (`data_cleaning.ipynb`)

**Topics:** Baseline model philosophy (start simple). Missing value handling (mean/mode imputation, missing indicators). Feature engineering from text fields (regex title extraction from names, ticket prefix extraction, cabin deck levels). Log transformations for skewed data. Min-max normalization. One-hot encoding via `pd.get_dummies`. Three progressive feature sets compared: single-feature baseline (~80% accuracy), integer-encoded features (~83%), and one-hot encoded features (~86%). Feature importance analysis.

**Key Libraries:** NumPy, Pandas, Matplotlib, scikit-learn (RandomForestClassifier, LogisticRegressionCV, metrics).

**Dataset:** Titanic.

**Takeaway:** A practical masterclass in data cleaning and feature engineering, showing how iterative improvements to the feature set progressively boost model performance from 80% to 86%.

---

### 10. End-to-End ML (Part 3): Model Selection and Deployment (`deployment.ipynb`)

**Topics:** K-fold cross validation (5-fold) for stable metric estimates. Logistic Regression (~81.7% CV accuracy) vs. Random Forest (~83.4% CV accuracy). Model ensembling with VotingClassifier (hard voting). Kaggle submission workflow. Practical ML reflections: seed sensitivity, diminishing returns, holistic model selection (accuracy, speed, interpretability).

**Key Libraries:** NumPy, Pandas, scikit-learn (LogisticRegressionCV, RandomForestClassifier, VotingClassifier, KFold).

**Dataset:** Titanic.

**Status:** Work in progress (deployment via Streamlit is mentioned but not implemented; some code is commented out).

**Takeaway:** Teaches cross-validation as a more reliable alternative to single train/test splits and introduces ensemble methods, while providing pragmatic guidance on when to stop optimizing.

---

## Deep Learning

### 11. Introduction to PyTorch (`pytorch.ipynb`)

**Topics:** PyTorch tensors (creation, arithmetic, broadcasting, indexing, reshaping, type casting, NumPy interop). Autodifferentiation (autograd): `requires_grad`, computational graphs, `.backward()`, `.grad`, single-variable and multivariate derivative examples, practical use for loss gradients. GPU/CUDA: device management, `.cuda()`/`.cpu()`/`.to(device)`, performance benchmarks (GPU ~43,500x faster for large tensors when pre-cached). Apple M1 MPS backend. GPU memory management.

**Key Libraries:** PyTorch, NumPy, Matplotlib.

**Takeaway:** A foundational tutorial on the three pillars of PyTorch (tensors, autograd, GPU computing) that prepares learners for neural network construction in subsequent tutorials.

---

### 12. Neural Networks (Part 1): Basics (`neural_nets_1.ipynb`)

**Topics:** What deep learning is (historical context, end-to-end learning). Linear regression as a single-layer neural network. Gradient descent and the standard PyTorch training loop (zero grads, forward pass, loss, backward, optimizer step). Custom layer implementation via `nn.Module`. Logistic regression with sigmoid activation and BCE loss. Multilayer perceptrons (MLPs): hidden layers, depth, hyperparameters. Multiclass classification: softmax, cross entropy loss, numerical stability (logsumexp). Example: 3-class 2D blob classification with a 2-hidden-layer MLP (~89% accuracy).

**Key Libraries:** PyTorch (nn, optim), NumPy, Matplotlib, scikit-learn (make_blobs).

**Takeaway:** Builds neural networks from the ground up -- from linear regression to multilayer perceptrons -- establishing the fundamental vocabulary and coding patterns used in all deep learning work.

---

### 13. Neural Networks (Part 2): Going Deeper (`neural_nets_2.ipynb`)

**Topics:** Why sigmoid activations fail (vanishing gradients); ReLU and variants. Learning rate tuning: LR finders and four schedulers (StepLR, MultiplicativeLR, CosineAnnealingWarmRestarts, OneCycleLR). Regularization: weight decay (L2), dropout, with overfitting demonstrated on a deliberately large MLP. Normalization: input standardization, Batch Normalization, Layer Normalization. Capstone: a 25-layer MLP with all techniques combined, achieving 95% test accuracy on 5-class blobs.

**Key Libraries:** PyTorch (nn, optim, lr_scheduler), NumPy, Matplotlib, scikit-learn, tqdm.

**Takeaway:** A practical toolkit of intermediate techniques (activation functions, LR scheduling, regularization, normalization) that enable training deeper and more robust neural networks.

---

### 14. Neural Networks (Part 3): Optimizers (`neural_nets_3.ipynb`)

**Topics:** PyTorch Datasets and DataLoaders (batching, shuffling, epochs vs. iterations). Batch size as a hyperparameter (LR/batch size tradeoff). Four optimizers with mathematical derivations: SGD (noisy gradients), SGD with Momentum (exponential smoothing), Adam (adaptive moments with bias correction), AdamW (decoupled weight decay), and RAdam (rectified Adam for stable early training). Full example: 6-layer MLP on MNIST achieving 98.8% test accuracy (vs. 96.8% Random Forest baseline). Double descent discussion.

**Key Libraries:** PyTorch (nn, optim, DataLoader), NumPy, Pandas, Matplotlib, scikit-learn, tqdm, torch_lr_finder.

**Dataset:** MNIST (70,000 images).

**Takeaway:** Provides deep understanding of modern optimizers (especially Adam and its variants) with mathematical intuition and practical advice, plus the standard PyTorch data pipeline pattern.

---

### 15. Convolutional Neural Networks (Part 1): Basics (`cnns_1.ipynb`)

**Topics:** Image representation as numerical arrays. Custom PyTorch Dataset for lazy image loading. 1D and 2D convolutions implemented from scratch (padding, stride, dilation). Convolutional layers (`nn.Conv2d`), pooling layers (max, average, adaptive). CNN design principles from classic architectures (LeNet-5, AlexNet, VGG-16). AlexNet implementation from scratch (~58.3M parameters). Why CNNs work: parameter sharing, spatial locality, translation invariance. Training on Dogs vs Cats: 93.3% test accuracy over 20 epochs.

**Key Libraries:** PyTorch (nn, torchvision), PIL, NumPy, Matplotlib, scikit-learn, tqdm, torch_lr_finder.

**Dataset:** Kaggle Dogs vs Cats (25,000 images).

**Takeaway:** Builds CNN understanding from first principles (hand-coded convolutions) through a complete AlexNet implementation and training pipeline, bridging theory and practice for computer vision.

---

## Natural Language Processing

### 16. Text Classification (`ml_with_text.ipynb`)

**Topics:** NLP preprocessing pipeline: special token substitution (URLs, phone numbers, monetary values, emoticons mapped to `xx`-prefixed tokens), text normalization (lowercasing, HTML stripping, abbreviation expansion, stop word removal, stemming). Tokenization comparison (whitespace vs. spaCy). Two text vectorization approaches: Bag of Words (CountVectorizer, F1 = 0.95) and TF-IDF (TfidfVectorizer, F1 = 0.98). Class imbalance handling via RandomOverSampler. Feature importance analysis of top spam trigger words.

**Key Libraries:** NumPy, Pandas, Matplotlib, scikit-learn (CountVectorizer, TfidfVectorizer, RandomForestClassifier), imbalanced-learn, NLTK, spaCy, WordCloud.

**Dataset:** SMS Spam Collection (5,572 messages).

**Takeaway:** An end-to-end text classification pipeline from raw messy text to a trained spam classifier, demonstrating that domain-aware preprocessing (special tokens) can substantially boost performance.

---

## Other Topics

### 17. Unsupervised Anomaly Detection (`unsupervised_anomalies.ipynb`)

**Topics:** Types of anomalies (outliers, faulty-sensor, cluster). Four unsupervised detection methods: Elliptic Envelope (Gaussian assumption), Isolation Forest (tree-based isolation depth), One-Class SVM, and Local Outlier Factor (density-based). Performance comparison on synthetic 2D data (~1.5% contamination). Supervised comparison using SMOTE + Random Forest achieves perfect recall, demonstrating that labels always help.

**Key Libraries:** NumPy, Matplotlib, scikit-learn (EllipticEnvelope, IsolationForest, OneClassSVM, LocalOutlierFactor, RandomForestClassifier), imbalanced-learn (SMOTE).

**Takeaway:** Provides practical experience with four unsupervised anomaly detection algorithms while driving home the fundamental message that supervised methods dramatically outperform unsupervised ones when labels are available.

---

### 18. Time Series Basics (`time_series_basics.ipynb`)

**Topics:** IID vs. time series data (causality, temporal dependence). Visualization and rolling statistics (moving averages). Stationarity and differencing. Autocorrelation function (ACF) plots. Additive time series decomposition (trend + season + residual) using classical and STL methods. Forecasting with decomposition (naive, mean, drift, seasonal naive strategies). Anomaly detection via residual analysis with rolling statistics.

**Key Libraries:** NumPy, Matplotlib, Pandas, statsmodels (ACF, seasonal_decompose), stldecompose.

**Dataset:** Mauna Loa CO2 atmospheric concentration (~50 years of weekly data).

**Takeaway:** A thorough introduction to time series fundamentals (stationarity, autocorrelation, decomposition) that builds the conceptual foundation for applying ML to temporal data.

---

### 19. Machine Learning with Time Series (`ml_time_series.ipynb`)

**Topics:** Converting time series to supervised learning via lagging. Data leakage in time series (no shuffling, chronological splits). Naive regression on non-stationary data (fails). Differencing for stationarity. ACF analysis for identifying lag structure. Lag feature engineering (20 lag features, R-squared > 0.96). Persistence model as baseline (R-squared = 0.93). Online/streaming prediction with AdaBoost. Automated feature extraction with tsfresh (rolling windows, statistical features).

**Key Libraries:** NumPy, Matplotlib, Pandas, statsmodels, tsfresh, scikit-learn (RandomForestRegressor, AdaBoostRegressor), tqdm.

**Dataset:** Mauna Loa CO2 (monthly).

**Takeaway:** Teaches the critical pitfalls of applying ML to time series (data leakage, non-stationarity) and demonstrates a step-by-step workflow from differencing through lag feature engineering to online learning.

---

### 20. ML Deep Dive: Probability and Naive Bayes (`naive_bayes.ipynb`)

**Topics:** Self-contained probability theory introduction: random variables, probability distributions, joint/conditional distributions, independence, Bayes Rule (prior, likelihood, posterior). Full mathematical derivation of Naive Bayes from first principles. Laplace smoothing. From-scratch implementations of both Multinomial and Bernoulli Naive Bayes in scikit-learn-compatible classes. Applied to SMS spam classification: Multinomial + TF-IDF achieves 94.3% accuracy. Multiclass extension (theoretical).

**Key Libraries:** NumPy, Pandas, scikit-learn (CountVectorizer, TfidfVectorizer, train_test_split), collections (Counter).

**Dataset:** SMS Spam Collection (balanced subsample).

**Takeaway:** A deep dive that builds Naive Bayes from probability foundations through mathematical derivation to working code, giving learners genuine understanding rather than black-box usage.

---

### 21. Generating Random Numbers (`random.ipynb`)

**Topics:** Pseudorandom number generation from scratch using a Linear Congruence Generator. Seed management (system clock vs. fixed seeds). Building samplers for 8 distributions from the base uniform generator: Continuous Uniform, Discrete Uniform (randint), Array Sampling (choice), Bernoulli, Binomial, Poisson (Knuth's algorithm), Exponential (inverse transform sampling), and Gaussian/Normal (Box-Muller transform). Each distribution includes its PDF formula, implementation, and histogram validation.

**Key Libraries:** NumPy, Pandas, Matplotlib, Python `time` module.

**Takeaway:** Demystifies random number generation by implementing common RNG functions from scratch, teaching key sampling algorithms (inverse transform, Box-Muller, Knuth's) that appear in both practice and data science interviews.

---

### 22. Labeling Data (`labeling_data.ipynb`)

**Topics (planned):** The data labeling bottleneck in real-world ML. Weak supervision: combining algorithmic labeling functions with a small set of human labels. Applied to spam classification with only 10% labeled data. Text preprocessing with regex/spaCy/NLTK. Random Forest classification with oversampling for imbalanced data.

**Key Libraries (imported):** NumPy, Pandas, Matplotlib, spaCy, NLTK, scikit-learn (CountVectorizer, TfidfVectorizer, RandomForestClassifier), imbalanced-learn.

**Status:** Incomplete -- only the introduction and imports are present; the 8 implementation cells are empty.

**Takeaway (intended):** Would teach weak supervision as a practical strategy for generating training labels when manual labeling at scale is infeasible.
