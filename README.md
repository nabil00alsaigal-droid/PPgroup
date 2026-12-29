# Wadi Fitness Clubs — Membership Renewal

AE-201 capstone using the course notebook and data from [@SDAIAAcademy](https://github.com/SDAIAAcademy).

## Who should the club call?

The club can call up to 20% of members whose subscriptions expire next month. We used 12,000 records to rank expiring memberships by the risk of non-renewal (`lapsed = 1`).

## What we did and why

- **Prevented leakage.** The exit survey revealed the outcome. The member lapse rate could include future information. Removing both reduced average validation ROC AUC from nearly 1.00 to 0.779, a more realistic result.
- **Tested on later months.** We used four time-based splits with a one-month gap to allow renewals to be recorded. Each round used only training rows to learn the preprocessing rules.
- **Compared four approaches.** We chose logistic regression because it gave the best ranking and the highest expected savings across the validation rounds.

| Policy | Average precision | Expected saving per expiry |
|---|---:|---:|
| No calls | 0.230 | SAR 0.00 |
| Low visits | 0.407 | SAR 8.63 |
| Logistic regression | 0.522 | SAR 10.47 |
| Gradient-boosted trees | 0.485 | SAR 9.58 |

## What we found

A call costs SAR 25. We assumed it prevents one in four potential lapses, each worth SAR 600. We chose a 31.82% risk threshold on validation data and kept the monthly 20% limit.

In the final four months, the model selected **505 of 2,533** expiring memberships. Of those selected, 291 did not renew. That gives **57.62% precision** and **38.54% recall**. Estimated net savings were **SAR 31,025** compared with making no calls. Actual savings depend on whether calls change renewal decisions.

## Run the notebook

Open [Wadi_Capstone_Demo.ipynb](Wadi_Capstone_Demo.ipynb) in Google Colab and select **Runtime → Run all**. The notebook downloads the [dataset](https://github.com/SDAIAAcademy/ae-201/blob/main/labs/capstone/gym_renewals.csv) and generates the results in the runtime.
