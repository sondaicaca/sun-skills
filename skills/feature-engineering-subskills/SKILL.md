---
name: feature-engineering-subskills
description: "Reference library of tabular, time-series, and NLP feature engineering sub-procedures."
---

# feature-engineering-subskills

| Tabular (structured) | Subskill A |
| Time-series | Subskill B |
| Text / NLP | Subskill C |
| Images | Out of scope — use deep learning feature extraction (CNN backbone) |

---

**Subskill A — Tabular Features**

1. **Encode categoricals.** Choose encoding by cardinality:
   - Low cardinality (<10 unique values) → One-Hot Encoding: `pd.get_dummies()` or `OneHotEncoder`
   - High cardinality (≥10 unique values) → Target Encoding or Ordinal Encoding (to avoid dimensionality explosion)
   - Binary → map directly to 0/1
```python
from sklearn.preprocessing import OneHotEncoder, OrdinalEncoder
# Low cardinality
ohe = OneHotEncoder(handle_unknown='ignore', sparse_output=False)
# High cardinality — use category_encoders
from category_encoders import TargetEncoder
te = TargetEncoder()
```

2. **Scale numerics.** Route by algorithm sensitivity:
   - Tree-based models (RF, XGBoost) → skip scaling — trees are scale-invariant
   - Linear models, SVMs, KNN, Neural nets → StandardScaler (mean=0, std=1)
   - Skewed distributions → PowerTransformer or log1p before scaling
```python
from sklearn.preprocessing import StandardScaler, PowerTransformer
scaler = StandardScaler()
# Fit on train only. Transform train and test separately.
```

3. **Create cross features and discretization.**
   Apply when domain knowledge suggests interaction between two features:
```python
# Cross feature: age × income
df['age_x_income'] = df['age'] * df['income']
# Discretize continuous variable for interpretability
df['age_bucket'] = pd.cut(df['age'], bins=[0,18,35,60,100],
                           labels=['minor','young','mid','senior'])
```
   Rule: only create crosses that have a plausible causal relationship. Do not generate all pairwise combinations — combinatorial explosion creates curse of dimensionality.

4. **Feature selection** — eliminate low-value features before training:
```python
from sklearn.feature_selection import SelectKBest, f_classif, mutual_info_classif
# Filter method — fast, model-agnostic
selector = SelectKBest(score_func=mutual_info_classif, k=20)
X_selected = selector.fit_transform(X_train, y_train)
selected_cols = X_train.columns[selector.get_support()].tolist()
```
   Remove: constant features (zero variance), near-duplicate features (correlation >0.95 pairwise), features with >60% missing (already dropped in DS.2).

---

**Subskill B — Time-Series Features**

1. Extract temporal signals:
```python
df['hour'] = df['timestamp'].dt.hour
df['day_of_week'] = df['timestamp'].dt.dayofweek
df['is_weekend'] = df['day_of_week'].isin([5,6]).astype(int)
df['month'] = df['timestamp'].dt.month
```

2. Add lag features and rolling statistics:
```python
df['lag_1'] = df['value'].shift(1)
df['lag_7'] = df['value'].shift(7)
df['rolling_mean_7'] = df['value'].rolling(window=7).mean()
df['rolling_std_7'] = df['value'].rolling(window=7).std()
```

3. **Temporal leakage prevention:** ensure no future data leaks into lag features. Always sort by timestamp before computing lags. Use `TimeSeriesSplit` (not random split) for validation.

---

**Subskill C — NLP / Text Features**

1. Classical approach (interpretable, fast):
```python
from sklearn.feature_extraction.text import TfidfVectorizer
tfidf = TfidfVectorizer(max_features=5000, ngram_range=(1,2), stop_words='english')
X_text = tfidf.fit_transform(train_texts)
```

2. Embedding approach (high performance):
```python
from sentence_transformers import SentenceTransformer
model = SentenceTransformer('all-MiniLM-L6-v2')  # 384-dim, fast
embeddings = model.encode(texts, batch_size=64, show_progress_bar=True)
```
   Use classical for <100K documents and interpretability requirements. Use embeddings for >100K or when semantic similarity matters.

---
