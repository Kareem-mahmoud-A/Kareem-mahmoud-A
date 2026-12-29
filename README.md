# Kareem Mahmoud

**Junior data analyst: Python, SQL, pandas.** Third-year AI student in Cairo, looking for a junior data analyst or AI/ML role.

I take one public dataset, ask one question of it, and report the answer in numbers you can check. Each project's README states what it needs to install; most ship a `requirements.txt`.

[Portfolio](https://kareem-mahmoud-a.github.io) · [LinkedIn](https://www.linkedin.com/in/kareem-mahmoud-14833533b) · [kareemalzouhary@gmail.com](mailto:kareemalzouhary@gmail.com)

## Selected projects

### [Olist commerce analytics](https://github.com/Kareem-mahmoud-A/olist-commerce-analytics)
E-commerce analytics and data engineering: a PostgreSQL warehouse built with dbt over two years of a Brazilian marketplace, tested at every layer, with every figure on the dashboard rebuilt from the raw CSVs by one command.

### [Predictive maintenance on NASA C-MAPSS](https://github.com/Kareem-mahmoud-A/cmapss-predictive-maintenance)
Remaining useful life for turbofan engines, built around the validation protocol that decides whether the number means anything, and the assumptions behind turning it into a maintenance decision.

### [Demand forecasting and stock policy](https://github.com/Kareem-mahmoud-A/demand-forecasting)
Time series work on two years of a UK online wholesaler, 3,983 products: a rolling-origin backtest, then a stock policy that shows whether the forecast improvement reaches the balance sheet at all.

### [Arabic legal RAG over Egyptian statutes](https://github.com/Kareem-mahmoud-A/arabic-legal-rag)
Retrieval-augmented answering over 378 in-force Egyptian laws and 22,998 articles. The answering layer is extractive, so every answer is the verbatim text of a real article, and the page refuses when the topic is outside the corpus.

### [Egypt crops and water](https://github.com/Kareem-mahmoud-A/egypt-crops-water)
Fifteen crops ranked by what a feddan earns against the irrigation water it drinks, built from CAPMAS, FAOSTAT and World Bank data. Tomatoes return 6.8 times what wheat returns for the same water.

## Other projects

Each of these asks one question of one public dataset and states where the answer stops holding.

| Project | Question | What it found |
| --- | --- | --- |
| [Online retail customer value](https://github.com/Kareem-mahmoud-A/online-retail-customer-value) | Who carries the revenue? | The top 10% of customers hold 61% of it, and 235 large accounts had gone quiet |
| [NYC 311 response times](https://github.com/Kareem-mahmoud-A/nyc-311-response-times) | How long does the city take to close a complaint? | Median 0.5 days across 94,801 requests; unsanitary conditions 19.5 days |
| [Egyptian Premier League: home advantage](https://github.com/Kareem-mahmoud-A/egyptian-premier-league-stats) | What is home advantage worth? | 1.42 points per game at home against 1.27 away, from 153 matches |
| [The same season, in SQL](https://github.com/Kareem-mahmoud-A/egyptian-premier-league-sql) | Can the league table be rebuilt from the results? | Ten queries on SQLite, from a CTE rebuild of the table to clean sheets |
| [Cairo air quality](https://github.com/Kareem-mahmoud-A/cairo-air-quality) | Does Cairo breathe on a traffic clock? | 346 of 365 days above the WHO dust guideline; NO2 follows the working week |
| [Arabic news classification (SANAD)](https://github.com/Kareem-mahmoud-A/sanad-arabic-news-classifier) | Can 141,600 Arabic articles be sorted into seven topics? | TF-IDF and a linear SVM get 95.4% of 14,160 held-out articles right, macro-F1 0.949; the fine-tuned transformer lost to it on this machine, and the README says why |
| [Bank term-deposit propensity](https://github.com/Kareem-mahmoud-A/bank-term-deposit-propensity) | Who should the bank call first? | Calling the top 10% the model ranks brings 66% conversions against 32% for random dialling; the `duration` column had to be dropped because it leaks the outcome |
| [Intrusion detection (NSL-KDD)](https://github.com/Kareem-mahmoud-A/nsl-kdd-intrusion-detection) | What catches attacks at a 1% false-alarm budget? | An isolation forest trained only on normal traffic catches 54% of attacks at 1% false positives, against 38% for supervised LightGBM on attack types it never saw |
| [Cairo PM2.5 forecast](https://github.com/Kareem-mahmoud-A/cairo-pm25-forecast) | Can tomorrow's dust be forecast? | A GRU beats "tomorrow looks like today" by only 3% over 8,760 test hours (MAE 6.38 against 6.59 µg/m³), and loses to it in autumn |
| [Waste classification (TrashNet)](https://github.com/Kareem-mahmoud-A/trashnet-waste-classifier) | Which bin does this belong in? | A CNN trained from scratch gets 68.4% of 380 held-out photos right (macro-F1 0.672) against 47.9% for a pixel baseline |

Smaller dashboards and browser apps, each a single page with its source and licence on it: [bank marketing campaign](https://github.com/Kareem-mahmoud-A/bank-marketing-dashboard), [GB grid carbon intensity](https://github.com/Kareem-mahmoud-A/grid-carbon-dashboard), [NYC 311 desk](https://github.com/Kareem-mahmoud-A/nyc-311-dashboard), [NBA Elo board](https://github.com/Kareem-mahmoud-A/nba-elo-dashboard), [global health atlas](https://github.com/Kareem-mahmoud-A/global-health-dashboard), [Egypt and MENA macro ledger](https://github.com/Kareem-mahmoud-A/egypt-macro-dashboard), [clinical assessment assistant](https://github.com/Kareem-mahmoud-A/medical-assessment-assistant).

Each repository's README gives the data source, the exact numbers it produces, and what the code does line by line.

## Tools

Python (pandas, NumPy, matplotlib) · SQL (SQLite, MySQL, PostgreSQL, dbt) · Power BI · Excel · scikit-learn and PyTorch from coursework.

## Also built

ZELL, a fashion e-commerce platform in Next.js, TypeScript and Firebase. A chest X-ray pneumonia classifier with DenseNet121 (84.94% test accuracy). A plant disease CNN written from scratch in PyTorch.
