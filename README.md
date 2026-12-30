# Wadi Fitness Clubs — Membership Non-Renewal Prediction

We developed this capstone during SDAIA Academy’s **أساليب تعلم الآلة المتقدمة** (Advanced Machine Learning Methods) training program. We used the AE-201 course notebook and synthetic dataset.

## Who should the club call?

The retention team can call up to 20% of members whose subscriptions expire next month. Before each month begins, the model ranks expiring memberships by the probability of non-renewal (`lapsed = 1`). Each of the 12,000 records represents one membership expiry. A member can appear more than once.

## How to run and use the notebook

1. [Open the notebook in Google Colab](https://colab.research.google.com/github/nabil00alsaigal-droid/PPgroup/blob/main/Wadi_Capstone_Demo.ipynb) and click **Connect**.
2. Select **Runtime → Run all**. The notebook downloads [gym_renewals.csv](https://github.com/SDAIAAcademy/ae-201/blob/main/labs/capstone/gym_renewals.csv) if the file is missing. No manual data upload is required.
3. Go to **Final Test Evaluation** to see the results, confusion matrix and breakdown by membership plan. In Colab's **Files** panel, open `results/final.json` for overall metrics or `results/test_slices.csv` for plan-level results.

The call policy ranks eligible memberships within each month. It selects those with a predicted risk of at least **31.82%** (rounded), up to the **20% monthly limit**. If more members qualify, those with the highest risk come first.

## Technical approach

- **Validation.** We used four chronological validation rounds with a one-month gap to allow renewal outcomes to become available. We reserved March–June 2026 for a single final evaluation.
- **Leakage checks.** The exit survey revealed the outcome. The member lapse rate could include current or future outcomes. Excluding the survey reduced mean validation ROC AUC from nearly 1.00 to 0.912. Excluding the rate as well brought it to 0.779.
- **Preprocessing.** We kept nine features and excluded identifiers and age from the model. Each training fold supplied the imputation values and one-hot categories. We standardised numeric inputs for logistic regression.
- **Model selection.** We compared four approaches on the same validation periods. Logistic regression ranked non-renewals best and delivered the highest mean expected saving.

| Approach | Mean average precision | Mean expected saving per expiry |
|---|---:|---:|
| No calls | 0.230 | SAR 0.00 |
| Five or fewer visits in 30 days | 0.407 | SAR 8.63 |
| Logistic regression | 0.522 | SAR 10.47 |
| Gradient-boosted trees | 0.485 | SAR 9.58 |

Monthly plans had the lowest validation recall. Adding a decline-in-visits feature to the tree model reduced monthly recall from 21.53% to 20.80%. In a paired bootstrap comparison by member, neither tree model cleared our required improvement of SAR 2 per expiry over logistic regression.

## Final results and limitations

We fixed the model, features and threshold before testing. The policy selected **505 of 2,533** expiring memberships. Of those selected, 291 did not renew. Precision was **57.62%** and recall was **38.54%**.

We estimated **SAR 31,025 in net savings** compared with making no calls. Each call costs SAR 25, and we assumed it prevents one in four potential lapses worth SAR 600 each. A real campaign would need to verify that assumption. Use the scores only to prioritise outreach. They should never determine pricing or renewal eligibility.

## Reproducibility

The [notebook](Wadi_Capstone_Demo.ipynb) uses Python, pandas, NumPy, scikit-learn and Matplotlib with a random seed of 42. It generates `results/run_log.json` and `requirements-lock.txt` in the runtime. If running locally, use a separate working folder because the reporting cell writes a new `README.md`.

## Acknowledgements

This project was developed as part of the Advanced Machine Learning Methods training program at SDAIA Academy (AE-201).

The dataset and project brief were provided by SDAIA Academy. We thank the course trainer for the guidance and support throughout the program.

- SDAIA Academy: https://github.com/SDAIAAcademy
- Course Resources: https://github.com/SDAIAAcademy/ae-201
