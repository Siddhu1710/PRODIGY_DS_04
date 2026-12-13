# Twitter Sentiment Analysis

Task 4 of my data science internship at Prodigy InfoTech, May 2024. The brief was to explore sentiment in social media data.

The notebook looks at tweets about games and brands that already have a sentiment label. It starts with 74,682 tweets and keeps 71,656 after removing empty and duplicate rows.

## Results

| Sentiment | All tweets | Tweets about Microsoft |
|:--|--:|--:|
| Negative | 21,698 (30%) | 748 (32%) |
| Positive | 19,713 (28%) | 573 (25%) |
| Neutral | 17,708 (25%) | 816 (35%) |
| Irrelevant | 12,537 (17%) | 167 (7%) |

Negative was the most common label overall, while tweets about Microsoft were most often neutral. The notebook shows these as a bar chart and a pie chart.

The labels come from the dataset. The notebook counts them and doesn't train a model.

## Running it

1. Download `twitter_training.csv` from [Kaggle](https://www.kaggle.com/datasets/jp797498e/twitter-entity-sentiment-analysis) and put it next to the notebook. It isn't included here.
2. Install the packages with `pip install pandas matplotlib textblob jupyter`.
3. Open [`prodigy_task_4.ipynb`](prodigy_task_4.ipynb) and run the cells.

To look at another brand, change `Microsoft` in the notebook.

## Other internship tasks

[Task 1: Population](https://github.com/Siddhu1710/PRODIGY_DS_01) · [Task 2: Titanic](https://github.com/Siddhu1710/PRODIGY_DS_02) · [Task 3: Decision tree](https://github.com/Siddhu1710/PRODIGY_DS_03) · [Task 5: US accidents](https://github.com/Siddhu1710/PRODIGY_DS_05)
