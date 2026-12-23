# Data Cleaning, Encoding, and Train/Test Split

**Author:** Jai Gautham

## Contents

| File | Description |
|---|---|
| `Jai_Gautham_Data_Cleaning_and_Splitting.ipynb` | Notebook with the full pipeline and saved outputs |
| `Data_Cleaning_and_Splitting_Report.docx` | 3-page Word report: method, split explanation, top 5 features, code, Colab link, screenshots |
| `Data_Cleaning_and_Splitting_Report.pdf` | PDF version of the report |
| `README.md` | This file |

## What the project does

1. **Cleaning and encoding**
   - Missing numbers are filled with the median.
   - Missing text is filled with the most frequent category.
   - Text columns are one-hot encoded.
   - Number columns are standard-scaled.
2. **Train/test split:** 80/20, stratified on the target. The split happens before any cleaning statistics are computed, so test data does not leak into training.
3. **Feature selection:** a random forest ranks the encoded features. The top five are previous GPA, study hours, attendance, sleep hours, and internet access.
4. **Baseline model:** a random forest classifier. Test accuracy on the demo data is 0.733.

## Dataset

The notebook and report use a **synthetic demo dataset** of 300 student records with 8% of values missing in five columns. Replace it with your own CSV before final use:

```python
df = pd.read_csv("your_dataset.csv")
target = "your_target_column"
```

Then rerun all cells. Update the top-five feature list and reasons if the real data gives different results.

## How to run

**Google Colab:** upload the notebook, or open the shared link:
https://colab.research.google.com/drive/1OrxHKH9F7aYin_-lzepTawWQFoXZRSDG

**Locally:**

```bash
pip install pandas numpy scikit-learn jupyter
jupyter notebook Jai_Gautham_Data_Cleaning_and_Splitting.ipynb
```

## Requirements

- Python 3.9+
- pandas, numpy, scikit-learn
