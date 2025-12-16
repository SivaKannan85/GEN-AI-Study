# Machine Learning with Scikit-Learn - Complete Guide (Part 1: Q&A 1-50)

## Table of Contents
1. [Introduction & Setup](#introduction--setup)
2. [Data Preparation](#data-preparation)
3. [Exploratory Data Analysis (EDA)](#exploratory-data-analysis-eda)
4. [Feature Engineering](#feature-engineering)
5. [Model Creation](#model-creation)
6. [Model Evaluation](#model-evaluation)
7. [Model Optimization](#model-optimization)

---

## Introduction & Setup

### Q1: What is scikit-learn and why use it?
**Problem:** You need a reliable, well-documented machine learning library that works seamlessly with Python's data science ecosystem.
Without a standardized library, building ML models requires implementing algorithms from scratch, leading to inconsistent implementations and wasted development time.

**Answer:** Scikit-learn is a free, open-source machine learning library for Python. It provides simple and efficient tools for data analysis and modeling.

**Example:**
```python
import sklearn
print(sklearn.__version__)
# Output: 1.3.0 (or your installed version)
```

---

### Q2: How do you install scikit-learn?
**Problem:** Starting a machine learning project requires installing the right tools, but dependency conflicts and version incompatibilities can cause setup issues.
You need a straightforward installation method that ensures all required dependencies are correctly installed for your environment.

**Answer:** Use pip or conda to install scikit-learn.

**Example:**
```bash
# Using pip
pip install scikit-learn

# Using conda
conda install scikit-learn
```

---

### Q3: What are the essential libraries to import for ML projects?
**Problem:** ML projects involve multiple libraries working together (data manipulation, visualization, preprocessing, modeling).
Without importing the right libraries upfront, you'll face runtime errors and have to constantly add imports throughout your code.

**Answer:** Import numpy, pandas, matplotlib, seaborn, and sklearn modules.

**Example:**
```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
```

---

## Data Preparation

### Q4: How do you load a dataset using pandas?
**Problem:** Machine learning requires data to train models, but raw data exists in various formats (CSV, Excel, JSON, SQL databases).
You need a consistent way to load data into a format that's easy to manipulate and analyze.

**Answer:** Use `pd.read_csv()` for CSV files or other pandas read functions for different formats.

**Example:**
```python
# Load CSV file
df = pd.read_csv('data.csv')

# Display first 5 rows
print(df.head())

# Check shape
print(f"Dataset shape: {df.shape}")
```

---

### Q5: How do you check for missing values in a dataset?
**Problem:** Real-world datasets often have missing values that can break your ML models or lead to incorrect predictions.
Before training any model, you must identify where data is missing and understand the extent of the problem.

**Answer:** Use `isnull()` or `isna()` methods to detect missing values.

**Example:**
```python
# Check missing values
print(df.isnull().sum())

# Percentage of missing values
missing_pct = (df.isnull().sum() / len(df)) * 100
print(missing_pct)

# Visualize missing data
import missingno as msno
msno.matrix(df)
plt.show()
```

---

### Q6: How do you handle missing numerical values?
**Problem:** Missing numerical values in features will cause most ML algorithms to fail or produce errors during training.
You need strategies to fill in missing numbers without biasing your model or losing valuable information.

**Answer:** Use mean, median, or mode imputation, or use SimpleImputer from sklearn.

**Example:**
```python
from sklearn.impute import SimpleImputer

# Create imputer (using mean strategy)
imputer = SimpleImputer(strategy='mean')

# Fit and transform
df['column_name'] = imputer.fit_transform(df[['column_name']])

# Alternative: Manual imputation
df['column_name'].fillna(df['column_name'].mean(), inplace=True)
```

---

### Q7: How do you handle missing categorical values?
**Problem:** Missing categorical values (like product categories, customer segments) can't be handled with mean/median like numbers.
You need appropriate strategies for filling categorical gaps that maintain the integrity of your data's categorical relationships.

**Answer:** Use mode imputation or fill with a constant value like 'Unknown'.

**Example:**
```python
from sklearn.impute import SimpleImputer

# Most frequent value imputation
imputer = SimpleImputer(strategy='most_frequent')
df['category'] = imputer.fit_transform(df[['category']])

# Or fill with constant
df['category'].fillna('Unknown', inplace=True)
```

---

### Q8: How do you split data into training and testing sets?
**Problem:** Training a model on all your data and testing on the same data leads to overfitting and unrealistic performance metrics.
You need to reserve unseen data to honestly evaluate how well your model will perform in production.

**Answer:** Use `train_test_split()` from sklearn.model_selection.

**Example:**
```python
from sklearn.model_selection import train_test_split

# Prepare features and target
X = df.drop('target', axis=1)
y = df['target']

# Split data (80% train, 20% test)
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

print(f"Training set size: {X_train.shape}")
print(f"Test set size: {X_test.shape}")
```

---

### Q9: How do you encode categorical variables using Label Encoding?
**Problem:** Machine learning algorithms work with numbers, but your data has categorical text values like 'Small', 'Medium', 'Large'.
For ordinal categories where order matters, you need to convert these to numbers while preserving the ranking relationship.

**Answer:** Use LabelEncoder for ordinal categorical variables.

**Example:**
```python
from sklearn.preprocessing import LabelEncoder

# Create encoder
le = LabelEncoder()

# Fit and transform
df['category_encoded'] = le.fit_transform(df['category'])

# View mapping
print(dict(zip(le.classes_, le.transform(le.classes_))))
# Output: {'A': 0, 'B': 1, 'C': 2}
```

---

### Q10: How do you encode categorical variables using One-Hot Encoding?
**Problem:** Nominal categorical variables (like colors, cities, product types) have no inherent order, and simple numeric encoding would create false relationships.
You need to represent each category independently without suggesting any mathematical relationship between them.

**Answer:** Use OneHotEncoder or pd.get_dummies() for nominal categorical variables.

**Example:**
```python
from sklearn.preprocessing import OneHotEncoder
import pandas as pd

# Method 1: Using pandas
df_encoded = pd.get_dummies(df, columns=['category'], drop_first=True)

# Method 2: Using sklearn
encoder = OneHotEncoder(drop='first', sparse_output=False)
encoded = encoder.fit_transform(df[['category']])
encoded_df = pd.DataFrame(encoded, columns=encoder.get_feature_names_out())

print(encoded_df.head())
```

---

## Exploratory Data Analysis (EDA)

### Q11: How do you get basic statistical information about the dataset?
**Problem:** Before building models, you need to understand your data's characteristics, distributions, and potential issues.
Without basic statistical insights, you might miss data quality problems or make poor feature engineering decisions.

**Answer:** Use `describe()`, `info()`, and `shape` methods.

**Example:**
```python
# Basic info
print(df.info())

# Statistical summary
print(df.describe())

# Shape
print(f"Rows: {df.shape[0]}, Columns: {df.shape[1]}")

# Data types
print(df.dtypes)
```

---

### Q12: How do you visualize the distribution of a numerical feature?
**Problem:** Understanding how numerical features are distributed helps identify skewness, outliers, and whether transformations are needed.
Without visualization, patterns like bimodal distributions or heavy skewness remain hidden in summary statistics.

**Answer:** Use histograms or density plots.

**Example:**
```python
import matplotlib.pyplot as plt
import seaborn as sns

# Histogram
plt.figure(figsize=(10, 4))
plt.subplot(1, 2, 1)
plt.hist(df['feature'], bins=30, edgecolor='black')
plt.title('Histogram')
plt.xlabel('Feature')
plt.ylabel('Frequency')

# Density plot
plt.subplot(1, 2, 2)
df['feature'].plot(kind='density')
plt.title('Density Plot')
plt.tight_layout()
plt.show()
```

---

### Q13: How do you create a correlation matrix?
**Problem:** Features in your dataset might be highly correlated, leading to multicollinearity that degrades model performance and interpretability.
You need to identify which features are redundant and which have strong relationships with your target variable.

**Answer:** Use `corr()` method and visualize with heatmap.

**Example:**
```python
import seaborn as sns
import matplotlib.pyplot as plt

# Calculate correlation matrix
corr_matrix = df.corr()

# Visualize with heatmap
plt.figure(figsize=(12, 8))
sns.heatmap(corr_matrix, annot=True, cmap='coolwarm', center=0)
plt.title('Correlation Matrix')
plt.show()

# Find highly correlated features
high_corr = corr_matrix[abs(corr_matrix) > 0.8]
print(high_corr)
```

---

### Q14: How do you detect outliers using IQR method?
**Problem:** Outliers can dramatically skew your model's predictions and make it perform poorly on typical data points.
You need a statistical method to identify data points that are significantly different from the majority of your dataset.

**Answer:** Calculate IQR and identify values outside 1.5*IQR range.

**Example:**
```python
# Calculate IQR
Q1 = df['feature'].quantile(0.25)
Q3 = df['feature'].quantile(0.75)
IQR = Q3 - Q1

# Define outlier bounds
lower_bound = Q1 - 1.5 * IQR
upper_bound = Q3 + 1.5 * IQR

# Identify outliers
outliers = df[(df['feature'] < lower_bound) | (df['feature'] > upper_bound)]
print(f"Number of outliers: {len(outliers)}")

# Remove outliers
df_clean = df[(df['feature'] >= lower_bound) & (df['feature'] <= upper_bound)]
```

---

### Q15: How do you create a box plot to visualize outliers?
**Problem:** While numerical methods find outliers, you need visual confirmation to understand their distribution and impact.
Box plots provide intuitive visual representation of outliers, quartiles, and distribution shape for quick analysis.

**Answer:** Use seaborn's boxplot or matplotlib.

**Example:**
```python
import seaborn as sns
import matplotlib.pyplot as plt

plt.figure(figsize=(10, 6))
sns.boxplot(data=df, x='category', y='value')
plt.title('Box Plot - Outlier Detection')
plt.xticks(rotation=45)
plt.show()

# Multiple features
df[['feature1', 'feature2', 'feature3']].boxplot(figsize=(10, 6))
plt.title('Multiple Features Box Plot')
plt.show()
```

---

### Q16: How do you visualize the distribution of categorical variables?
**Problem:** Understanding the frequency and distribution of categorical variables is essential for detecting class imbalance and rare categories.
Without visualization, you might miss categories with too few samples or severe imbalances that require special handling.

**Answer:** Use count plots or bar charts.

**Example:**
```python
import seaborn as sns
import matplotlib.pyplot as plt

# Count plot
plt.figure(figsize=(10, 6))
sns.countplot(data=df, x='category', order=df['category'].value_counts().index)
plt.title('Distribution of Categories')
plt.xticks(rotation=45)
plt.ylabel('Count')
plt.show()

# Value counts
print(df['category'].value_counts())
print(df['category'].value_counts(normalize=True) * 100)  # Percentage
```

---

### Q17: How do you create a pair plot for multiple features?
**Problem:** Understanding relationships between multiple numerical features simultaneously is difficult with individual plots.
You need a comprehensive view of feature interactions, correlations, and distributions to identify patterns and relationships.

**Answer:** Use seaborn's pairplot to visualize relationships between features.

**Example:**
```python
import seaborn as sns

# Select numerical features
numerical_cols = df.select_dtypes(include=['float64', 'int64']).columns[:4]

# Create pair plot
sns.pairplot(df[numerical_cols], diag_kind='kde')
plt.suptitle('Pair Plot of Features', y=1.02)
plt.show()

# With hue for classification
sns.pairplot(df, vars=numerical_cols, hue='target')
plt.show()
```

---

## Feature Engineering

### Q18: How do you scale numerical features using StandardScaler?
**Problem:** Features with different scales (e.g., age 20-80 and income $20,000-$200,000) can dominate distance-based algorithms.
Many ML algorithms perform poorly when features aren't on comparable scales, with larger-scale features unfairly influencing the model.

**Answer:** Use StandardScaler to normalize features to mean=0 and std=1.

**Example:**
```python
from sklearn.preprocessing import StandardScaler

# Create scaler
scaler = StandardScaler()

# Fit and transform training data
X_train_scaled = scaler.fit_transform(X_train)

# Transform test data (don't fit!)
X_test_scaled = scaler.transform(X_test)

print(f"Mean: {X_train_scaled.mean(axis=0)}")
print(f"Std: {X_train_scaled.std(axis=0)}")
```

---

### Q19: How do you scale features using MinMaxScaler?
**Problem:** Some algorithms and neural networks specifically expect features to be in a bounded range like [0, 1].
Min-max scaling ensures all features are on the same scale without changing the shape of the distribution.

**Answer:** Use MinMaxScaler to scale features to a range [0, 1].

**Example:**
```python
from sklearn.preprocessing import MinMaxScaler

# Create scaler
scaler = MinMaxScaler()

# Fit and transform
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

print(f"Min: {X_train_scaled.min(axis=0)}")
print(f"Max: {X_train_scaled.max(axis=0)}")
```

---

### Q20: How do you create polynomial features?
**Problem:** Linear models struggle to capture non-linear relationships between features.
Creating polynomial features allows linear models to learn curved decision boundaries and interaction effects between features.

**Answer:** Use PolynomialFeatures to generate polynomial and interaction features.

**Example:**
```python
from sklearn.preprocessing import PolynomialFeatures

# Create polynomial features (degree=2)
poly = PolynomialFeatures(degree=2, include_bias=False)

# Transform features
X_poly = poly.fit_transform(X_train[['feature1', 'feature2']])

# Get feature names
feature_names = poly.get_feature_names_out(['feature1', 'feature2'])
print(feature_names)
# Output: ['feature1', 'feature2', 'feature1^2', 'feature1 feature2', 'feature2^2']
```

---

### Q21: How do you perform feature selection using correlation?
**Problem:** Having too many features leads to overfitting, increased computation time, and difficulty interpreting model results.
You need to identify and remove features that don't contribute meaningful information for predicting the target variable.

**Answer:** Remove features with low correlation to target or high correlation to each other.

**Example:**
```python
import pandas as pd

# Correlation with target
correlation_with_target = df.corr()['target'].sort_values(ascending=False)
print(correlation_with_target)

# Select features with correlation > 0.3
selected_features = correlation_with_target[abs(correlation_with_target) > 0.3].index
selected_features = selected_features.drop('target')

X_selected = df[selected_features]
print(f"Selected features: {list(selected_features)}")
```

---

### Q22: How do you use SelectKBest for feature selection?
**Problem:** Manual feature selection based on correlation can be subjective and miss important interactions.
You need an automated, statistically-rigorous method to rank and select the most predictive features for your model.

**Answer:** Use SelectKBest to select top K features based on statistical tests.

**Example:**
```python
from sklearn.feature_selection import SelectKBest, f_classif

# Create selector (select top 5 features)
selector = SelectKBest(score_func=f_classif, k=5)

# Fit and transform
X_train_selected = selector.fit_transform(X_train, y_train)
X_test_selected = selector.transform(X_test)

# Get selected feature names
selected_indices = selector.get_support(indices=True)
selected_features = X_train.columns[selected_indices]
print(f"Selected features: {list(selected_features)}")

# Get scores
scores = pd.DataFrame({
    'Feature': X_train.columns,
    'Score': selector.scores_
}).sort_values('Score', ascending=False)
print(scores)
```

---

### Q23: How do you handle imbalanced datasets using SMOTE?
**Problem:** When one class has significantly fewer samples than others, models learn to predict the majority class and ignore the minority.
Class imbalance leads to models with high accuracy but poor performance on the class you actually care about predicting.

**Answer:** Use SMOTE (Synthetic Minority Over-sampling Technique) to balance classes.

**Example:**
```python
from imblearn.over_sampling import SMOTE
from collections import Counter

# Check class distribution
print(f"Original distribution: {Counter(y_train)}")

# Apply SMOTE
smote = SMOTE(random_state=42)
X_train_balanced, y_train_balanced = smote.fit_resample(X_train, y_train)

print(f"Balanced distribution: {Counter(y_train_balanced)}")
```

---

### Q24: How do you create bins for continuous variables?
**Problem:** Continuous variables with wide ranges can be difficult for models to learn from and may hide important patterns.
Binning converts continuous features into categorical groups, making patterns more obvious and reducing the impact of outliers.

**Answer:** Use pd.cut() or pd.qcut() to discretize continuous features.

**Example:**
```python
import pandas as pd

# Equal-width bins
df['age_bins'] = pd.cut(df['age'], bins=5, labels=['Very Young', 'Young', 'Middle', 'Senior', 'Elderly'])

# Custom bins
bins = [0, 18, 30, 50, 100]
labels = ['Child', 'Young Adult', 'Adult', 'Senior']
df['age_category'] = pd.cut(df['age'], bins=bins, labels=labels)

# Equal-frequency bins (quantiles)
df['age_quantiles'] = pd.qcut(df['age'], q=4, labels=['Q1', 'Q2', 'Q3', 'Q4'])

print(df[['age', 'age_category', 'age_quantiles']].head(10))
```

---

### Q25: How do you handle skewed data using log transformation?
**Problem:** Highly skewed distributions violate assumptions of many ML algorithms and can lead to poor model performance.
Log transformation compresses large values and expands small values, creating more symmetric distributions that models can learn from better.

**Answer:** Apply log transformation to reduce skewness in features.

**Example:**
```python
import numpy as np
import matplotlib.pyplot as plt

# Check skewness
print(f"Original skewness: {df['feature'].skew()}")

# Apply log transformation (add 1 to avoid log(0))
df['feature_log'] = np.log1p(df['feature'])

# Check new skewness
print(f"Transformed skewness: {df['feature_log'].skew()}")

# Visualize
fig, axes = plt.subplots(1, 2, figsize=(12, 4))
df['feature'].hist(bins=50, ax=axes[0])
axes[0].set_title('Original Distribution')
df['feature_log'].hist(bins=50, ax=axes[1])
axes[1].set_title('Log Transformed Distribution')
plt.show()
```

---

## Model Creation

### Q26: How do you create a simple Linear Regression model?
**Problem:** You need to understand the linear relationship between features and a continuous target variable.
Linear regression provides a simple, interpretable baseline model for predicting numerical outcomes and understanding feature impacts.

**Answer:** Import LinearRegression and fit it to your data.

**Example:**
```python
from sklearn.linear_model import LinearRegression
from sklearn.metrics import mean_squared_error, r2_score

# Create model
model = LinearRegression()

# Train model
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate
mse = mean_squared_error(y_test, y_pred)
r2 = r2_score(y_test, y_pred)

print(f"MSE: {mse:.4f}")
print(f"R² Score: {r2:.4f}")
print(f"Coefficients: {model.coef_}")
print(f"Intercept: {model.intercept_}")
```

---

### Q27: How do you create a Logistic Regression model for classification?
**Problem:** Many real-world problems involve predicting categories (spam/not spam, fraud/legitimate, disease/healthy) rather than numbers.
Logistic regression estimates the probability of each class and makes classification decisions based on these probabilities.

**Answer:** Use LogisticRegression for binary or multiclass classification.

**Example:**
```python
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import accuracy_score, classification_report

# Create model
model = LogisticRegression(random_state=42, max_iter=1000)

# Train model
model.fit(X_train, y_train)

# Make predictions
y_pred = model.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")
print("\nClassification Report:")
print(classification_report(y_test, y_pred))

# Predict probabilities
y_proba = model.predict_proba(X_test)
print(f"Prediction probabilities (first 5): {y_proba[:5]}")
```

---

### Q28: How do you create a Decision Tree Classifier?
**Problem:** Real-world decision boundaries are often non-linear and complex, which linear models can't capture.
Decision trees learn hierarchical rules that split the feature space into regions, handling non-linear patterns naturally.

**Answer:** Use DecisionTreeClassifier from sklearn.tree.

**Example:**
```python
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

# Create model
model = DecisionTreeClassifier(
    max_depth=5,
    min_samples_split=10,
    min_samples_leaf=5,
    random_state=42
)

# Train model
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")

# Feature importance
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': model.feature_importances_
}).sort_values('Importance', ascending=False)
print(feature_importance)
```

---

### Q29: How do you visualize a Decision Tree?
**Problem:** Decision tree models are often treated as black boxes, making it hard to understand and trust their predictions.
Visualizing the tree structure reveals exactly how the model makes decisions, improving interpretability and debugging.

**Answer:** Use plot_tree from sklearn.tree or export to graphviz.

**Example:**
```python
from sklearn.tree import plot_tree, DecisionTreeClassifier
import matplotlib.pyplot as plt

# Train a simple tree
model = DecisionTreeClassifier(max_depth=3, random_state=42)
model.fit(X_train, y_train)

# Visualize
plt.figure(figsize=(20, 10))
plot_tree(
    model,
    feature_names=X_train.columns,
    class_names=['Class 0', 'Class 1'],
    filled=True,
    rounded=True,
    fontsize=10
)
plt.title('Decision Tree Visualization')
plt.show()
```

---

### Q30: How do you create a Random Forest Classifier?
**Problem:** Single decision trees are prone to overfitting and can be unstable (small data changes cause big model changes).
Random Forest combines many trees trained on different data subsets, reducing overfitting and producing more robust predictions.

**Answer:** Use RandomForestClassifier for ensemble learning.

**Example:**
```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

# Create model
model = RandomForestClassifier(
    n_estimators=100,
    max_depth=10,
    min_samples_split=5,
    min_samples_leaf=2,
    random_state=42,
    n_jobs=-1
)

# Train model
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")

# Feature importance
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': model.feature_importances_
}).sort_values('Importance', ascending=False)
print(feature_importance.head(10))
```

---

### Q31: How do you create a Support Vector Machine (SVM) model?
**Problem:** Complex non-linear decision boundaries require sophisticated models that can handle high-dimensional spaces.
Support Vector Machines find optimal boundaries by maximizing the margin between classes, working well even with limited data.

**Answer:** Use SVC (Support Vector Classification) from sklearn.svm.

**Example:**
```python
from sklearn.svm import SVC
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score

# Scale features (important for SVM)
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Create model
model = SVC(kernel='rbf', C=1.0, gamma='scale', random_state=42)

# Train model
model.fit(X_train_scaled, y_train)

# Predictions
y_pred = model.predict(X_test_scaled)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")
print(f"Support vectors: {model.n_support_}")
```

---

### Q32: How do you create a K-Nearest Neighbors (KNN) model?
**Problem:** Some patterns are best learned by considering similarity to known examples rather than learning explicit rules.
K-Nearest Neighbors makes predictions based on the most similar training examples, naturally handling complex decision boundaries.

**Answer:** Use KNeighborsClassifier from sklearn.neighbors.

**Example:**
```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.preprocessing import StandardScaler
from sklearn.metrics import accuracy_score

# Scale features (important for KNN)
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Create model
model = KNeighborsClassifier(n_neighbors=5, weights='uniform', metric='euclidean')

# Train model
model.fit(X_train_scaled, y_train)

# Predictions
y_pred = model.predict(X_test_scaled)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")
```

---

### Q33: How do you find the optimal K value for KNN?
**Problem:** The number of neighbors (K) dramatically affects KNN performance - too small causes overfitting, too large causes underfitting.
You need to systematically test different K values to find the optimal balance between model complexity and generalization.

**Answer:** Test different K values and plot accuracy scores.

**Example:**
```python
from sklearn.neighbors import KNeighborsClassifier
from sklearn.metrics import accuracy_score
import matplotlib.pyplot as plt

# Test different K values
k_values = range(1, 31)
train_scores = []
test_scores = []

for k in k_values:
    model = KNeighborsClassifier(n_neighbors=k)
    model.fit(X_train_scaled, y_train)

    train_scores.append(model.score(X_train_scaled, y_train))
    test_scores.append(model.score(X_test_scaled, y_test))

# Plot results
plt.figure(figsize=(10, 6))
plt.plot(k_values, train_scores, label='Train Score')
plt.plot(k_values, test_scores, label='Test Score')
plt.xlabel('K Value')
plt.ylabel('Accuracy')
plt.title('KNN: Finding Optimal K')
plt.legend()
plt.grid(True)
plt.show()

# Best K
best_k = k_values[test_scores.index(max(test_scores))]
print(f"Best K: {best_k} with accuracy: {max(test_scores):.4f}")
```

---

### Q34: How do you create a Naive Bayes classifier?
**Problem:** Probabilistic predictions with uncertainty estimates are needed, especially when working with text or count data.
Naive Bayes applies probability theory to classification, working particularly well with high-dimensional sparse data like text.

**Answer:** Use GaussianNB for continuous features or MultinomialNB for count data.

**Example:**
```python
from sklearn.naive_bayes import GaussianNB
from sklearn.metrics import accuracy_score, classification_report

# Create model
model = GaussianNB()

# Train model
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")
print("\nClassification Report:")
print(classification_report(y_test, y_pred))

# Class probabilities
y_proba = model.predict_proba(X_test)
print(f"Probabilities (first 5):\n{y_proba[:5]}")
```

---

### Q35: How do you create a Gradient Boosting Classifier?
**Problem:** Single models might not capture all patterns in complex data, and you need to squeeze out maximum performance.
Gradient Boosting sequentially trains weak learners that focus on mistakes from previous models, achieving state-of-the-art results.

**Answer:** Use GradientBoostingClassifier for powerful ensemble learning.

**Example:**
```python
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.metrics import accuracy_score

# Create model
model = GradientBoostingClassifier(
    n_estimators=100,
    learning_rate=0.1,
    max_depth=3,
    random_state=42
)

# Train model
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"Accuracy: {accuracy:.4f}")

# Feature importance
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': model.feature_importances_
}).sort_values('Importance', ascending=False)
print(feature_importance.head(10))
```

---

## Model Evaluation

### Q36: How do you create a confusion matrix?
**Problem:** Accuracy alone doesn't tell you what types of errors your classifier is making (false positives vs false negatives).
Confusion matrix breaks down predictions by actual and predicted class, revealing exactly where your model is confused.

**Answer:** Use confusion_matrix from sklearn.metrics and visualize with seaborn.

**Example:**
```python
from sklearn.metrics import confusion_matrix
import seaborn as sns
import matplotlib.pyplot as plt

# Create confusion matrix
cm = confusion_matrix(y_test, y_pred)

# Visualize
plt.figure(figsize=(8, 6))
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
plt.title('Confusion Matrix')
plt.ylabel('Actual')
plt.xlabel('Predicted')
plt.show()

# Print metrics from confusion matrix
tn, fp, fn, tp = cm.ravel()
print(f"True Negatives: {tn}")
print(f"False Positives: {fp}")
print(f"False Negatives: {fn}")
print(f"True Positives: {tp}")
```

---

### Q37: How do you calculate precision, recall, and F1-score?
**Problem:** Different applications care about different types of errors - medical diagnosis needs high recall, spam filtering needs high precision.
These metrics let you evaluate models based on what matters for your specific use case, beyond simple accuracy.

**Answer:** Use precision_score, recall_score, f1_score from sklearn.metrics.

**Example:**
```python
from sklearn.metrics import precision_score, recall_score, f1_score, accuracy_score

# Calculate metrics
accuracy = accuracy_score(y_test, y_pred)
precision = precision_score(y_test, y_pred, average='weighted')
recall = recall_score(y_test, y_pred, average='weighted')
f1 = f1_score(y_test, y_pred, average='weighted')

print(f"Accuracy:  {accuracy:.4f}")
print(f"Precision: {precision:.4f}")
print(f"Recall:    {recall:.4f}")
print(f"F1-Score:  {f1:.4f}")

# For binary classification
print("\nBinary Classification:")
print(f"Precision: {precision_score(y_test, y_pred):.4f}")
print(f"Recall:    {recall_score(y_test, y_pred):.4f}")
print(f"F1-Score:  {f1_score(y_test, y_pred):.4f}")
```

---

### Q38: How do you generate a classification report?
**Problem:** Manually calculating multiple metrics for each class is tedious and error-prone.
Classification report provides a comprehensive view of precision, recall, F1-score, and support for all classes in one formatted table.

**Answer:** Use classification_report for comprehensive metrics.

**Example:**
```python
from sklearn.metrics import classification_report

# Generate report
report = classification_report(y_test, y_pred)
print(report)

# Get report as dictionary
report_dict = classification_report(y_test, y_pred, output_dict=True)
print("\nPer-class metrics:")
for label, metrics in report_dict.items():
    if label not in ['accuracy', 'macro avg', 'weighted avg']:
        print(f"Class {label}: Precision={metrics['precision']:.3f}, Recall={metrics['recall']:.3f}")
```

---

### Q39: How do you plot an ROC curve?
**Problem:** Binary classifiers use thresholds to make decisions, but how do you choose the right threshold and evaluate overall performance?
ROC curve shows the tradeoff between true positive rate and false positive rate across all possible thresholds.

**Answer:** Use roc_curve and roc_auc_score to create ROC curve.

**Example:**
```python
from sklearn.metrics import roc_curve, roc_auc_score
import matplotlib.pyplot as plt

# Get prediction probabilities
y_proba = model.predict_proba(X_test)[:, 1]

# Calculate ROC curve
fpr, tpr, thresholds = roc_curve(y_test, y_proba)
auc_score = roc_auc_score(y_test, y_proba)

# Plot ROC curve
plt.figure(figsize=(8, 6))
plt.plot(fpr, tpr, label=f'ROC Curve (AUC = {auc_score:.3f})')
plt.plot([0, 1], [0, 1], 'k--', label='Random Classifier')
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve')
plt.legend()
plt.grid(True)
plt.show()

print(f"AUC Score: {auc_score:.4f}")
```

---

### Q40: How do you plot a Precision-Recall curve?
**Problem:** For imbalanced datasets, ROC curves can be overly optimistic and not reflect performance on the minority class.
Precision-Recall curves focus on the positive class, better revealing model performance when one class is rare.

**Answer:** Use precision_recall_curve for imbalanced datasets.

**Example:**
```python
from sklearn.metrics import precision_recall_curve, average_precision_score
import matplotlib.pyplot as plt

# Get prediction probabilities
y_proba = model.predict_proba(X_test)[:, 1]

# Calculate precision-recall curve
precision, recall, thresholds = precision_recall_curve(y_test, y_proba)
ap_score = average_precision_score(y_test, y_proba)

# Plot
plt.figure(figsize=(8, 6))
plt.plot(recall, precision, label=f'PR Curve (AP = {ap_score:.3f})')
plt.xlabel('Recall')
plt.ylabel('Precision')
plt.title('Precision-Recall Curve')
plt.legend()
plt.grid(True)
plt.show()

print(f"Average Precision: {ap_score:.4f}")
```

---

### Q41: How do you perform k-fold cross-validation?
**Problem:** A single train-test split might not represent model performance - you could get lucky or unlucky with the split.
Cross-validation tests the model on multiple different data splits, providing more reliable estimates of generalization performance.

**Answer:** Use cross_val_score for robust model evaluation.

**Example:**
```python
from sklearn.model_selection import cross_val_score
from sklearn.linear_model import LogisticRegression

# Create model
model = LogisticRegression(random_state=42)

# Perform 5-fold cross-validation
cv_scores = cross_val_score(model, X_train, y_train, cv=5, scoring='accuracy')

print(f"Cross-validation scores: {cv_scores}")
print(f"Mean CV Score: {cv_scores.mean():.4f}")
print(f"Std CV Score: {cv_scores.std():.4f}")

# Different scoring metrics
cv_precision = cross_val_score(model, X_train, y_train, cv=5, scoring='precision_weighted')
cv_recall = cross_val_score(model, X_train, y_train, cv=5, scoring='recall_weighted')

print(f"Mean Precision: {cv_precision.mean():.4f}")
print(f"Mean Recall: {cv_recall.mean():.4f}")
```

---

### Q42: How do you use cross_validate for multiple metrics?
**Problem:** You often want to evaluate multiple metrics simultaneously, and running cross-validation separately for each is inefficient.
This function runs cross-validation once and computes all specified metrics, saving computation time and providing comprehensive results.

**Answer:** Use cross_validate to evaluate multiple metrics simultaneously.

**Example:**
```python
from sklearn.model_selection import cross_validate
from sklearn.ensemble import RandomForestClassifier

# Create model
model = RandomForestClassifier(n_estimators=100, random_state=42)

# Define multiple scoring metrics
scoring = ['accuracy', 'precision_weighted', 'recall_weighted', 'f1_weighted']

# Perform cross-validation
cv_results = cross_validate(
    model, X_train, y_train,
    cv=5,
    scoring=scoring,
    return_train_score=True
)

# Display results
for metric in scoring:
    train_scores = cv_results[f'train_{metric}']
    test_scores = cv_results[f'test_{metric}']
    print(f"{metric}:")
    print(f"  Train: {train_scores.mean():.4f} (+/- {train_scores.std():.4f})")
    print(f"  Test:  {test_scores.mean():.4f} (+/- {test_scores.std():.4f})")
```

---

### Q43: How do you calculate Mean Absolute Error (MAE) for regression?
**Problem:** Different error metrics emphasize different aspects of regression performance (sensitivity to outliers, interpretability, scale).
MAE gives average prediction error in original units, RMSE penalizes large errors more, and R² shows proportion of variance explained.

**Answer:** Use mean_absolute_error from sklearn.metrics.

**Example:**
```python
from sklearn.metrics import mean_absolute_error, mean_squared_error, r2_score
import numpy as np

# Make predictions
y_pred = model.predict(X_test)

# Calculate metrics
mae = mean_absolute_error(y_test, y_pred)
mse = mean_squared_error(y_test, y_pred)
rmse = np.sqrt(mse)
r2 = r2_score(y_test, y_pred)

print(f"MAE:  {mae:.4f}")
print(f"MSE:  {mse:.4f}")
print(f"RMSE: {rmse:.4f}")
print(f"R² Score: {r2:.4f}")

# Mean Absolute Percentage Error (MAPE)
mape = np.mean(np.abs((y_test - y_pred) / y_test)) * 100
print(f"MAPE: {mape:.2f}%")
```

---

### Q44: How do you visualize actual vs predicted values?
**Problem:** Summary statistics don't reveal systematic problems like consistent over/under-prediction or heteroscedasticity.
Visual plots show patterns in prediction errors that indicate model problems requiring attention.

**Answer:** Create scatter plots to compare predictions with actual values.

**Example:**
```python
import matplotlib.pyplot as plt
import numpy as np

# Make predictions
y_pred = model.predict(X_test)

# Scatter plot
plt.figure(figsize=(10, 6))
plt.scatter(y_test, y_pred, alpha=0.5)
plt.plot([y_test.min(), y_test.max()], [y_test.min(), y_test.max()], 'r--', lw=2)
plt.xlabel('Actual Values')
plt.ylabel('Predicted Values')
plt.title('Actual vs Predicted Values')
plt.grid(True)
plt.show()

# Residual plot
residuals = y_test - y_pred
plt.figure(figsize=(10, 6))
plt.scatter(y_pred, residuals, alpha=0.5)
plt.axhline(y=0, color='r', linestyle='--')
plt.xlabel('Predicted Values')
plt.ylabel('Residuals')
plt.title('Residual Plot')
plt.grid(True)
plt.show()
```

---

### Q45: How do you evaluate model performance with learning curves?
**Problem:** Is your model underfitting (high bias), overfitting (high variance), or do you need more training data?
Learning curves show how training and validation performance change with dataset size, diagnosing bias-variance tradeoff issues.

**Answer:** Use learning_curve to visualize bias-variance tradeoff.

**Example:**
```python
from sklearn.model_selection import learning_curve
import numpy as np
import matplotlib.pyplot as plt

# Generate learning curve data
train_sizes, train_scores, val_scores = learning_curve(
    model, X_train, y_train,
    train_sizes=np.linspace(0.1, 1.0, 10),
    cv=5,
    scoring='accuracy',
    n_jobs=-1
)

# Calculate mean and std
train_mean = train_scores.mean(axis=1)
train_std = train_scores.std(axis=1)
val_mean = val_scores.mean(axis=1)
val_std = val_scores.std(axis=1)

# Plot learning curves
plt.figure(figsize=(10, 6))
plt.plot(train_sizes, train_mean, label='Training Score')
plt.plot(train_sizes, val_mean, label='Validation Score')
plt.fill_between(train_sizes, train_mean - train_std, train_mean + train_std, alpha=0.1)
plt.fill_between(train_sizes, val_mean - val_std, val_mean + val_std, alpha=0.1)
plt.xlabel('Training Set Size')
plt.ylabel('Accuracy')
plt.title('Learning Curves')
plt.legend()
plt.grid(True)
plt.show()
```

---

## Model Optimization

### Q46: How do you perform Grid Search for hyperparameter tuning?
**Problem:** ML models have many hyperparameters, and manually testing combinations is time-consuming and likely to miss optimal settings.
Grid Search systematically tries all specified combinations, finding the best hyperparameters through exhaustive search.

**Answer:** Use GridSearchCV to exhaustively search parameter combinations.

**Example:**
```python
from sklearn.model_selection import GridSearchCV
from sklearn.ensemble import RandomForestClassifier

# Define parameter grid
param_grid = {
    'n_estimators': [50, 100, 200],
    'max_depth': [5, 10, 15, None],
    'min_samples_split': [2, 5, 10],
    'min_samples_leaf': [1, 2, 4]
}

# Create model
rf = RandomForestClassifier(random_state=42)

# Create Grid Search
grid_search = GridSearchCV(
    estimator=rf,
    param_grid=param_grid,
    cv=5,
    scoring='accuracy',
    n_jobs=-1,
    verbose=2
)

# Fit Grid Search
grid_search.fit(X_train, y_train)

# Best parameters and score
print(f"Best Parameters: {grid_search.best_params_}")
print(f"Best CV Score: {grid_search.best_score_:.4f}")

# Test best model
best_model = grid_search.best_estimator_
test_score = best_model.score(X_test, y_test)
print(f"Test Score: {test_score:.4f}")
```

---

### Q47: How do you perform Random Search for hyperparameter tuning?
**Problem:** Grid Search with many hyperparameters becomes computationally expensive (searches grow exponentially with parameters).
Random Search samples random combinations, finding good hyperparameters much faster than grid search for large search spaces.

**Answer:** Use RandomizedSearchCV for faster hyperparameter optimization.

**Example:**
```python
from sklearn.model_selection import RandomizedSearchCV
from sklearn.ensemble import RandomForestClassifier
from scipy.stats import randint, uniform

# Define parameter distributions
param_distributions = {
    'n_estimators': randint(50, 300),
    'max_depth': [5, 10, 15, 20, None],
    'min_samples_split': randint(2, 20),
    'min_samples_leaf': randint(1, 10),
    'max_features': ['sqrt', 'log2', None]
}

# Create model
rf = RandomForestClassifier(random_state=42)

# Create Random Search
random_search = RandomizedSearchCV(
    estimator=rf,
    param_distributions=param_distributions,
    n_iter=50,  # Number of random combinations to try
    cv=5,
    scoring='accuracy',
    n_jobs=-1,
    random_state=42,
    verbose=2
)

# Fit Random Search
random_search.fit(X_train, y_train)

# Best parameters
print(f"Best Parameters: {random_search.best_params_}")
print(f"Best CV Score: {random_search.best_score_:.4f}")
```

---

### Q48: How do you use Pipeline for streamlined preprocessing and modeling?
**Problem:** Applying preprocessing steps manually to train and test data is error-prone and can lead to data leakage.
Pipelines ensure preprocessing steps are fit only on training data and consistently applied to new data, preventing leakage.

**Answer:** Use Pipeline to chain preprocessing steps with model training.

**Example:**
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.model_selection import cross_val_score

# Create pipeline
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', LogisticRegression(random_state=42))
])

# Train pipeline
pipeline.fit(X_train, y_train)

# Make predictions
y_pred = pipeline.predict(X_test)

# Cross-validation
cv_scores = cross_val_score(pipeline, X_train, y_train, cv=5)
print(f"CV Scores: {cv_scores}")
print(f"Mean CV Score: {cv_scores.mean():.4f}")

# Access individual steps
scaler = pipeline.named_steps['scaler']
classifier = pipeline.named_steps['classifier']
print(f"Classifier coefficients: {classifier.coef_}")
```

---

### Q49: How do you combine Pipeline with GridSearchCV?
**Problem:** You want to tune both preprocessing parameters and model hyperparameters together for optimal performance.
Combining Pipeline with GridSearch optimizes the entire workflow, from feature scaling through to model parameters.

**Answer:** Use GridSearchCV with Pipeline for comprehensive optimization.

**Example:**
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import GridSearchCV

# Create pipeline
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', RandomForestClassifier(random_state=42))
])

# Define parameter grid (use 'step__parameter' format)
param_grid = {
    'classifier__n_estimators': [50, 100, 200],
    'classifier__max_depth': [5, 10, None],
    'classifier__min_samples_split': [2, 5, 10]
}

# Create Grid Search
grid_search = GridSearchCV(
    pipeline,
    param_grid=param_grid,
    cv=5,
    scoring='accuracy',
    n_jobs=-1
)

# Fit
grid_search.fit(X_train, y_train)

# Results
print(f"Best Parameters: {grid_search.best_params_}")
print(f"Best Score: {grid_search.best_score_:.4f}")
print(f"Test Score: {grid_search.score(X_test, y_test):.4f}")
```

---

### Q50: How do you save and load a trained model?
**Problem:** After training a model, you need to deploy it for making predictions without retraining every time.
Saving trained models allows you to reuse them in production environments, ensuring consistent predictions over time.

**Answer:** Use joblib or pickle to save and load models.

**Example:**
```python
import joblib
import pickle

# Train a model
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Method 1: Using joblib (recommended for sklearn models)
joblib.dump(model, 'model.joblib')
loaded_model = joblib.load('model.joblib')

# Method 2: Using pickle
with open('model.pkl', 'wb') as f:
    pickle.dump(model, f)

with open('model.pkl', 'rb') as f:
    loaded_model = pickle.load(f)

# Verify loaded model
predictions = loaded_model.predict(X_test)
accuracy = (predictions == y_test).mean()
print(f"Loaded model accuracy: {accuracy:.4f}")

# Save entire pipeline
pipeline = Pipeline([
    ('scaler', StandardScaler()),
    ('classifier', model)
])
pipeline.fit(X_train, y_train)
joblib.dump(pipeline, 'pipeline.joblib')
```

---

---

## Advanced Techniques & Ensemble Methods

### Q51: How do you use Voting Classifier for ensemble learning?
**Problem:** Different models capture different patterns, and using just one might miss important signals in your data.
Voting Classifier combines predictions from multiple models, leveraging diverse learning strategies to improve overall performance.

**Answer:** Combine multiple models using VotingClassifier for improved predictions.

**Example:**
```python
from sklearn.ensemble import VotingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.metrics import accuracy_score

# Create individual models
lr = LogisticRegression(random_state=42)
dt = DecisionTreeClassifier(random_state=42)
svm = SVC(probability=True, random_state=42)

# Create voting classifier
voting_clf = VotingClassifier(
    estimators=[('lr', lr), ('dt', dt), ('svm', svm)],
    voting='soft'  # 'hard' for majority voting, 'soft' for weighted average
)

# Train
voting_clf.fit(X_train, y_train)

# Predictions
y_pred = voting_clf.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"Voting Classifier Accuracy: {accuracy:.4f}")

# Compare with individual models
for name, model in voting_clf.named_estimators_.items():
    model_pred = model.predict(X_test)
    print(f"{name} Accuracy: {accuracy_score(y_test, model_pred):.4f}")
```

---

### Q52: How do you implement Stacking for model ensembling?
**Problem:** Simple voting doesn't optimally combine base model predictions - some models might be better at certain patterns.
Stacking trains a meta-model to learn the best way to combine base model predictions, often outperforming simple voting.

**Answer:** Use StackingClassifier to combine multiple models with a meta-learner.

**Example:**
```python
from sklearn.ensemble import StackingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.tree import DecisionTreeClassifier
from sklearn.svm import SVC
from sklearn.ensemble import RandomForestClassifier

# Base learners
estimators = [
    ('rf', RandomForestClassifier(n_estimators=100, random_state=42)),
    ('dt', DecisionTreeClassifier(random_state=42)),
    ('svm', SVC(probability=True, random_state=42))
]

# Meta-learner
meta_learner = LogisticRegression()

# Create stacking classifier
stacking_clf = StackingClassifier(
    estimators=estimators,
    final_estimator=meta_learner,
    cv=5
)

# Train
stacking_clf.fit(X_train, y_train)

# Evaluate
accuracy = stacking_clf.score(X_test, y_test)
print(f"Stacking Classifier Accuracy: {accuracy:.4f}")
```

---

### Q53: How do you use AdaBoost for boosting?
**Problem:** Weak learners alone perform poorly, but you want to combine them effectively without random forest's overhead.
AdaBoost sequentially focuses on misclassified examples, turning weak learners into strong classifiers through adaptive weighting.

**Answer:** Use AdaBoostClassifier to sequentially train weak learners.

**Example:**
```python
from sklearn.ensemble import AdaBoostClassifier
from sklearn.tree import DecisionTreeClassifier
from sklearn.metrics import accuracy_score

# Create base estimator
base_estimator = DecisionTreeClassifier(max_depth=1)

# Create AdaBoost classifier
ada_clf = AdaBoostClassifier(
    base_estimator=base_estimator,
    n_estimators=100,
    learning_rate=1.0,
    random_state=42
)

# Train
ada_clf.fit(X_train, y_train)

# Predictions
y_pred = ada_clf.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
print(f"AdaBoost Accuracy: {accuracy:.4f}")

# Feature importance
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': ada_clf.feature_importances_
}).sort_values('Importance', ascending=False)
print(feature_importance.head())
```

---

### Q54: How do you use XGBoost with scikit-learn API?
**Problem:** You need state-of-the-art performance but scikit-learn's Gradient Boosting can be slow and less powerful.
XGBoost provides faster training, better regularization, and often achieves top results in machine learning competitions.

**Answer:** Install xgboost and use XGBClassifier/XGBRegressor.

**Example:**
```python
# Install: pip install xgboost
from xgboost import XGBClassifier
from sklearn.metrics import accuracy_score, classification_report

# Create XGBoost classifier
xgb_clf = XGBClassifier(
    n_estimators=100,
    max_depth=5,
    learning_rate=0.1,
    subsample=0.8,
    colsample_bytree=0.8,
    random_state=42
)

# Train
xgb_clf.fit(X_train, y_train)

# Predictions
y_pred = xgb_clf.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"XGBoost Accuracy: {accuracy:.4f}")
print("\nClassification Report:")
print(classification_report(y_test, y_pred))

# Feature importance
import matplotlib.pyplot as plt
xgb_clf.feature_importances_
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': xgb_clf.feature_importances_
}).sort_values('Importance', ascending=False)

plt.figure(figsize=(10, 6))
plt.barh(feature_importance['Feature'][:10], feature_importance['Importance'][:10])
plt.xlabel('Importance')
plt.title('Top 10 Feature Importances - XGBoost')
plt.gca().invert_yaxis()
plt.show()
```

---

### Q55: How do you use LightGBM for fast gradient boosting?
**Problem:** Training time is critical for your application, and you need efficient gradient boosting for large datasets.
LightGBM uses novel techniques (leaf-wise growth, histogram-based learning) to train faster than XGBoost while maintaining accuracy.

**Answer:** Install lightgbm and use LGBMClassifier/LGBMRegressor.

**Example:**
```python
# Install: pip install lightgbm
from lightgbm import LGBMClassifier
from sklearn.metrics import accuracy_score

# Create LightGBM classifier
lgbm_clf = LGBMClassifier(
    n_estimators=100,
    max_depth=5,
    learning_rate=0.1,
    num_leaves=31,
    random_state=42,
    verbose=-1
)

# Train
lgbm_clf.fit(X_train, y_train)

# Predictions
y_pred = lgbm_clf.predict(X_test)

# Evaluate
accuracy = accuracy_score(y_test, y_pred)
print(f"LightGBM Accuracy: {accuracy:.4f}")

# Feature importance
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': lgbm_clf.feature_importances_
}).sort_values('Importance', ascending=False)
print(feature_importance.head(10))
```

---

### Q56: How do you perform Stratified K-Fold Cross-Validation?
**Problem:** Regular cross-validation might create folds with very different class distributions, leading to unreliable estimates.
Stratified K-Fold ensures each fold has the same class distribution as the full dataset, providing more stable performance estimates.

**Answer:** Use StratifiedKFold to maintain class distribution in each fold.

**Example:**
```python
from sklearn.model_selection import StratifiedKFold, cross_val_score
from sklearn.ensemble import RandomForestClassifier
import numpy as np

# Create model
model = RandomForestClassifier(n_estimators=100, random_state=42)

# Create stratified k-fold
skf = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

# Perform cross-validation
cv_scores = cross_val_score(model, X_train, y_train, cv=skf, scoring='accuracy')

print(f"Stratified K-Fold CV Scores: {cv_scores}")
print(f"Mean: {cv_scores.mean():.4f}")
print(f"Std: {cv_scores.std():.4f}")

# Manual fold iteration
for fold, (train_idx, val_idx) in enumerate(skf.split(X_train, y_train), 1):
    X_fold_train, X_fold_val = X_train.iloc[train_idx], X_train.iloc[val_idx]
    y_fold_train, y_fold_val = y_train.iloc[train_idx], y_train.iloc[val_idx]

    model.fit(X_fold_train, y_fold_train)
    score = model.score(X_fold_val, y_fold_val)
    print(f"Fold {fold} Accuracy: {score:.4f}")
```

---

## Feature Importance & Interpretability

### Q57: How do you visualize feature importance?
**Problem:** Understanding which features drive predictions is crucial for model debugging, regulatory compliance, and business insights.
Feature importance rankings show which variables most influence predictions, guiding feature engineering and business strategy.

**Answer:** Extract and plot feature importances from tree-based models.

**Example:**
```python
from sklearn.ensemble import RandomForestClassifier
import matplotlib.pyplot as plt
import seaborn as sns

# Train model
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Get feature importances
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': model.feature_importances_
}).sort_values('Importance', ascending=False)

# Plot top 15 features
plt.figure(figsize=(10, 8))
sns.barplot(data=feature_importance.head(15), x='Importance', y='Feature')
plt.title('Top 15 Feature Importances')
plt.xlabel('Importance Score')
plt.tight_layout()
plt.show()

# Print percentage importance
feature_importance['Percentage'] = (feature_importance['Importance'] /
                                    feature_importance['Importance'].sum() * 100)
print(feature_importance.head(10))
```

---

### Q58: How do you use Permutation Importance?
**Problem:** Tree-based feature importance can be biased toward high-cardinality features and doesn't reflect true predictive power.
Permutation importance measures actual drop in performance when features are shuffled, providing more reliable importance scores.

**Answer:** Use permutation_importance to measure feature importance.

**Example:**
```python
from sklearn.inspection import permutation_importance
from sklearn.ensemble import RandomForestClassifier
import matplotlib.pyplot as plt

# Train model
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Calculate permutation importance
perm_importance = permutation_importance(
    model, X_test, y_test,
    n_repeats=10,
    random_state=42,
    n_jobs=-1
)

# Create dataframe
perm_importance_df = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': perm_importance.importances_mean,
    'Std': perm_importance.importances_std
}).sort_values('Importance', ascending=False)

# Plot
plt.figure(figsize=(10, 8))
plt.barh(perm_importance_df['Feature'][:15], perm_importance_df['Importance'][:15])
plt.xlabel('Permutation Importance')
plt.title('Top 15 Features - Permutation Importance')
plt.gca().invert_yaxis()
plt.tight_layout()
plt.show()

print(perm_importance_df.head(10))
```

---

### Q59: How do you use SHAP values for model interpretability?
**Problem:** Knowing which features are important overall doesn't explain individual predictions, critical for trust and debugging.
SHAP values explain how each feature contributes to each specific prediction, enabling instance-level model interpretation.

**Answer:** Use SHAP library to explain model predictions.

**Example:**
```python
# Install: pip install shap
import shap
from sklearn.ensemble import RandomForestClassifier

# Train model
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Create SHAP explainer
explainer = shap.TreeExplainer(model)
shap_values = explainer.shap_values(X_test)

# Summary plot (feature importance)
shap.summary_plot(shap_values[1], X_test, plot_type="bar")

# Detailed summary plot
shap.summary_plot(shap_values[1], X_test)

# Force plot for single prediction
shap.initjs()
shap.force_plot(
    explainer.expected_value[1],
    shap_values[1][0],
    X_test.iloc[0]
)

# Dependence plot
shap.dependence_plot("feature_name", shap_values[1], X_test)
```

---

### Q60: How do you use Recursive Feature Elimination (RFE)?
**Problem:** Including too many features degrades model performance, but you don't know which subset is optimal.
RFE systematically removes least important features, finding the optimal subset that maximizes model performance.

**Answer:** Use RFE to recursively remove features and select the best subset.

**Example:**
```python
from sklearn.feature_selection import RFE
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import accuracy_score

# Create model
model = RandomForestClassifier(n_estimators=100, random_state=42)

# Create RFE
rfe = RFE(estimator=model, n_features_to_select=10, step=1)

# Fit RFE
rfe.fit(X_train, y_train)

# Get selected features
selected_features = X_train.columns[rfe.support_]
print(f"Selected Features: {list(selected_features)}")

# Feature ranking
feature_ranking = pd.DataFrame({
    'Feature': X_train.columns,
    'Ranking': rfe.ranking_
}).sort_values('Ranking')
print(feature_ranking.head(15))

# Transform data
X_train_rfe = rfe.transform(X_train)
X_test_rfe = rfe.transform(X_test)

# Train model with selected features
model.fit(X_train_rfe, y_train)
y_pred = model.predict(X_test_rfe)
print(f"Accuracy with {len(selected_features)} features: {accuracy_score(y_test, y_pred):.4f}")
```

---

## Class Imbalance Handling

### Q61: How do you use class weights to handle imbalanced data?
**Problem:** Imbalanced classes cause models to ignore minority class, but you can't always collect more minority samples.
Class weights penalize minority class errors more heavily during training, forcing the model to learn both classes well.

**Answer:** Set class_weight parameter in classifiers to penalize minority class errors.

**Example:**
```python
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import classification_report
from collections import Counter

# Check class distribution
print(f"Class distribution: {Counter(y_train)}")

# Method 1: Automatic balancing
model_balanced = RandomForestClassifier(
    n_estimators=100,
    class_weight='balanced',
    random_state=42
)
model_balanced.fit(X_train, y_train)

# Method 2: Custom weights
class_weights = {0: 1, 1: 5}  # Give 5x weight to class 1
model_custom = RandomForestClassifier(
    n_estimators=100,
    class_weight=class_weights,
    random_state=42
)
model_custom.fit(X_train, y_train)

# Compare results
y_pred_balanced = model_balanced.predict(X_test)
print("Balanced Model:")
print(classification_report(y_test, y_pred_balanced))

y_pred_custom = model_custom.predict(X_test)
print("\nCustom Weights Model:")
print(classification_report(y_test, y_pred_custom))
```

---

### Q62: How do you use undersampling for imbalanced data?
**Problem:** Oversampling minority class (like SMOTE) might not be suitable, and you have plenty of majority class data.
Undersampling reduces majority class to match minority, creating balanced training data when computational resources are limited.

**Answer:** Use RandomUnderSampler to reduce majority class samples.

**Example:**
```python
from imblearn.under_sampling import RandomUnderSampler
from collections import Counter

# Check original distribution
print(f"Original: {Counter(y_train)}")

# Apply undersampling
rus = RandomUnderSampler(random_state=42)
X_train_resampled, y_train_resampled = rus.fit_resample(X_train, y_train)

print(f"After undersampling: {Counter(y_train_resampled)}")

# Train model
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train_resampled, y_train_resampled)

# Evaluate
y_pred = model.predict(X_test)
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred))
```

---

### Q63: How do you combine SMOTE with Tomek Links?
**Problem:** SMOTE can create synthetic samples in noisy regions, and undersampling might remove important majority samples.
SMOTETomek combines both methods and cleans up overlapping samples, improving decision boundary clarity.

**Answer:** Use SMOTETomek to oversample minority and clean overlapping samples.

**Example:**
```python
from imblearn.combine import SMOTETomek
from collections import Counter

# Check original distribution
print(f"Original: {Counter(y_train)}")

# Apply SMOTE + Tomek Links
smote_tomek = SMOTETomek(random_state=42)
X_train_resampled, y_train_resampled = smote_tomek.fit_resample(X_train, y_train)

print(f"After SMOTETomek: {Counter(y_train_resampled)}")

# Train model
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train_resampled, y_train_resampled)

# Evaluate
from sklearn.metrics import classification_report
y_pred = model.predict(X_test)
print(classification_report(y_test, y_pred))
```

---

### Q64: How do you adjust decision threshold for imbalanced classification?
**Problem:** Default 0.5 probability threshold assumes balanced classes and equal costs for false positives and false negatives.
Adjusting threshold lets you optimize for your specific business metric (precision, recall, or F1) based on class imbalance and error costs.

**Answer:** Use predict_proba and custom threshold instead of default 0.5.

**Example:**
```python
from sklearn.metrics import precision_recall_curve, f1_score
import matplotlib.pyplot as plt
import numpy as np

# Train model
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Get probabilities
y_proba = model.predict_proba(X_test)[:, 1]

# Test different thresholds
thresholds = np.arange(0.1, 0.9, 0.05)
f1_scores = []

for threshold in thresholds:
    y_pred_threshold = (y_proba >= threshold).astype(int)
    f1 = f1_score(y_test, y_pred_threshold)
    f1_scores.append(f1)

# Plot F1 scores
plt.figure(figsize=(10, 6))
plt.plot(thresholds, f1_scores, marker='o')
plt.xlabel('Threshold')
plt.ylabel('F1 Score')
plt.title('F1 Score vs Decision Threshold')
plt.grid(True)
plt.show()

# Best threshold
best_threshold = thresholds[np.argmax(f1_scores)]
print(f"Best Threshold: {best_threshold:.2f}")
print(f"Best F1 Score: {max(f1_scores):.4f}")

# Use best threshold
y_pred_best = (y_proba >= best_threshold).astype(int)
from sklearn.metrics import classification_report
print(classification_report(y_test, y_pred_best))
```

---

## Model Deployment & Production

### Q65: How do you create a complete ML pipeline for production?
**Problem:** Production models need consistent preprocessing, but manually applying steps to new data causes errors and data leakage.
Production pipelines bundle all preprocessing and modeling into one object, ensuring consistent transformation of new data.

**Answer:** Combine preprocessing, feature engineering, and model in a single pipeline.

**Example:**
```python
from sklearn.pipeline import Pipeline
from sklearn.preprocessing import StandardScaler, OneHotEncoder
from sklearn.compose import ColumnTransformer
from sklearn.ensemble import RandomForestClassifier
from sklearn.impute import SimpleImputer

# Define numerical and categorical features
numerical_features = ['age', 'income', 'credit_score']
categorical_features = ['gender', 'occupation', 'city']

# Numerical pipeline
numerical_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', StandardScaler())
])

# Categorical pipeline
categorical_pipeline = Pipeline([
    ('imputer', SimpleImputer(strategy='constant', fill_value='missing')),
    ('onehot', OneHotEncoder(handle_unknown='ignore', drop='first'))
])

# Combine pipelines
preprocessor = ColumnTransformer([
    ('num', numerical_pipeline, numerical_features),
    ('cat', categorical_pipeline, categorical_features)
])

# Complete pipeline
complete_pipeline = Pipeline([
    ('preprocessor', preprocessor),
    ('classifier', RandomForestClassifier(n_estimators=100, random_state=42))
])

# Train
complete_pipeline.fit(X_train, y_train)

# Predict
y_pred = complete_pipeline.predict(X_test)

# Save pipeline
import joblib
joblib.dump(complete_pipeline, 'ml_pipeline.joblib')

# Load and use
loaded_pipeline = joblib.load('ml_pipeline.joblib')
predictions = loaded_pipeline.predict(X_test)
print(f"Accuracy: {(predictions == y_test).mean():.4f}")
```

---

### Q66: How do you version control your ML models?
**Problem:** As models evolve, you lose track of which model is in production, when it was trained, and its performance metrics.
Model versioning tracks every model iteration with metadata, enabling rollback, comparison, and audit trails.

**Answer:** Save models with version numbers and metadata.

**Example:**
```python
import joblib
import json
from datetime import datetime
from sklearn.metrics import accuracy_score, f1_score

# Train model
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Calculate metrics
y_pred = model.predict(X_test)
accuracy = accuracy_score(y_test, y_pred)
f1 = f1_score(y_test, y_pred, average='weighted')

# Create metadata
metadata = {
    'model_name': 'RandomForestClassifier',
    'version': '1.0.0',
    'created_at': datetime.now().isoformat(),
    'hyperparameters': model.get_params(),
    'metrics': {
        'accuracy': float(accuracy),
        'f1_score': float(f1)
    },
    'training_samples': len(X_train),
    'features': list(X_train.columns)
}

# Save model
version = metadata['version']
model_filename = f'model_v{version}.joblib'
metadata_filename = f'model_v{version}_metadata.json'

joblib.dump(model, model_filename)

with open(metadata_filename, 'w') as f:
    json.dump(metadata, f, indent=2)

print(f"Model saved: {model_filename}")
print(f"Metadata saved: {metadata_filename}")

# Load model with metadata
loaded_model = joblib.load(model_filename)
with open(metadata_filename, 'r') as f:
    loaded_metadata = json.load(f)

print(f"\nLoaded model version: {loaded_metadata['version']}")
print(f"Model accuracy: {loaded_metadata['metrics']['accuracy']:.4f}")
```

---

### Q67: How do you create a prediction function for API deployment?
**Problem:** Deploying models requires consistent interfaces for receiving data, preprocessing, and returning predictions.
A prediction wrapper class standardizes the interface, handles errors gracefully, and validates inputs before prediction.

**Answer:** Create a reusable function that handles preprocessing and prediction.

**Example:**
```python
import joblib
import pandas as pd
import numpy as np

class ModelPredictor:
    def __init__(self, model_path):
        """Initialize predictor with trained model."""
        self.model = joblib.load(model_path)
        self.feature_names = self.model.feature_names_in_

    def preprocess(self, data):
        """Preprocess input data."""
        # Convert to DataFrame if dict
        if isinstance(data, dict):
            data = pd.DataFrame([data])

        # Ensure all required features are present
        missing_features = set(self.feature_names) - set(data.columns)
        if missing_features:
            raise ValueError(f"Missing features: {missing_features}")

        # Select and order features
        data = data[self.feature_names]

        return data

    def predict(self, data):
        """Make predictions."""
        processed_data = self.preprocess(data)
        predictions = self.model.predict(processed_data)
        return predictions.tolist()

    def predict_proba(self, data):
        """Get prediction probabilities."""
        processed_data = self.preprocess(data)
        probabilities = self.model.predict_proba(processed_data)
        return probabilities.tolist()

# Usage example
predictor = ModelPredictor('model.joblib')

# Single prediction
sample_data = {
    'feature1': 25,
    'feature2': 50000,
    'feature3': 3.5
}

prediction = predictor.predict(sample_data)
probability = predictor.predict_proba(sample_data)

print(f"Prediction: {prediction}")
print(f"Probability: {probability}")

# Batch prediction
batch_data = pd.DataFrame({
    'feature1': [25, 30, 35],
    'feature2': [50000, 60000, 70000],
    'feature3': [3.5, 4.0, 4.5]
})

batch_predictions = predictor.predict(batch_data)
print(f"Batch Predictions: {batch_predictions}")
```

---

### Q68: How do you implement model monitoring and logging?
**Problem:** Production models can fail silently, make low-confidence predictions, or drift without anyone noticing.
Monitoring logs every prediction with metadata, alerts on anomalies, and tracks confidence scores for ongoing model health.

**Answer:** Track predictions, errors, and performance metrics.

**Example:**
```python
import logging
import json
from datetime import datetime
import pandas as pd

# Configure logging
logging.basicConfig(
    filename='model_predictions.log',
    level=logging.INFO,
    format='%(asctime)s - %(levelname)s - %(message)s'
)

class MonitoredPredictor:
    def __init__(self, model, threshold_confidence=0.6):
        self.model = model
        self.threshold_confidence = threshold_confidence
        self.predictions_log = []

    def predict_with_monitoring(self, X, request_id=None):
        """Make prediction with monitoring."""
        try:
            # Get predictions and probabilities
            prediction = self.model.predict(X)
            probabilities = self.model.predict_proba(X)
            confidence = probabilities.max(axis=1)

            # Log prediction
            log_entry = {
                'timestamp': datetime.now().isoformat(),
                'request_id': request_id,
                'prediction': prediction.tolist(),
                'confidence': confidence.tolist(),
                'low_confidence': (confidence < self.threshold_confidence).any()
            }

            # Store log
            self.predictions_log.append(log_entry)
            logging.info(json.dumps(log_entry))

            # Alert if low confidence
            if log_entry['low_confidence']:
                logging.warning(f"Low confidence prediction: {log_entry}")

            return {
                'prediction': prediction,
                'confidence': confidence,
                'status': 'success'
            }

        except Exception as e:
            error_log = {
                'timestamp': datetime.now().isoformat(),
                'request_id': request_id,
                'error': str(e),
                'status': 'error'
            }
            logging.error(json.dumps(error_log))
            return error_log

    def get_monitoring_stats(self):
        """Get monitoring statistics."""
        df = pd.DataFrame(self.predictions_log)

        stats = {
            'total_predictions': len(df),
            'low_confidence_count': df['low_confidence'].sum(),
            'avg_confidence': float(df['confidence'].apply(lambda x: x[0]).mean()),
            'prediction_distribution': df['prediction'].apply(lambda x: x[0]).value_counts().to_dict()
        }

        return stats

# Usage
from sklearn.ensemble import RandomForestClassifier
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

monitored_predictor = MonitoredPredictor(model)

# Make predictions
result = monitored_predictor.predict_with_monitoring(X_test[:5], request_id='req_001')
print(result)

# Get statistics
stats = monitored_predictor.get_monitoring_stats()
print(f"\nMonitoring Stats:")
for key, value in stats.items():
    print(f"{key}: {value}")
```

---

### Q69: How do you handle data drift detection?
**Problem:** Data distributions change over time, making models trained on old data perform poorly on new data.
Data drift detection compares recent data to training data statistically, alerting you when retraining is needed.

**Answer:** Monitor feature distributions and detect changes over time.

**Example:**
```python
import numpy as np
from scipy import stats
import pandas as pd

class DataDriftDetector:
    def __init__(self, reference_data, threshold=0.05):
        """
        Initialize drift detector with reference data.
        threshold: p-value threshold for statistical tests
        """
        self.reference_data = reference_data
        self.threshold = threshold
        self.reference_stats = self._calculate_stats(reference_data)

    def _calculate_stats(self, data):
        """Calculate statistics for each feature."""
        stats_dict = {}
        for col in data.columns:
            stats_dict[col] = {
                'mean': data[col].mean(),
                'std': data[col].std(),
                'min': data[col].min(),
                'max': data[col].max(),
                'median': data[col].median()
            }
        return stats_dict

    def detect_drift(self, new_data):
        """Detect drift in new data."""
        drift_report = {}

        for col in new_data.columns:
            # Kolmogorov-Smirnov test
            ks_statistic, p_value = stats.ks_2samp(
                self.reference_data[col],
                new_data[col]
            )

            # Check if drift detected
            is_drift = p_value < self.threshold

            drift_report[col] = {
                'ks_statistic': float(ks_statistic),
                'p_value': float(p_value),
                'drift_detected': is_drift,
                'reference_mean': self.reference_stats[col]['mean'],
                'new_mean': float(new_data[col].mean()),
                'mean_change_%': float(
                    (new_data[col].mean() - self.reference_stats[col]['mean']) /
                    self.reference_stats[col]['mean'] * 100
                )
            }

        return drift_report

    def print_drift_report(self, drift_report):
        """Print formatted drift report."""
        print("=" * 80)
        print("DATA DRIFT DETECTION REPORT")
        print("=" * 80)

        drift_features = [col for col, info in drift_report.items() if info['drift_detected']]

        print(f"\nTotal features analyzed: {len(drift_report)}")
        print(f"Features with drift: {len(drift_features)}")

        if drift_features:
            print("\nDRIFT DETECTED in following features:")
            for col in drift_features:
                info = drift_report[col]
                print(f"\n{col}:")
                print(f"  P-value: {info['p_value']:.6f}")
                print(f"  Reference mean: {info['reference_mean']:.4f}")
                print(f"  New mean: {info['new_mean']:.4f}")
                print(f"  Change: {info['mean_change_%']:.2f}%")
        else:
            print("\nNo significant drift detected.")

# Usage example
# Training data as reference
detector = DataDriftDetector(X_train, threshold=0.05)

# Check for drift in new data
drift_report = detector.detect_drift(X_test)
detector.print_drift_report(drift_report)

# Check specific time period
# new_data = X_test[X_test.index > '2024-01-01']
# drift_report = detector.detect_drift(new_data)
```

---

### Q70: How do you create a simple FastAPI endpoint for model serving?
**Problem:** Models need to be accessible via HTTP API for integration with applications, but building APIs is complex.
FastAPI provides a simple framework to wrap models in REST APIs with automatic documentation and validation.

**Answer:** Use FastAPI to create RESTful API for model predictions.

**Example:**
```python
# Install: pip install fastapi uvicorn
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel
import joblib
import pandas as pd
import numpy as np
from typing import List

# Initialize FastAPI app
app = FastAPI(title="ML Model API", version="1.0.0")

# Load model at startup
model = joblib.load('model.joblib')

# Define request/response models
class PredictionRequest(BaseModel):
    features: List[float]
    feature_names: List[str] = None

class PredictionResponse(BaseModel):
    prediction: int
    probability: List[float]
    confidence: float

class BatchPredictionRequest(BaseModel):
    data: List[List[float]]
    feature_names: List[str] = None

# Health check endpoint
@app.get("/")
def root():
    return {"message": "ML Model API is running", "status": "healthy"}

# Single prediction endpoint
@app.post("/predict", response_model=PredictionResponse)
def predict(request: PredictionRequest):
    try:
        # Convert to DataFrame
        if request.feature_names:
            data = pd.DataFrame([request.features], columns=request.feature_names)
        else:
            data = pd.DataFrame([request.features])

        # Make prediction
        prediction = model.predict(data)[0]
        probabilities = model.predict_proba(data)[0]
        confidence = float(max(probabilities))

        return PredictionResponse(
            prediction=int(prediction),
            probability=probabilities.tolist(),
            confidence=confidence
        )

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# Batch prediction endpoint
@app.post("/predict/batch")
def predict_batch(request: BatchPredictionRequest):
    try:
        # Convert to DataFrame
        if request.feature_names:
            data = pd.DataFrame(request.data, columns=request.feature_names)
        else:
            data = pd.DataFrame(request.data)

        # Make predictions
        predictions = model.predict(data)
        probabilities = model.predict_proba(data)

        return {
            "predictions": predictions.tolist(),
            "probabilities": probabilities.tolist(),
            "count": len(predictions)
        }

    except Exception as e:
        raise HTTPException(status_code=500, detail=str(e))

# Model info endpoint
@app.get("/model/info")
def model_info():
    return {
        "model_type": type(model).__name__,
        "features": model.feature_names_in_.tolist() if hasattr(model, 'feature_names_in_') else None,
        "n_features": model.n_features_in_ if hasattr(model, 'n_features_in_') else None
    }

# Run with: uvicorn filename:app --reload
# Test with: http://localhost:8000/docs
```

---

## Complete Real-World Projects

### Q71: Complete Binary Classification Project - Customer Churn Prediction
**Problem:** You need a complete example showing the full ML workflow from raw data to deployed model.
This end-to-end project demonstrates best practices for every stage: EDA, feature engineering, model selection, evaluation, and saving.

**Answer:** End-to-end project from data loading to model deployment.

**Example:**
```python
# Step 1: Import libraries
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, cross_val_score, GridSearchCV
from sklearn.preprocessing import StandardScaler, LabelEncoder
from sklearn.ensemble import RandomForestClassifier, GradientBoostingClassifier
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, confusion_matrix, roc_auc_score, roc_curve
import joblib

# Step 2: Load and explore data
# df = pd.read_csv('customer_churn.csv')
# For demo purposes, create sample data
np.random.seed(42)
n_samples = 1000

df = pd.DataFrame({
    'age': np.random.randint(18, 80, n_samples),
    'tenure': np.random.randint(0, 72, n_samples),
    'monthly_charges': np.random.uniform(20, 120, n_samples),
    'total_charges': np.random.uniform(100, 8000, n_samples),
    'contract_type': np.random.choice(['Month-to-month', 'One year', 'Two year'], n_samples),
    'payment_method': np.random.choice(['Electronic', 'Mailed', 'Bank transfer', 'Credit card'], n_samples),
    'churn': np.random.choice([0, 1], n_samples, p=[0.7, 0.3])
})

print("Dataset Shape:", df.shape)
print("\nFirst few rows:")
print(df.head())

print("\nDataset Info:")
print(df.info())

print("\nMissing Values:")
print(df.isnull().sum())

print("\nTarget Distribution:")
print(df['churn'].value_counts(normalize=True))

# Step 3: EDA
fig, axes = plt.subplots(2, 2, figsize=(15, 10))

# Age distribution by churn
sns.histplot(data=df, x='age', hue='churn', kde=True, ax=axes[0, 0])
axes[0, 0].set_title('Age Distribution by Churn')

# Monthly charges by churn
sns.boxplot(data=df, x='churn', y='monthly_charges', ax=axes[0, 1])
axes[0, 1].set_title('Monthly Charges by Churn')

# Contract type distribution
sns.countplot(data=df, x='contract_type', hue='churn', ax=axes[1, 0])
axes[1, 0].set_title('Contract Type Distribution')
axes[1, 0].tick_params(axis='x', rotation=45)

# Correlation heatmap
numerical_cols = df.select_dtypes(include=[np.number]).columns
correlation = df[numerical_cols].corr()
sns.heatmap(correlation, annot=True, cmap='coolwarm', ax=axes[1, 1])
axes[1, 1].set_title('Correlation Matrix')

plt.tight_layout()
plt.show()

# Step 4: Feature Engineering
# Encode categorical variables
le_contract = LabelEncoder()
le_payment = LabelEncoder()

df['contract_encoded'] = le_contract.fit_transform(df['contract_type'])
df['payment_encoded'] = le_payment.fit_transform(df['payment_method'])

# Create new features
df['charges_per_month'] = df['total_charges'] / (df['tenure'] + 1)
df['is_new_customer'] = (df['tenure'] < 12).astype(int)

# Step 5: Prepare data for modeling
feature_columns = ['age', 'tenure', 'monthly_charges', 'total_charges',
                   'contract_encoded', 'payment_encoded', 'charges_per_month',
                   'is_new_customer']

X = df[feature_columns]
y = df['churn']

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

print(f"\nTraining set size: {X_train.shape}")
print(f"Test set size: {X_test.shape}")

# Step 6: Scale features
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Step 7: Train multiple models
models = {
    'Logistic Regression': LogisticRegression(random_state=42, max_iter=1000),
    'Random Forest': RandomForestClassifier(n_estimators=100, random_state=42),
    'Gradient Boosting': GradientBoostingClassifier(n_estimators=100, random_state=42)
}

results = {}

for name, model in models.items():
    # Train model
    model.fit(X_train_scaled, y_train)

    # Cross-validation
    cv_scores = cross_val_score(model, X_train_scaled, y_train, cv=5, scoring='roc_auc')

    # Test predictions
    y_pred = model.predict(X_test_scaled)
    y_proba = model.predict_proba(X_test_scaled)[:, 1]

    # Calculate metrics
    auc_score = roc_auc_score(y_test, y_proba)

    results[name] = {
        'model': model,
        'cv_auc_mean': cv_scores.mean(),
        'cv_auc_std': cv_scores.std(),
        'test_auc': auc_score,
        'predictions': y_pred,
        'probabilities': y_proba
    }

    print(f"\n{name}:")
    print(f"  CV AUC: {cv_scores.mean():.4f} (+/- {cv_scores.std():.4f})")
    print(f"  Test AUC: {auc_score:.4f}")
    print(f"\nClassification Report:")
    print(classification_report(y_test, y_pred))

# Step 8: Select best model and tune hyperparameters
best_model_name = max(results, key=lambda x: results[x]['test_auc'])
print(f"\nBest Model: {best_model_name}")

# Hyperparameter tuning for best model
if best_model_name == 'Random Forest':
    param_grid = {
        'n_estimators': [100, 200],
        'max_depth': [10, 20, None],
        'min_samples_split': [2, 5]
    }

    grid_search = GridSearchCV(
        RandomForestClassifier(random_state=42),
        param_grid,
        cv=5,
        scoring='roc_auc',
        n_jobs=-1
    )

    grid_search.fit(X_train_scaled, y_train)
    best_model = grid_search.best_estimator_

    print(f"\nBest Hyperparameters: {grid_search.best_params_}")
    print(f"Best CV AUC: {grid_search.best_score_:.4f}")

# Step 9: Final evaluation
y_pred_final = best_model.predict(X_test_scaled)
y_proba_final = best_model.predict_proba(X_test_scaled)[:, 1]

# Confusion Matrix
cm = confusion_matrix(y_test, y_pred_final)
plt.figure(figsize=(8, 6))
sns.heatmap(cm, annot=True, fmt='d', cmap='Blues')
plt.title('Confusion Matrix - Best Model')
plt.ylabel('Actual')
plt.xlabel('Predicted')
plt.show()

# ROC Curve
fpr, tpr, thresholds = roc_curve(y_test, y_proba_final)
plt.figure(figsize=(8, 6))
plt.plot(fpr, tpr, label=f'ROC Curve (AUC = {roc_auc_score(y_test, y_proba_final):.3f})')
plt.plot([0, 1], [0, 1], 'k--')
plt.xlabel('False Positive Rate')
plt.ylabel('True Positive Rate')
plt.title('ROC Curve')
plt.legend()
plt.grid(True)
plt.show()

# Feature Importance
if hasattr(best_model, 'feature_importances_'):
    feature_importance = pd.DataFrame({
        'Feature': feature_columns,
        'Importance': best_model.feature_importances_
    }).sort_values('Importance', ascending=False)

    plt.figure(figsize=(10, 6))
    sns.barplot(data=feature_importance, x='Importance', y='Feature')
    plt.title('Feature Importance')
    plt.tight_layout()
    plt.show()

# Step 10: Save model
joblib.dump(best_model, 'churn_model.joblib')
joblib.dump(scaler, 'churn_scaler.joblib')

print("\nModel and scaler saved successfully!")
print(f"Final Test AUC: {roc_auc_score(y_test, y_proba_final):.4f}")
```

---

### Q72: Complete Regression Project - House Price Prediction
**Problem:** Regression projects have unique challenges like handling continuous targets, residual analysis, and price predictions.
This complete example shows regression-specific techniques: handling outliers, feature interactions, and performance visualization.

**Answer:** Full regression project with feature engineering and evaluation.

**Example:**
```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns
from sklearn.model_selection import train_test_split, cross_val_score
from sklearn.preprocessing import StandardScaler, RobustScaler
from sklearn.linear_model import LinearRegression, Ridge, Lasso
from sklearn.ensemble import RandomForestRegressor, GradientBoostingRegressor
from sklearn.metrics import mean_squared_error, r2_score, mean_absolute_error
import joblib

# Create sample dataset
np.random.seed(42)
n_samples = 1000

df = pd.DataFrame({
    'area_sqft': np.random.randint(500, 5000, n_samples),
    'bedrooms': np.random.randint(1, 6, n_samples),
    'bathrooms': np.random.randint(1, 4, n_samples),
    'age_years': np.random.randint(0, 50, n_samples),
    'distance_downtown': np.random.uniform(1, 30, n_samples),
    'crime_rate': np.random.uniform(0, 10, n_samples),
    'school_rating': np.random.uniform(1, 10, n_samples)
})

# Generate price based on features with some noise
df['price'] = (
    df['area_sqft'] * 200 +
    df['bedrooms'] * 50000 +
    df['bathrooms'] * 30000 -
    df['age_years'] * 5000 -
    df['distance_downtown'] * 10000 +
    df['school_rating'] * 20000 -
    df['crime_rate'] * 15000 +
    np.random.normal(0, 50000, n_samples)
)

print("Dataset Shape:", df.shape)
print("\nBasic Statistics:")
print(df.describe())

# EDA
fig, axes = plt.subplots(2, 2, figsize=(15, 10))

# Price distribution
sns.histplot(df['price'], kde=True, ax=axes[0, 0])
axes[0, 0].set_title('Price Distribution')

# Area vs Price
axes[0, 1].scatter(df['area_sqft'], df['price'], alpha=0.5)
axes[0, 1].set_xlabel('Area (sqft)')
axes[0, 1].set_ylabel('Price')
axes[0, 1].set_title('Area vs Price')

# Correlation heatmap
correlation = df.corr()
sns.heatmap(correlation, annot=True, cmap='coolwarm', ax=axes[1, 0])
axes[1, 0].set_title('Correlation Matrix')

# Age vs Price
axes[1, 1].scatter(df['age_years'], df['price'], alpha=0.5)
axes[1, 1].set_xlabel('Age (years)')
axes[1, 1].set_ylabel('Price')
axes[1, 1].set_title('Age vs Price')

plt.tight_layout()
plt.show()

# Feature Engineering
df['price_per_sqft'] = df['price'] / df['area_sqft']
df['total_rooms'] = df['bedrooms'] + df['bathrooms']
df['age_category'] = pd.cut(df['age_years'], bins=[0, 10, 25, 50], labels=['new', 'medium', 'old'])
df = pd.get_dummies(df, columns=['age_category'], drop_first=True)

# Prepare features
feature_columns = ['area_sqft', 'bedrooms', 'bathrooms', 'age_years',
                   'distance_downtown', 'crime_rate', 'school_rating',
                   'total_rooms', 'age_category_medium', 'age_category_old']

X = df[feature_columns]
y = df['price']

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42
)

# Scale features
scaler = RobustScaler()  # RobustScaler is less sensitive to outliers
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train models
models = {
    'Linear Regression': LinearRegression(),
    'Ridge': Ridge(alpha=1.0),
    'Lasso': Lasso(alpha=1000.0),
    'Random Forest': RandomForestRegressor(n_estimators=100, random_state=42),
    'Gradient Boosting': GradientBoostingRegressor(n_estimators=100, random_state=42)
}

results = {}

for name, model in models.items():
    # Train
    model.fit(X_train_scaled, y_train)

    # Predict
    y_pred_train = model.predict(X_train_scaled)
    y_pred_test = model.predict(X_test_scaled)

    # Metrics
    train_rmse = np.sqrt(mean_squared_error(y_train, y_pred_train))
    test_rmse = np.sqrt(mean_squared_error(y_test, y_pred_test))
    train_r2 = r2_score(y_train, y_pred_train)
    test_r2 = r2_score(y_test, y_pred_test)
    mae = mean_absolute_error(y_test, y_pred_test)

    results[name] = {
        'train_rmse': train_rmse,
        'test_rmse': test_rmse,
        'train_r2': train_r2,
        'test_r2': test_r2,
        'mae': mae,
        'predictions': y_pred_test
    }

    print(f"\n{name}:")
    print(f"  Train RMSE: ${train_rmse:,.2f}")
    print(f"  Test RMSE: ${test_rmse:,.2f}")
    print(f"  Train R²: {train_r2:.4f}")
    print(f"  Test R²: {test_r2:.4f}")
    print(f"  MAE: ${mae:,.2f}")

# Select best model
best_model_name = max(results, key=lambda x: results[x]['test_r2'])
best_model = models[best_model_name]
print(f"\nBest Model: {best_model_name}")

# Visualization
y_pred_best = results[best_model_name]['predictions']

fig, axes = plt.subplots(1, 2, figsize=(15, 5))

# Actual vs Predicted
axes[0].scatter(y_test, y_pred_best, alpha=0.5)
axes[0].plot([y_test.min(), y_test.max()], [y_test.min(), y_test.max()], 'r--', lw=2)
axes[0].set_xlabel('Actual Price')
axes[0].set_ylabel('Predicted Price')
axes[0].set_title(f'Actual vs Predicted - {best_model_name}')
axes[0].grid(True)

# Residuals
residuals = y_test - y_pred_best
axes[1].scatter(y_pred_best, residuals, alpha=0.5)
axes[1].axhline(y=0, color='r', linestyle='--')
axes[1].set_xlabel('Predicted Price')
axes[1].set_ylabel('Residuals')
axes[1].set_title('Residual Plot')
axes[1].grid(True)

plt.tight_layout()
plt.show()

# Feature importance (for tree-based models)
if hasattr(best_model, 'feature_importances_'):
    feature_importance = pd.DataFrame({
        'Feature': feature_columns,
        'Importance': best_model.feature_importances_
    }).sort_values('Importance', ascending=False)

    plt.figure(figsize=(10, 6))
    sns.barplot(data=feature_importance, x='Importance', y='Feature')
    plt.title('Feature Importance')
    plt.tight_layout()
    plt.show()

# Save model
joblib.dump(best_model, 'house_price_model.joblib')
joblib.dump(scaler, 'house_price_scaler.joblib')
print("\nModel saved successfully!")
```

---

### Q73: How do you handle time series data in ML?
**Problem:** Time series data has temporal dependencies that standard ML approaches violate, leading to data leakage.
Proper time series handling creates lag features, uses time-based splits, and respects temporal ordering during training.

**Answer:** Create lag features and use proper time-based splitting.

**Example:**
```python
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestRegressor
from sklearn.metrics import mean_squared_error, r2_score
import matplotlib.pyplot as plt

# Create time series dataset
dates = pd.date_range('2020-01-01', periods=365*3, freq='D')
np.random.seed(42)

df = pd.DataFrame({
    'date': dates,
    'sales': 100 + np.sin(np.arange(len(dates)) * 2 * np.pi / 365) * 20 + \
            np.random.normal(0, 5, len(dates)) + np.arange(len(dates)) * 0.05
})

df.set_index('date', inplace=True)

# Feature engineering for time series
df['day_of_week'] = df.index.dayofweek
df['day_of_month'] = df.index.day
df['month'] = df.index.month
df['quarter'] = df.index.quarter
df['year'] = df.index.year
df['is_weekend'] = (df['day_of_week'] >= 5).astype(int)

# Create lag features
for lag in [1, 7, 14, 30]:
    df[f'sales_lag_{lag}'] = df['sales'].shift(lag)

# Rolling statistics
for window in [7, 30]:
    df[f'sales_rolling_mean_{window}'] = df['sales'].shift(1).rolling(window=window).mean()
    df[f'sales_rolling_std_{window}'] = df['sales'].shift(1).rolling(window=window).std()

# Drop NaN values
df = df.dropna()

print(f"Dataset shape after feature engineering: {df.shape}")
print("\nFeatures created:")
print(df.columns.tolist())

# Time-based train-test split (IMPORTANT: No shuffling!)
train_size = int(len(df) * 0.8)
train = df.iloc[:train_size]
test = df.iloc[train_size:]

print(f"\nTrain period: {train.index[0]} to {train.index[-1]}")
print(f"Test period: {test.index[0]} to {test.index[-1]}")

# Prepare features
feature_columns = [col for col in df.columns if col != 'sales']
X_train = train[feature_columns]
y_train = train['sales']
X_test = test[feature_columns]
y_test = test['sales']

# Train model
model = RandomForestRegressor(n_estimators=100, random_state=42)
model.fit(X_train, y_train)

# Predictions
y_pred = model.predict(X_test)

# Evaluate
rmse = np.sqrt(mean_squared_error(y_test, y_pred))
r2 = r2_score(y_test, y_pred)

print(f"\nModel Performance:")
print(f"RMSE: {rmse:.2f}")
print(f"R² Score: {r2:.4f}")

# Visualization
plt.figure(figsize=(15, 6))
plt.plot(train.index, train['sales'], label='Train', alpha=0.7)
plt.plot(test.index, y_test, label='Test (Actual)', alpha=0.7)
plt.plot(test.index, y_pred, label='Test (Predicted)', alpha=0.7, linestyle='--')
plt.xlabel('Date')
plt.ylabel('Sales')
plt.title('Time Series Forecast')
plt.legend()
plt.grid(True)
plt.tight_layout()
plt.show()

# Feature importance
feature_importance = pd.DataFrame({
    'Feature': feature_columns,
    'Importance': model.feature_importances_
}).sort_values('Importance', ascending=False)

print("\nTop 10 Important Features:")
print(feature_importance.head(10))
```

---

### Q74: How do you handle text data in ML using TF-IDF?
**Problem:** Text data can't be directly fed into ML models - you need numerical representations that capture semantic meaning.
TF-IDF converts text to numbers by weighing terms by importance, enabling traditional ML algorithms to work with text.

**Answer:** Use TfidfVectorizer to convert text to numerical features.

**Example:**
```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.model_selection import train_test_split
from sklearn.naive_bayes import MultinomialNB
from sklearn.linear_model import LogisticRegression
from sklearn.metrics import classification_report, accuracy_score
import pandas as pd

# Sample text data
texts = [
    "This product is amazing and works great",
    "Terrible quality, waste of money",
    "Best purchase ever, highly recommend",
    "Not worth the price, disappointed",
    "Excellent product, very satisfied",
    "Poor quality, broke after one use",
    "Love it! Would buy again",
    "Do not buy this, very bad",
    "Outstanding quality and service",
    "Worst product I've ever bought"
] * 50  # Repeat for larger dataset

labels = [1, 0, 1, 0, 1, 0, 1, 0, 1, 0] * 50  # 1=positive, 0=negative

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    texts, labels, test_size=0.2, random_state=42
)

# Create TF-IDF vectorizer
vectorizer = TfidfVectorizer(
    max_features=100,
    min_df=2,
    max_df=0.8,
    ngram_range=(1, 2),  # unigrams and bigrams
    stop_words='english'
)

# Fit and transform
X_train_tfidf = vectorizer.fit_transform(X_train)
X_test_tfidf = vectorizer.transform(X_test)

print(f"TF-IDF Matrix shape: {X_train_tfidf.shape}")
print(f"Vocabulary size: {len(vectorizer.vocabulary_)}")

# Train models
models = {
    'Naive Bayes': MultinomialNB(),
    'Logistic Regression': LogisticRegression(random_state=42, max_iter=1000)
}

for name, model in models.items():
    # Train
    model.fit(X_train_tfidf, y_train)

    # Predict
    y_pred = model.predict(X_test_tfidf)

    # Evaluate
    accuracy = accuracy_score(y_test, y_pred)
    print(f"\n{name}:")
    print(f"Accuracy: {accuracy:.4f}")
    print("\nClassification Report:")
    print(classification_report(y_test, y_pred, target_names=['Negative', 'Positive']))

# Get most important features
feature_names = vectorizer.get_feature_names_out()
lr_model = models['Logistic Regression']
coefficients = lr_model.coef_[0]

# Top positive words
top_positive_idx = coefficients.argsort()[-10:]
print("\nTop Positive Words:")
for idx in top_positive_idx:
    print(f"  {feature_names[idx]}: {coefficients[idx]:.3f}")

# Top negative words
top_negative_idx = coefficients.argsort()[:10]
print("\nTop Negative Words:")
for idx in top_negative_idx:
    print(f"  {feature_names[idx]}: {coefficients[idx]:.3f}")

# Predict new text
new_texts = [
    "This is absolutely fantastic!",
    "Horrible experience, never again"
]

new_tfidf = vectorizer.transform(new_texts)
predictions = lr_model.predict(new_tfidf)
probabilities = lr_model.predict_proba(new_tfidf)

print("\nNew Predictions:")
for text, pred, prob in zip(new_texts, predictions, probabilities):
    sentiment = "Positive" if pred == 1 else "Negative"
    confidence = max(prob)
    print(f"\nText: {text}")
    print(f"Sentiment: {sentiment} (Confidence: {confidence:.2f})")
```

---

### Q75: How do you create a multi-class classification model?
**Problem:** Many real-world problems have more than two classes (product categories, disease types, customer segments).
Multi-class classification requires appropriate algorithms and evaluation metrics that handle multiple classes fairly.

**Answer:** Use appropriate algorithms and evaluation metrics for multiple classes.

**Example:**
```python
from sklearn.datasets import load_iris, make_classification
from sklearn.model_selection import train_test_split
from sklearn.preprocessing import StandardScaler
from sklearn.linear_model import LogisticRegression
from sklearn.ensemble import RandomForestClassifier
from sklearn.svm import SVC
from sklearn.metrics import classification_report, confusion_matrix, accuracy_score
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

# Load iris dataset (3 classes)
iris = load_iris()
X = iris.data
y = iris.target
class_names = iris.target_names

print(f"Dataset shape: {X.shape}")
print(f"Number of classes: {len(np.unique(y))}")
print(f"Class names: {class_names}")
print(f"Class distribution: {np.bincount(y)}")

# Split data
X_train, X_test, y_train, y_test = train_test_split(
    X, y, test_size=0.2, random_state=42, stratify=y
)

# Scale features
scaler = StandardScaler()
X_train_scaled = scaler.fit_transform(X_train)
X_test_scaled = scaler.transform(X_test)

# Train multiple models
models = {
    'Logistic Regression': LogisticRegression(multi_class='ovr', random_state=42),
    'Random Forest': RandomForestClassifier(n_estimators=100, random_state=42),
    'SVM': SVC(kernel='rbf', random_state=42)
}

results = {}

for name, model in models.items():
    # Train
    model.fit(X_train_scaled, y_train)

    # Predict
    y_pred = model.predict(X_test_scaled)

    # Evaluate
    accuracy = accuracy_score(y_test, y_pred)

    results[name] = {
        'model': model,
        'accuracy': accuracy,
        'predictions': y_pred
    }

    print(f"\n{'='*50}")
    print(f"{name}")
    print('='*50)
    print(f"Accuracy: {accuracy:.4f}")
    print("\nClassification Report:")
    print(classification_report(y_test, y_pred, target_names=class_names))

    # Confusion Matrix
    cm = confusion_matrix(y_test, y_pred)
    plt.figure(figsize=(8, 6))
    sns.heatmap(cm, annot=True, fmt='d', cmap='Blues',
                xticklabels=class_names, yticklabels=class_names)
    plt.title(f'Confusion Matrix - {name}')
    plt.ylabel('Actual')
    plt.xlabel('Predicted')
    plt.tight_layout()
    plt.show()

# Per-class accuracy
best_model_name = max(results, key=lambda x: results[x]['accuracy'])
best_predictions = results[best_model_name]['predictions']

print(f"\nBest Model: {best_model_name}")
print(f"Overall Accuracy: {results[best_model_name]['accuracy']:.4f}")

print("\nPer-Class Accuracy:")
for i, class_name in enumerate(class_names):
    class_mask = (y_test == i)
    class_accuracy = (best_predictions[class_mask] == y_test[class_mask]).mean()
    print(f"  {class_name}: {class_accuracy:.4f}")

# Feature importance (for tree-based models)
if best_model_name == 'Random Forest':
    feature_names = iris.feature_names
    feature_importance = pd.DataFrame({
        'Feature': feature_names,
        'Importance': results[best_model_name]['model'].feature_importances_
    }).sort_values('Importance', ascending=False)

    plt.figure(figsize=(10, 6))
    sns.barplot(data=feature_importance, x='Importance', y='Feature')
    plt.title('Feature Importance')
    plt.tight_layout()
    plt.show()
```

---

### Q76-Q100: Additional Advanced Topics

Due to length constraints, here's a summary of the remaining topics with key code snippets:

### Q76: How do you handle categorical features with high cardinality?
**Problem:** Categorical features with hundreds/thousands of unique values (cities, product IDs) break one-hot encoding.
Target encoding uses the target variable's statistics for each category, creating meaningful numeric representations without explosion of features.

```python
from sklearn.preprocessing import TargetEncoder
# Use target encoding for high cardinality features
encoder = TargetEncoder()
encoded = encoder.fit_transform(X_train[['high_card_feature']], y_train)
```

### Q77: How do you use cross-validation with time series?
**Problem:** Standard cross-validation shuffles data, breaking temporal order and causing data leakage in time series.
TimeSeriesSplit creates folds that respect time order, always training on past and testing on future data.

```python
from sklearn.model_selection import TimeSeriesSplit
tscv = TimeSeriesSplit(n_splits=5)
for train_idx, val_idx in tscv.split(X):
    X_train, X_val = X[train_idx], X[val_idx]
```

### Q78: How do you handle outliers using Isolation Forest?
**Problem:** Traditional outlier detection requires domain knowledge and manual thresholds, missing complex anomalies.
Isolation Forest automatically detects anomalies by isolating outliers in random feature subspaces without requiring labels.

```python
from sklearn.ensemble import IsolationForest
iso_forest = IsolationForest(contamination=0.1, random_state=42)
outliers = iso_forest.fit_predict(X)
```

### Q79: How do you use PCA for dimensionality reduction?
**Problem:** High-dimensional data suffers from curse of dimensionality and increased computational costs.
PCA reduces dimensions while retaining most variance, speeding up training and reducing overfitting without manual feature selection.

```python
from sklearn.decomposition import PCA
pca = PCA(n_components=0.95)  # Keep 95% variance
X_pca = pca.fit_transform(X_scaled)
```

### Q80: How do you implement custom transformers?
**Problem:** Built-in transformers don't cover all business logic - you need custom preprocessing specific to your domain.
Custom transformers integrate seamlessly with scikit-learn pipelines, allowing domain-specific transformations in production workflows.

```python
from sklearn.base import BaseEstimator, TransformerMixin
class CustomTransformer(BaseEstimator, TransformerMixin):
    def fit(self, X, y=None):
        return self
    def transform(self, X):
        # Custom transformation
        return X
```

### Q81: How do you perform multi-output regression?
**Problem:** Some problems require predicting multiple target variables simultaneously (e.g., predicting both temperature and humidity).
Treating each target separately ignores correlations between outputs, while multi-output regression learns these relationships jointly.

```python
from sklearn.multioutput import MultiOutputRegressor
from sklearn.ensemble import RandomForestRegressor
multi_output = MultiOutputRegressor(RandomForestRegressor(random_state=42))
multi_output.fit(X_train, y_train)  # y_train has multiple columns
```

### Q82: How do you create calibration curves?
**Problem:** Predicted probabilities from classifiers are often poorly calibrated (predicted 70% doesn't mean 70% actual probability).
Calibration curves help you understand and fix probability predictions so they reflect true likelihoods for better decision-making.

```python
from sklearn.calibration import calibration_curve, CalibratedClassifierCV
prob_true, prob_pred = calibration_curve(y_test, y_pred_proba, n_bins=10)
# To calibrate a model
calibrated = CalibratedClassifierCV(model, cv=5, method='sigmoid')
calibrated.fit(X_train, y_train)
```

### Q83: How do you create partial dependence plots?
**Problem:** Understanding how individual features affect predictions across their range is crucial for model interpretation and trust.
Partial dependence plots show the marginal effect of features on predictions, revealing non-linear relationships and interactions.

```python
from sklearn.inspection import PartialDependenceDisplay
PartialDependenceDisplay.from_estimator(model, X_train, features=[0, 1, (0, 1)])
plt.show()
```

### Q84: How do you optimize learning rate in gradient boosting?
**Problem:** Learning rate controls how much each tree contributes to the final prediction, affecting both accuracy and training time.
Too high causes overfitting and instability; too low requires many trees and long training time.

```python
from sklearn.ensemble import GradientBoostingClassifier
gb = GradientBoostingClassifier(
    learning_rate=0.1,  # Lower = more trees needed but better generalization
    n_estimators=100,
    random_state=42
)
gb.fit(X_train, y_train)
```

### Q85: How do you implement early stopping in gradient boosting?
**Problem:** Training too many trees wastes computation and can lead to overfitting on the training data.
Early stopping monitors validation performance and stops training when improvement plateaus, saving time and preventing overfitting.

```python
from sklearn.ensemble import GradientBoostingClassifier
gb = GradientBoostingClassifier(
    n_estimators=1000,
    validation_fraction=0.1,
    n_iter_no_change=10,  # Stop if no improvement for 10 iterations
    random_state=42
)
gb.fit(X_train, y_train)
```

### Q86: How do you create custom scoring functions?
**Problem:** Built-in metrics don't always match your business objectives (e.g., false negatives cost 10x more than false positives).
Custom scoring functions let you optimize models for your specific business costs and requirements.

```python
from sklearn.metrics import make_scorer
def custom_score(y_true, y_pred):
    # Custom business logic
    return score_value

custom_scorer = make_scorer(custom_score, greater_is_better=True)
cross_val_score(model, X, y, cv=5, scoring=custom_scorer)
```

### Q87: How do you perform nested cross-validation?
**Problem:** Using the same data for hyperparameter tuning and performance evaluation gives overly optimistic estimates.
Nested CV uses an outer loop for unbiased performance estimation and inner loop for hyperparameter tuning.

```python
from sklearn.model_selection import cross_val_score, GridSearchCV
inner_cv = GridSearchCV(estimator, param_grid, cv=3)
outer_scores = cross_val_score(inner_cv, X, y, cv=5)
print(f"Unbiased performance: {outer_scores.mean():.3f}")
```

### Q88: What's the difference between Bagging and Boosting?
**Problem:** Ensemble methods improve predictions, but understanding when to use bagging vs boosting is crucial for optimal results.
Bagging reduces variance by training independent models in parallel; boosting reduces bias by sequentially focusing on errors.

**Answer:**
- **Bagging (Bootstrap Aggregating):**
  - Trains models independently in parallel
  - Uses bootstrap sampling
  - Reduces variance
  - Example: Random Forest

- **Boosting:**
  - Trains models sequentially
  - Each model focuses on previous errors
  - Reduces bias
  - Examples: AdaBoost, Gradient Boosting, XGBoost

```python
# Bagging
from sklearn.ensemble import BaggingClassifier
bagging = BaggingClassifier(base_estimator=DecisionTreeClassifier(), n_estimators=10)

# Boosting
from sklearn.ensemble import AdaBoostClassifier
boosting = AdaBoostClassifier(base_estimator=DecisionTreeClassifier(), n_estimators=10)
```

### Q89: How do you use feature hashing?
**Problem:** High-cardinality categorical features create massive one-hot encoded matrices that don't fit in memory.
Feature hashing maps categories to fixed-size vectors using hash functions, drastically reducing memory without storing mappings.

```python
from sklearn.feature_extraction import FeatureHasher
hasher = FeatureHasher(n_features=10, input_type='string')
X_hashed = hasher.transform(categorical_features)
```

### Q90: How do you perform polynomial regression?
**Problem:** Linear regression assumes linear relationships, but many real-world phenomena have curved, non-linear patterns.
Polynomial regression extends linear models to capture curvature by adding polynomial terms of features.

```python
from sklearn.preprocessing import PolynomialFeatures
from sklearn.linear_model import LinearRegression
from sklearn.pipeline import Pipeline

poly_model = Pipeline([
    ('poly', PolynomialFeatures(degree=2)),
    ('linear', LinearRegression())
])
poly_model.fit(X_train, y_train)
```

### Q91: How do you use Elastic Net regularization?
**Problem:** Ridge regression shrinks all coefficients but keeps all features; Lasso can be unstable when features are correlated.
Elastic Net combines both L1 and L2 penalties, providing feature selection like Lasso while handling correlated features like Ridge.

```python
from sklearn.linear_model import ElasticNet
elastic = ElasticNet(alpha=1.0, l1_ratio=0.5, random_state=42)
# l1_ratio=1 is Lasso, l1_ratio=0 is Ridge
elastic.fit(X_train, y_train)
```

### Q92: How do you perform clustering with K-Means?
**Problem:** Unsupervised data needs to be grouped into meaningful segments without labeled examples.
K-Means clusters data by minimizing within-cluster variance, useful for customer segmentation, image compression, and pattern discovery.

```python
from sklearn.cluster import KMeans
kmeans = KMeans(n_clusters=3, random_state=42)
clusters = kmeans.fit_predict(X)
# Find optimal K using elbow method
inertias = [KMeans(n_clusters=k).fit(X).inertia_ for k in range(1, 11)]
```

### Q93: How do you use DBSCAN for anomaly detection?
**Problem:** K-Means requires specifying cluster count and struggles with irregular shapes and noise.
DBSCAN finds arbitrarily-shaped clusters and automatically identifies outliers as noise points without requiring cluster count.

```python
from sklearn.cluster import DBSCAN
dbscan = DBSCAN(eps=0.5, min_samples=5)
labels = dbscan.fit_predict(X)
# Points labeled -1 are outliers
outliers = X[labels == -1]
```

### Q94: How do you perform grid search with pipelines?
**Problem:** You need to tune both preprocessing parameters and model hyperparameters together for optimal performance.
Grid search with pipelines optimizes the entire workflow, testing different preprocessing and model combinations systematically.

```python
from sklearn.pipeline import Pipeline
from sklearn.model_selection import GridSearchCV

pipe = Pipeline([
    ('scaler', StandardScaler()),
    ('model', RandomForestClassifier())
])

param_grid = {
    'scaler__with_mean': [True, False],
    'model__n_estimators': [50, 100, 200],
    'model__max_depth': [5, 10, 20]
}

grid = GridSearchCV(pipe, param_grid, cv=5)
grid.fit(X_train, y_train)
```

### Q95: How do you use LIME for model explainability?
**Problem:** Complex black-box models make accurate predictions but you can't explain why, limiting trust and regulatory compliance.
LIME explains individual predictions by fitting simple interpretable models locally around specific instances.

```python
from lime.lime_tabular import LimeTabularExplainer
explainer = LimeTabularExplainer(X_train, feature_names=feature_names,
                                  class_names=class_names, mode='classification')
explanation = explainer.explain_instance(X_test[0], model.predict_proba)
explanation.show_in_notebook()
```

### Q96: How do you handle missing values in pipelines?
**Problem:** Production data will have missing values, but you need to ensure imputation happens consistently without data leakage.
Pipeline-based imputation learns statistics only from training data and applies them consistently to all new data.

```python
from sklearn.pipeline import Pipeline
from sklearn.impute import SimpleImputer

pipe = Pipeline([
    ('imputer', SimpleImputer(strategy='median')),
    ('scaler', StandardScaler()),
    ('model', RandomForestClassifier())
])
pipe.fit(X_train, y_train)  # Imputer learns from train only
```

### Q97: How do you create custom metrics for business problems?
**Problem:** Standard metrics don't capture business reality (e.g., missing a fraud case costs $10,000, false alarm costs $10).
Custom metrics align model optimization with actual business costs and benefits, maximizing real-world value.

```python
from sklearn.metrics import make_scorer

def business_metric(y_true, y_pred):
    # False negative cost: $10,000, False positive cost: $10
    tn, fp, fn, tp = confusion_matrix(y_true, y_pred).ravel()
    cost = (fn * 10000) + (fp * 10)
    return -cost  # Negative because we want to minimize cost

scorer = make_scorer(business_metric, greater_is_better=True)
cross_val_score(model, X, y, cv=5, scoring=scorer)
```

### Q98: How do you perform A/B testing with ML models?
**Problem:** You've built a new model but need to validate it safely in production before full rollout.
A/B testing compares new model against baseline with real traffic, measuring actual business impact before committing to deployment.

```python
import random

def predict_with_ab_test(X, model_a, model_b, ab_ratio=0.5):
    """Route traffic between two models"""
    if random.random() < ab_ratio:
        prediction = model_a.predict(X)
        model_version = 'A'
    else:
        prediction = model_b.predict(X)
        model_version = 'B'

    # Log for analysis
    log_prediction(X, prediction, model_version)
    return prediction
```

### Q99: What are model retraining strategies?
**Problem:** Data distributions change over time (concept drift), making models trained on old data perform poorly on new data.
Scheduled retraining and trigger-based retraining ensure models stay current with evolving patterns and maintain performance.

**Answer:**
Retraining strategies include:

1. **Time-based retraining**: Retrain every N days/weeks
2. **Performance-based**: Retrain when accuracy drops below threshold
3. **Data drift-based**: Retrain when statistical tests detect distribution changes
4. **Incremental learning**: Update model with new data without full retraining

```python
from sklearn.metrics import accuracy_score
import datetime

def should_retrain(model, X_new, y_new, threshold=0.85, last_train_date=None):
    """Determine if model needs retraining"""
    current_accuracy = accuracy_score(y_new, model.predict(X_new))

    # Performance-based trigger
    if current_accuracy < threshold:
        return True, "Performance degraded"

    # Time-based trigger
    days_since_training = (datetime.datetime.now() - last_train_date).days
    if days_since_training > 30:
        return True, "Scheduled retraining"

    return False, "Model performing well"
```

### Q100: What's the production checklist for ML deployment?
**Problem:** Deploying ML models without proper checks leads to failures, poor performance, and business losses in production.
A comprehensive checklist ensures models are robust, monitored, and maintainable before and after deployment.

**Answer:**

**Pre-Deployment Checklist:**
- ✅ Model performance validated on holdout test set
- ✅ Cross-validation results documented
- ✅ Feature engineering pipeline tested and reproducible
- ✅ Model versioning and metadata tracking in place
- ✅ Input validation and error handling implemented
- ✅ Edge cases and boundary conditions tested
- ✅ Prediction latency meets SLA requirements
- ✅ Model explanation/interpretability available
- ✅ Security review completed (data privacy, model security)
- ✅ Documentation complete (model card, API docs)

**Post-Deployment Checklist:**
- ✅ Monitoring dashboard for predictions and performance
- ✅ Alerting for anomalies and performance degradation
- ✅ Data drift detection running
- ✅ Model performance tracking over time
- ✅ Logging predictions with metadata
- ✅ A/B testing framework if applicable
- ✅ Rollback strategy documented and tested
- ✅ Retraining pipeline automated
- ✅ Incident response plan defined
- ✅ Regular model audits scheduled

```python
# Production model wrapper example
class ProductionModel:
    def __init__(self, model, version, metadata):
        self.model = model
        self.version = version
        self.metadata = metadata
        self.prediction_count = 0

    def predict(self, X):
        # Input validation
        if X is None or len(X) == 0:
            raise ValueError("Invalid input")

        # Make prediction
        start_time = time.time()
        prediction = self.model.predict(X)
        latency = time.time() - start_time

        # Log metrics
        self.log_prediction(X, prediction, latency)
        self.prediction_count += 1

        return prediction

    def log_prediction(self, X, prediction, latency):
        """Log prediction details for monitoring"""
        log_entry = {
            'timestamp': datetime.datetime.now(),
            'model_version': self.version,
            'prediction': prediction.tolist(),
            'latency_ms': latency * 1000,
            'prediction_count': self.prediction_count
        }
        # Send to monitoring system
        logger.info(log_entry)
```

---

## Summary & Best Practices

### Key Takeaways:
1. **Always start with EDA** - Understand your data before modeling
2. **Handle missing values appropriately** - Don't just drop them
3. **Scale features** - Especially for distance-based algorithms
4. **Use cross-validation** - Don't rely on single train-test split
5. **Try multiple models** - Compare performance
6. **Tune hyperparameters** - Use GridSearch or RandomSearch
7. **Monitor for overfitting** - Check train vs test performance
8. **Save models properly** - Use joblib with metadata
9. **Version your models** - Track changes and metrics
10. **Deploy with monitoring** - Track performance in production

### Production Checklist:
- ✅ Data validation and quality checks
- ✅ Proper train-test-validation splits
- ✅ Feature engineering documentation
- ✅ Model versioning and metadata
- ✅ Error handling and logging
- ✅ Performance monitoring
- ✅ Data drift detection
- ✅ API documentation
- ✅ Unit tests for preprocessing
- ✅ Rollback strategy

---

*Complete Machine Learning Guide with Scikit-Learn - 100 Questions & Answers*
*From Data Preparation to Production Deployment*
