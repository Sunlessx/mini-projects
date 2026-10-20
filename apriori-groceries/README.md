# Apriori on a groceries dataset

Market basket analysis on ~38,000 real supermarket purchases: which products tend to end up in the same basket? I ran the **Apriori** algorithm to find frequent itemsets, generated association rules from them, and kept the strongest ones so they can be written as rules for a **CLIPS** expert system ("if a customer buys X and Y, suggest Z").

The notebook is in French.

## The data

`Groceries_dataset.csv` (from Kaggle), one row per item bought:

| Column | Meaning |
|---|---|
| `Member_number` | customer id |
| `Date` | purchase date (dd-mm-yyyy) |
| `itemDescription` | product name |

38,765 rows, 3,898 customers, 167 different products. Whole milk is in almost half the baskets.

## What the notebook does

1. **Explore.** Size of the data, top 15 products, bar chart.
2. **Build transactions.** Groups all purchases of the same customer into one basket, then one-hot encodes the baskets with `TransactionEncoder` (3,898 × 167 table of True/False).
3. **Apriori.** `min_support = 0.05`, meaning an itemset has to appear in at least 5% of baskets. This gives 165 frequent itemsets (57 single products, 97 pairs, 11 triples).
4. **Association rules.** `min_confidence = 0.3`, sorted by lift. This gives 132 rules; 26 of them have a lift above 1.2.
5. **Visualize.** Support vs confidence scatter plot, coloured by lift.
6. **Export for CLIPS.** Prints the 26 kept rules in IF/THEN form.

## Results

Top rules by lift:

| If the basket has… | …it probably also has | Confidence | Lift |
|---|---|---|---|
| bottled water, whole milk | other vegetables | 50.0% | 1.33 |
| other vegetables, whole milk | yogurt | 37.5% | 1.33 |
| bottled water, other vegetables | whole milk | 59.8% | 1.31 |
| rolls/buns, whole milk | yogurt | 36.9% | 1.30 |
| yogurt, other vegetables | whole milk | 59.7% | 1.30 |
| sausage | yogurt | 36.6% | 1.29 |

A quick reminder of the three numbers:

- **Support**: how often the whole combination shows up across all baskets.
- **Confidence**: out of the baskets that contain the left side, the share that also contain the right side.
- **Lift**: confidence divided by how common the right side is anyway. Above 1 means the products really go together and it isn't just because they're popular.

On this dataset confidence never goes above ~60%, and lifts stay modest (1.2–1.33). Baskets here are per customer over a whole year, so they're big and mixed, and that flattens the associations.

## Run it

```bash
pip install pandas matplotlib mlxtend jupyter
jupyter notebook apriori_groceries.ipynb
```

Keep `Groceries_dataset.csv` in the same folder as the notebook, then run all cells.
