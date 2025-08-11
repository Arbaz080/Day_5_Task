# Titanic Dataset - Exploratory Data Analysis

Exploratory data analysis of the Titanic disaster dataset examining passenger survival patterns.

## Key Findings

**Gender Impact**: Women had a **74.2%** survival rate compared to **18.9%** for men, clearly reflecting the *"women and children first"* evacuation protocol.

## Dataset Overview

- **891** passenger records
- **Missing data handled**: Age (imputed with mean), Cabin (removed - 77% missing)
- **Features engineered**: Dummy variables for categorical data

## Survival Analysis

| Gender | Survived | Total | Rate |
|--------|----------|-------|------|
| **Female** | 233      | 314   | **74.2%** |
| **Male**   | 109      | 577   | **18.9%** |

## Usage

```python
python Exploratory Data Analysis.ipynb
```

**Requirements**: `pandas`, `numpy`, `matplotlib`, `seaborn`
