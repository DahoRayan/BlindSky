# Apriori association rule mining

## Goal

Find which labels of SDSS objects appear together (colors and brightness).

## Input

`data/sdss_mining_ready.csv`: 496,974 objects, 5 categorical features
(u_g_bin, g_r_bin, r_i_bin, i_z_bin, r_bin), prepared in `preprocessing/`.

## What the notebook does (apriori.ipynb)

1. Load the file and check it (no missing values, balanced bins).
2. One-hot encode: each object becomes a transaction of 16 possible items.
3. Run Apriori (min_support = 0.05): 152 frequent itemsets.
4. Generate rules: 398 rules with lift >= 1.
5. Keep strong rules: confidence >= 0.6, lift >= 1.5, short rules: 26 rules.
6. Check stability: rules found on 70% of data, tested on 30%.
   The lift stayed almost identical (3.30 vs 3.29).
7. Check a possible explanation: color spread (IQR) grows from the
   brightest to the faintest group.

## Main results

- Objects with low g-r and high r-i are faint in 82% of cases (lift 3.3).
- 76% of faint objects have a high r-i (lift 2.3).
- Objects with mid i-z and high u-g are bright in 62% of cases (lift 2.5).

## Interpretation

Brightness and color are linked. A likely explanation is larger
measurement errors for faint objects (not proven: photometric errors
were not measured directly). Rules show association, not causation.

## Outputs (outputs/)

- selected_rules.csv: the 26 strong rules (main result)
- top_rules.png: chart of the 10 strongest rules
- frequent_itemsets.csv: 152 frequent itemsets
- all_rules.csv: all 398 generated rules

## How to run

pip install mlxtend, then run apriori.ipynb from top to bottom.
