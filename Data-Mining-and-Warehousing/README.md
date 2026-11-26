# Data Mining and Warehousing

**Course:** Data Mining and Data Warehousing (0613-CSE-4101)

[association_rule_mining.py](association_rule_mining.py) runs a market basket analysis on the [Groceries dataset](https://www.kaggle.com/datasets/heeraldedhia/groceries-dataset) to find which products are bought together.

## What the script does

1. Loads and cleans 38,765 purchase records and groups them into **14,963 baskets** (one per customer per day).
2. Finds frequent itemsets with the **Apriori** algorithm (`mlxtend`).
3. Generates association rules and ranks them by support, confidence and lift.
4. Keeps only rules with lift above 1, which means the items are positively associated.
5. Prints the results and saves CSV tables and charts to [outputs/](outputs/).

The script's comments explain how the thresholds were chosen. The dataset is very sparse, about 2.5 items per basket, so textbook values return almost nothing. It uses **support 0.001, confidence 0.13 and lift > 1**, which gives 750 frequent itemsets, 43 rules and 14 strong rules.

**Example rule:** customers who buy *whole milk and yogurt* are 2.2 times more likely than average to also buy *sausage*.

## Outputs

| File | Contents |
|------|----------|
| [frequent_itemsets.csv](outputs/frequent_itemsets.csv) | All 750 frequent itemsets with their support |
| [association_rules.csv](outputs/association_rules.csv) | All 43 rules above the confidence threshold |
| [filtered_rules.csv](outputs/filtered_rules.csv) | The 14 rules with lift above 1 |
| [top_items.png](outputs/top_items.png) | The 15 most frequently bought items |
| [itemset_lengths.png](outputs/itemset_lengths.png) | Number of frequent itemsets by size |
| [support_confidence_scatter.png](outputs/support_confidence_scatter.png) | Support vs confidence for every rule, coloured by lift |

## Running it

```bash
pip install pandas mlxtend matplotlib
python association_rule_mining.py
```

Run it from this folder, so it can find `Groceries_dataset.csv` and write to `outputs/`.
