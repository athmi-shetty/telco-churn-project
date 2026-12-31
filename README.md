# Customer Segmentation and Churn Analysis (Telco)

I wanted to answer one simple question: **which customers of a telecom company are likely to leave, and what should the company do about it?**

This is my first end-to-end data project. I used the public Telco Customer Churn dataset from Kaggle, which has 7,043 customers and 21 columns (contract type, tenure, internet service, monthly charges, services taken, payment method, and whether the customer left).

## What I found, in short

- Out of 7,043 customers, about **26.5% left** (roughly 1,869 people).
- **New customers on month-to-month contracts are the biggest problem.** There are 2,263 of them (about a third of all customers) and **53.3% of them left**. They account for roughly two thirds of all churn.
- Customers on 1-year or 2-year contracts rarely leave (9.2%). Customers with no internet service also rarely leave (7.4%).
- A simple model can find many of the customers who are about to leave, if we are willing to call a few extra people who would have stayed anyway.

## How I did it

**1. Understanding the data** (`01_data_understanding.ipynb`)
Looked at the columns, data types and missing values, and checked how many customers left versus stayed.

**2. Cleaning and exploring** (`02_cleaning_and_eda.ipynb`)
Cleaned the data, then looked at one column at a time against churn and drew six charts (contract, payment method, tenure, internet type, add-on services, monthly bill).
One thing I learned here: the add-on services looked like they reduced churn, but most of that effect came from contract type and tenure. A link in the data is not the same as a cause.

**3. Segmentation** (`03_segmentation.ipynb`)
The dataset has no purchase history, so a proper RFM analysis was not possible. Instead I used behaviour clues that are available: contract, tenure, internet service and number of add-on services. I made four segments:

| Segment | Who they are | Customers | Left |
|---|---|---|---|
| New and at risk | Month-to-month, 0-24 months, has internet | 2,263 | 53.3% |
| Settled month-to-month | Month-to-month, 25+ months, has internet | 1,088 | 32.2% |
| Committed | 1-year or 2-year contract, has internet | 2,166 | 9.2% |
| No internet | No internet service | 1,526 | 7.4% |

**4. Churn model** (`04_churn_model.ipynb`)
I used logistic regression, with 80% of customers for learning and 20% (1,409 customers) kept hidden for testing.

- **Accuracy is misleading here.** If a model just says "everyone stays", it is right 73.5% of the time. My model reached 78.9%, which is only a small step up.
- **Recall matters more.** Of the roughly 374 customers in the test set who really left, my first model caught only 46.5%. With more clues (contract, internet type, payment method) it caught 50.5%.
- **Changing the cutoff.** By default the model flags a customer as "will leave" when the risk score is 0.5 or higher. When I lowered it to 0.3, recall went up to **76.7%**, but precision dropped to 51.7% and accuracy to 74.8%. In other words, we catch more leavers but also call more people who would have stayed.
- **What pushes customers to leave.** Month-to-month contracts, fiber optic internet and electronic check payments push towards leaving. Two-year contracts, no internet service and automatic payments push towards staying. This matches what I saw in the charts and segments.

## What I would tell the company

1. **Focus first on new month-to-month customers.** They are about a third of the customers and about two thirds of the churn.
2. **Offer them a reason to commit**, for example a discount if they move to a 1-year contract, plus a check-in during the first months.
3. **Use cutoff 0.3 to decide who to call.** Missing a customer who leaves costs the company much more than one extra phone call, so I accept more false alarms to catch more real leavers.
4. **Look at fiber optic customers and electronic check payers**, and encourage automatic payment.

## Limits of this project

- The weights from the model show what goes together with leaving, not what causes it. A proper test (for example giving a discount to half of a group) would be needed to know what really works.
- The dataset has no purchase history and no dates, so I could not do RFM or look at changes over time.
- I used only one model. A next step would be to try a decision tree and compare.
- Precision and recall depend on the cutoff. The real cutoff should be chosen using the actual cost of a retention call and the value of a customer.

## What I learned

How to split data properly, why accuracy can fool you, why recall and precision pull against each other, and why explaining the result matters more than the model itself.

## Folder structure

```
telco-churn-project/
├── README.md
├── requirements.txt
├── data/
│   ├── raw/          original Kaggle file
│   └── processed/    cleaned data, features, segments
└── notebooks/
    01_data_understanding.ipynb
    02_cleaning_and_eda.ipynb
    03_segmentation.ipynb
    04_churn_model.ipynb
```

## How to run it

```
pip install -r requirements.txt
```
Then open the notebooks in order (01 to 04) in Jupyter.

Dataset: Telco Customer Churn, Kaggle (IBM sample data).