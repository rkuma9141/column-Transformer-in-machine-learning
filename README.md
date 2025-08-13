# ColumnTransformer in Scikit-learn

## 📌 Introduction
`ColumnTransformer` is a powerful feature of **Scikit-learn** that allows you to apply **different preprocessing steps to different columns** in your dataset at the same time.

It is mainly used when your dataset contains **both numeric and categorical columns**, and each type of column needs a different preprocessing method.

---

## 🔹 Why use ColumnTransformer?
- You don't have to separately transform numeric and categorical columns.
- It keeps preprocessing steps clean and organized.
- Works perfectly with **Pipelines** for end-to-end machine learning workflows.
- Saves time by applying transformations in one go.

---

## ⚙️ How it Works
1. Choose which **transformer** you want to apply (e.g., `StandardScaler`, `OneHotEncoder`, `OrdinalEncoder`, etc.).
2. Select which **columns** it should be applied to.
3. Optionally, decide what to do with remaining columns (`drop` or `passthrough`).

---

## 🧠 Syntax
```python
from sklearn.compose import ColumnTransformer

ColumnTransformer(
    transformers=[
        ('name_for_step', transformer_object, [list_of_columns]),
        ...
    ],
    remainder='drop'  # or 'passthrough'
)
