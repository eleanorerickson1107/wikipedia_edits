# Wikipedia Edits
In the project, I am going to be looking into the edits on Wikipedia Articles from 2007-2008. I would like to answer these questions of:
1. *Can current events or trends be found in which articles get the most edits in a day?*

2. *Can users from certain countries dominate or influence edits?* 

3. *Could the data give us a reason why some teachers and professors say "you can't use Wikipedia as a source"?* (That is a question you can answer yourself)

## About the Dataset
This dataset is a public dataset on Big Query that contains submitted Wikipedia Edits from 2001-2010 (on Big Query: bigquery-public-data.samples.wikipedia). The dataset is from the Wikimedia Foundation. Each row of the dataset contains one submitted edit. For this dataset, I am using Coordinated Universal Time (UTC) for any groupings that involves time.

## Jupyter Notebook files
There are two Jupyter Notebook files:
1. `Wiki_Data.ipnyb` is all my Big Query code. If you are interested in trying this project yourself, run the code in Big Query NOT in the Jupyter Notebook (it probably will not work). Also change out my project name `tornado-1107` to your own.
2. `Wiki_dataset_exploring.ipynb` is Jupyter notebook and yes this should run in Jupyter notebook as long as you have the two .csv files within the project: `Edits_by_Day_2007-2008.csv` and `Events_by_Day_2007-2008.csv`. You can pick any date that is in 2007 or 2008 and find out which article got the most edits along with potentially a world event that happened that day and 3 days before and after your selected date. Follow the directions within the notebook and remember to set the dates in "mm-dd-yyyy". 

## The .csv files
I have provided a couple .csv files for the purpose of exploring the dataset yourself.
1. `Edits_by_Day_2007-2008.csv` is the articles that recieved the most edits in a day from 1/1/2007-12/31/2008. This is the same dataset generated in the Big Query called `tornado-1107.wikipedia_views.wikipedia_2007-2008_editted_articles_by_day` (Created: Dec 6, 2026, 21:20:40 UTC-6).
2. `Events_by_Day_2007-2008.csv` included world events that occured from 1/1/2007-12/31/2008. This is based on my own research and based on the results from `Edits_by_Day_2007-2008.csv`. Some articles that recieved the most edits in a day may be due to Wikipedia selecting them as the article of the day, I did NOT count this as a world event. I am interested in seeing trends and how world events can impact what article ends up getting the most edits.
3. The groupings is using Coordinated Universal Time (UTC)

## SQL-Code folder
This is a folder containing some scratch SQL and/or Big Query code that got me to `Wiki_Data.ipynb`. I just put any important code in there that I may or may not ended up using.

## AI Use
I used AI to help assist me in coding and any debugging. 

## TimeStamps of Datasets
The curated dataset, `tornado-1107.wikipedia_views.wikipedia_2007-2008_editted_articles`, was last updated (or ran) on 12/7/2026 18:47 (updated recently to add more columns but maintained same row count). Originally: 12/6/2026 20:24.

Timestamp of the Edits_by_Day_2007-2008.csv was Dec 6, 2026, 21:20

May 12, 2008 data was last updated on 12/8/2026 19:59.

