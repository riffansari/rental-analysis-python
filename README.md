# Rental Price Analysis: Yas Island vs Al Reem Island - Python

A statistical analysis in Python that tests how location, floor size and number of bathrooms relate to the rental prices of two-bedroom apartments in Yas Island and Al Reem Island, Abu Dhabi.

> **Research question:** To what extent are location, floor size, and number of bathrooms associated with the rental prices of two-bedroom properties in Yas Island and Al Reem Island, Abu Dhabi?

> **Dataset:** 358 two-bedroom rental listings sourced from Dubizzle, with 10 columns after cleaning: listing description, location, price, floor size, bedrooms, bathrooms, price per sq ft and source details. There are no missing values or duplicate records.

---

## 📊 Results Preview

<p align="center">
  <img src="images/price-vs-floor-size.png" width="48%" alt="Property price vs floor size scatter plot">
  <img src="images/price-by-location.png" width="48%" alt="Property price by location box plot">
</p>
<p align="center">
  <img src="images/price-by-bathrooms.png" width="48%" alt="Property price by number of bathrooms box plot">
  <img src="images/correlation-matrix.png" width="48%" alt="Correlation matrix heatmap">
</p>

| Visual | Type | What it shows |
|---|---|---|
| **Distribution of Rental Prices** | Histogram with density curve | How prices are spread, and the long tail of higher-priced listings |
| **Price vs Floor Size** | Scatter plot | How rent rises with property size |
| **Price by Number of Bathrooms** | Box plot | Price range for each bathroom count |
| **Price by Location** | Box plot | Price range in Yas Island vs Al Reem Island |
| **Correlation Matrix** | Heatmap | Strength of the relationships between price, floor size and bathrooms |

---

## 💼 Business Value

Anyone pricing or choosing a rental needs to know what actually moves the rent. This project replaces rules of thumb with evidence: it tests which features are associated with asking rent, and by how much, for two-bedroom apartments in two Abu Dhabi communities.

**What the analysis delivers**

- **Clear answers to three questions:** does location matter, does size matter, and do extra bathrooms matter?
- **Quantified effects, not just directions.** The regression puts a number on the location premium and on the price of each extra square foot.
- **A defensible method.** Hypothesis test, correlation, multiple regression and a multicollinearity check each support the same conclusions.
- **Transparent data handling.** Outliers were inspected and kept only after they were judged to be plausible listings.

**Decisions it can support**

| Business question | Analysis | Example decision |
|---|---|---|
| Does location affect rent? | t-test + regression | Account for a location premium when pricing a unit or comparing options |
| How much does extra space add? | Regression coefficient | Price units per sq ft, and judge whether a larger layout is worth the cost |
| Do extra bathrooms justify higher rent? | Correlation + regression | Treat bathrooms as a secondary factor, behind size and location |

### Key findings

| Area | Finding |
|---|---|
| **Price level** | Mean rent is **90,036** and median **85,000**, ranging from 62,500 to 184,000. Prices are right-skewed (skewness 1.36), so a few high-priced listings pull the mean above the median |
| **Location** | Mean prices differ significantly between the two locations (**t = 6.58, p < 0.001**). Yas Island listings sit higher and vary more |
| **Floor size** | The strongest relationship with price (**r = 0.59**). Each extra sq ft is associated with about **56** more in rent, or about 5,600 per 100 sq ft |
| **Bathrooms** | Weaker relationship with price (r = 0.26). Larger homes tend to have more bathrooms (r = 0.53), and the bathroom effect in the regression is not statistically significant at the 5% level (p = 0.064) |
| **Model fit** | Location, floor size and bathrooms together explain **58.8%** of the variation in price (adjusted R² = 0.584). About 41% is left to factors not in the dataset |
| **Reliability checks** | VIF values of 1.13 to 1.46 show no problematic multicollinearity. 9 listings flagged as outliers by the 1.5×IQR rule were kept after inspection |

**Regression results** (dependent variable: price)

| Predictor | Coefficient | p-value | Interpretation |
|---|---|---|---|
| Yas Island (vs Al Reem Island) | ≈ +20,850 | < 0.001 | Higher rent for the same size and bathroom count |
| Floor size (per sq ft) | +55.9 | < 0.001 | Higher rent for each extra sq ft |
| Bathrooms (each additional) | +2,466 | 0.064 | Positive, but not significant at 5% |

> **Note:** The data are asking prices from a single listing platform, for two locations only. The results describe associations, not causes.

---

## 🧱 Workflow

| Notebook section | What it does |
|---|---|
| **Data Preparation and Cleaning** | Drops an empty column and the extract date, checks categories, missing values and duplicates |
| **Exploratory Data Analysis** | Summary statistics, price distribution, skewness and IQR outlier detection |
| **Bivariate Exploratory Analysis** | Price against floor size, bathrooms and location |
| **Hypothesis Testing** | Tests whether mean price differs between the two locations |
| **Correlational Analysis** | Correlation between price, floor size and bathrooms |
| **Regression Analysis** | Multiple linear regression with a multicollinearity check |

---

## 🧮 Code Highlights

**Outlier detection**: the 1.5×IQR rule, applied to price, floor size, bathrooms and price per sq ft.

```python
def find_outliers_iqr(df, column):
    Q1 = df[column].quantile(0.25)
    Q3 = df[column].quantile(0.75)
    IQR = Q3 - Q1
    lower = Q1 - 1.5 * IQR
    upper = Q3 + 1.5 * IQR
    outliers = df[(df[column] < lower) | (df[column] > upper)]
    return outliers, lower, upper
```

**Hypothesis test**: H₀: mean prices are equal in both locations. H₁: they differ.

```python
yas = df[df['LOCATION'] == 'Yas Island']['PRICE']
al_reem = df[df['LOCATION'] == 'Al Reem Island']['PRICE']

t_stat, p_value = st.ttest_ind(yas, al_reem)
```

**Multiple regression**: location is coded as a 0/1 variable, then price is modelled on location, bathrooms and floor size.

```python
df['LOCATION_YasIsland'] = (df['LOCATION'] == 'Yas Island').astype(int)

X = df[['LOCATION_YasIsland', 'NO_OF_BATHROOMS', 'FLOOR_SIZE']]
y = df['PRICE']

X = sm.add_constant(X)
model = sm.OLS(y, X).fit()
```

---

## 🛠️ Skills Demonstrated

| Category | Skills |
|---|---|
| **Data preparation** | Data cleaning, validation of categories, nulls and duplicates, dummy variable encoding |
| **Statistics** | Hypothesis testing, correlation analysis, multiple linear regression, outlier detection, multicollinearity (VIF) |
| **Python libraries** | `pandas`, `NumPy`, `SciPy`, `statsmodels`, `matplotlib`, `seaborn` |
| **Communication** | Interpreting statistical results in plain language, with their limits |

---

## 🚀 Getting Started

**Requirements:** Python 3 (the notebook was run on Python 3.13) and Jupyter.

```bash
git clone https://github.com/riffansari/rental-analysis-python.git
cd rental-analysis-python
pip install pandas numpy matplotlib seaborn scipy statsmodels openpyxl jupyter
jupyter notebook
```

1. Open `Rental Prices Statistics Project.ipynb`.
2. In the cell that loads the data, set the path to the dataset in this folder:
   ```python
   df = pd.read_excel("Rental Dataset.xlsx")
   ```
3. Run all cells from top to bottom.

---

## 📁 Repository Structure

```text
rental-analysis-python/
├── rental-analysis.ipynb                     # Full analysis: cleaning, EDA, tests, regression
├── raw-data.xlsx                             # Source data: 358 listings
├── images/                                   # Chart screenshots used in this README
└── README.md
```

---

## 🔭 Potential Enhancements

- **Check the regression assumptions** with residual plots and tests for normality and constant variance, and consider modelling log price because prices are right-skewed.
- **Add a robustness check to the t-test**, such as Welch's t-test or Mann-Whitney U, alongside the default equal-variance test.
- **Test an interaction** between location and floor size to see whether the price per sq ft differs by location.
- **Use listing descriptions** (view, maid's room and similar terms) as extra predictors to explain the remaining variation.
- **Widen the scope** to more communities and property sizes so the findings apply more broadly.

---

## 👤 Author

**Riffansari** · [GitHub](https://github.com/riffansari)

*This project uses sample data for portfolio and learning purposes.*
