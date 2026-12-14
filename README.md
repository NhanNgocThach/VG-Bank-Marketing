# Who should the bank call first?

**Team VG: Ngoc Thach and Minh Long · ISOM 835 · Fall 2026**

[Run in Google Colab](https://colab.research.google.com/github/NhanNgocThach/VG-Bank-Marketing/blob/main/VG_notebook.ipynb) · [Read the notebook](VG_notebook.ipynb) · [Decision memo](VG_memo.pdf) · [Results](results/) · [Charts](visualizations/)

## Recommendation

Run a small trial before changing the bank’s calling policy. With a budget of one call for every five eligible records, the ranked list contained **909 subscribers**. A random list of the same size would contain about **571** on average. Historical records show whom the model finds. Only a controlled trial can establish how many extra subscriptions a change in calling policy would produce.

![Subscriber counts for equal call budgets](visualizations/01_call_list.png)

## Decision and objective

The marketing manager must choose whom to call before outreach begins. Each row describes one campaign contact and its available history. The model predicts whether the customer will open a term deposit by the end of that campaign. We use a 20% capacity assumption and a random benchmark because the bank’s actual selection rules and budget are unavailable. One record need not equal one unique customer.

## Data and model

We use the date-ordered `bank-full.csv` file from the [UCI Bank Marketing dataset](https://archive.ics.uci.edu/dataset/222/bank+marketing). It contains 45,211 contact records from a Portuguese bank, spanning May 2008 through November 2010. The outcome is `y`. There are 16 original predictors.

- The first 27,126 records train the model. The next 9,042 calibrate probabilities. We evaluate the ranking on the last 9,043.
- We removed `duration` because a call must end before its length is known. We also excluded `contact`, `day`, `month` and `campaign` because their exact timing before list creation is unclear.
- Imputation, scaling and categorical encoding are fitted within the training pipeline. Across three expanding time windows, logistic regression narrowly beat histogram gradient boosting on mean average precision. We selected logistic regression with C = 0.1 and calibrated it on the middle period.

## Results on the latest records

Average precision rewards putting subscribers near the front of the list. It rose from 0.316 with equal scores to 0.454 with the first logistic model and 0.464 with the tuned model. At the actual decision point, the question is how many subscribers appear in the available 1,809 slots.

| Selection policy | Slots | Subscribers on list | Share subscribing | Estimated value after calls |
| --- | ---: | ---: | ---: | ---: |
| Random, expected | 1,809 | 571.33 | 31.6% | €53,515 |
| Ranked, observed | 1,809 | 909 | 50.2% | €87,282 |

The ranked list captured 31.8% of all 2,856 subscribers. Assuming €100 contribution per subscription and €2 per call gives an illustrative difference of **€33,767**, using the unrounded random expectation. Some customers might have subscribed without a call.

## Where the model needs scrutiny

- **Forecasting.** The selected records had a mean predicted probability of 22.0% and an observed rate of 50.2%. Refresh the estimates before using them to schedule staff.
- **An individual decision.** A prior campaign success helped one customer enter the list at rank 1,588. After we retrained without prior outcome, the rank dropped to 4,195 and the list contained 155 fewer subscribers overall. [Case explanation](visualizations/06_shap_selected_true_positive.png)
- **Age coverage.** Only 58 of 476 subscribers aged 60 or older made the list. Omitting age alone increased the total from 909 to 945 and raised coverage for older subscribers from 12.2% to 34.7%. Coverage for people under 30 fell from 61.1% to 43.6%. The [two feature checks](results/feature_checks.csv) are exploratory because they use a test period we had already examined.

For the pilot, randomly allocate eligible customers to current practice, original ranking or ranking without age. Keep contact permissions, offers, timing and capacity consistent. Track net contribution per eligible customer, including subscriptions without a call. Expand only if value improves and each age group meets a coverage target set before launch.

## How to run

**Colab.** Open the [notebook in Colab](https://colab.research.google.com/github/NhanNgocThach/VG-Bank-Marketing/blob/main/VG_notebook.ipynb) and run all cells in order. Alternatively, upload `VG_notebook.ipynb` to [Google Colab](https://colab.research.google.com/). If the runtime needs a package update, follow the first notebook section and restart the runtime.

**Local.** Open a terminal in the repository root with Python 3.11 or 3.12 and a fresh virtual environment. Run the following commands.

```sh
python -m pip install -r requirements.txt
python -m jupyter lab VG_notebook.ipynb
```

Choose **Restart Kernel and Run All Cells**. On first run, the notebook downloads the public UCI archive. For offline use, put the original semicolon-delimited file at `data/bank/bank-full.csv` first. No private account credentials are needed for the data. Small numerical changes can occur across library versions.

- `VG_notebook.ipynb` contains saved outputs, three SHAP explanations, subgroup checks and the model card.
- `VG_memo.pdf` is the two-page decision memo for the Director of Retail Marketing.
- `results/` and `visualizations/` contain the model outputs and figures. The four summary charts used on the site supplement the notebook plots.
- `index.html` is the project page. To view it locally, open it with the accompanying files and folders in place.

## Sources and tools

Moro, S., Rita, P., and Cortez, P. (2014). [Bank Marketing](https://doi.org/10.24432/C5K306). UCI Machine Learning Repository. [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). We transformed the original features and produced the analysis and charts. See also Moro, Laureano and Cortez (2011), [Using Data Mining for Bank Direct Marketing](https://hdl.handle.net/1822/14838). The web page adapts the [ISOM 835 course template](https://isom-835.vercel.app/project/template.html).

Python tools include pandas, NumPy, scikit-learn, SHAP, Matplotlib and seaborn. OpenAI Codex assisted with writing and debugging code, execution, figures, analysis checks and drafting. The notebook documents the chronological split, excluded fields, ranking metric, equal-score baseline and fixed-budget comparison.
