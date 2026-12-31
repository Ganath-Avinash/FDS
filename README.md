# Why do bank customers leave?

**Cleaning and exploring a messy bank customer file, to see who closes their account.** Foundations of Data Science, Coding Evaluation 2.

## What the data shows

About **one customer in five** (20.4%) left.

| Question | Chart |
|---|---|
| How many customers leave? | [Overall](CODE_EVAL_2/q11_churn_rate.png) |
| Do women and men leave at different rates? Yes, women leave more often | [By gender](CODE_EVAL_2/q12_gender_churn.png) |
| Does having a credit card matter? | [By credit card](CODE_EVAL_2/q13_crcard_churn.png) |
| Does time with the bank matter? | [By tenure](CODE_EVAL_2/q14_tenure_churn.png) |
| Does the balance matter? | [By balance](CODE_EVAL_2/q15_balance_churn.png) |
| What goes together with leaving? | [Correlations](CODE_EVAL_2/q16_correlation.png), [top features](CODE_EVAL_2/q16_top_features.png) |

## The cleaning

The file has mixed spellings for gender and country, missing values and impossible numbers. These are fixed before any chart is drawn. The two notebooks clean the file a little differently, so their rates by gender differ by up to about 1.5 percentage points.

## Files

| File | Contents |
|---|---|
| `CODE_EVAL_2/FDS_EDA_QN_CODE_EVAL_2.ipynb`, `EDA_Qn1.ipynb` | The analysis |
| `CODE_EVAL_2/Bank_Churn_messy.csv` | The raw data |
| `CODE_EVAL_2/CH.SC.U4CSE24118_CODING_EVAL_2.pdf` | The submitted report |

```bash
pip install pandas matplotlib seaborn jupyter
jupyter notebook CODE_EVAL_2
```

Coursework by [Ganath Avinash](https://github.com/Ganath-Avinash), B.Tech Computer Science, Amrita Vishwa Vidyapeetham, Chennai.
