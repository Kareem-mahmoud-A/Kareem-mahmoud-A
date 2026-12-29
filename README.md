# Kareem Mahmoud

**Junior data analyst — Python, SQL, pandas.** Third-year AI student in Cairo, looking for a junior data analyst or AI/ML role.

I take one public dataset, ask one question of it, and report the answer in numbers you can check. Each project's README states what it needs to install; most ship a `requirements.txt`.

[Portfolio](https://kareem-mahmoud-a.github.io) · [LinkedIn](https://www.linkedin.com/in/kareem-mahmoud-14833533b) · [kareemalzouhary@gmail.com](mailto:kareemalzouhary@gmail.com)

## Data projects

| Project | Question | What it found |
| --- | --- | --- |
| [Greater Cairo apartment prices](https://github.com/Kareem-mahmoud-A/egyptian-housing-market) | What does a square metre cost in Cairo? | Median 49,383 EGP/m² across 6,937 listings; compounds ask 22% more, new cities 38% more |
| [Online retail customer value](https://github.com/Kareem-mahmoud-A/online-retail-customer-value) | Who carries the revenue? | The top 10% of customers hold 61% of it, and 235 large accounts had gone quiet |
| [NYC 311 response times](https://github.com/Kareem-mahmoud-A/nyc-311-response-times) | How long does the city take to close a complaint? | Median 0.5 days across 94,801 requests; unsanitary conditions 19.5 days |
| [Egyptian Premier League: home advantage](https://github.com/Kareem-mahmoud-A/egyptian-premier-league-stats) | What is home advantage worth? | 1.42 points per game at home against 1.27 away, from 153 matches |
| [The same season, in SQL](https://github.com/Kareem-mahmoud-A/egyptian-premier-league-sql) | Can the league table be rebuilt from the results? | Ten queries on SQLite, from a CTE rebuild of the table to clean sheets |
| [Cairo air quality](https://github.com/Kareem-mahmoud-A/cairo-air-quality) | Does Cairo breathe on a traffic clock? | 346 of 365 days above the WHO dust guideline; NO2 follows the working week |

## Machine learning projects

Each of these compares a strong model against a plain baseline on the same held-out split, and reports where the strong model loses.

| Project | Question | What it found |
| --- | --- | --- |
| [Arabic legal assistant (Egyptian law)](https://github.com/Kareem-mahmoud-A/arabic-legal-rag) | Can a legal answer cite the article instead of inventing one? | 378 in-force laws and 22,998 articles; the right article ranks first on 41% of 81 questions (56% in the top 3), and the page refuses when the topic is outside the corpus |
| [Arabic news classification (SANAD)](https://github.com/Kareem-mahmoud-A/sanad-arabic-news-classifier) | Can 141,600 Arabic articles be sorted into seven topics? | TF-IDF and a linear SVM get 95.4% of 14,160 held-out articles right, macro-F1 0.949; the fine-tuned transformer lost to it on this machine, and the README says why |
| [Bank term-deposit propensity](https://github.com/Kareem-mahmoud-A/bank-term-deposit-propensity) | Who should the bank call first? | Calling the top 10% the model ranks brings 66% conversions against 32% for random dialling; the `duration` column had to be dropped because it leaks the outcome |
| [Intrusion detection (NSL-KDD)](https://github.com/Kareem-mahmoud-A/nsl-kdd-intrusion-detection) | What catches attacks at a 1% false-alarm budget? | An isolation forest trained only on normal traffic catches 54% of attacks at 1% false positives, against 38% for supervised LightGBM on attack types it never saw |
| [Cairo PM2.5 forecast](https://github.com/Kareem-mahmoud-A/cairo-pm25-forecast) | Can tomorrow's dust be forecast? | A GRU beats "tomorrow looks like today" by only 3% over 8,760 test hours (MAE 6.38 against 6.59 µg/m³), and loses to it in autumn |
| [Waste classification (TrashNet)](https://github.com/Kareem-mahmoud-A/trashnet-waste-classifier) | Which bin does this belong in? | A CNN trained from scratch gets 68.4% of 380 held-out photos right (macro-F1 0.672) against 47.9% for a pixel baseline, and over-flags "trash": 0.90 recall, 0.38 precision |

Each repository's README gives the data source, the exact numbers it produces, and what the code does line by line.

## Tools

Python (pandas, NumPy, matplotlib) · SQL (SQLite, MySQL) · Power BI · Excel · scikit-learn and PyTorch from coursework.

## Also built

ZELL, a fashion e-commerce platform in Next.js, TypeScript and Firebase. A chest X-ray pneumonia classifier with DenseNet121 (84.94% test accuracy). A plant disease CNN written from scratch in PyTorch.
