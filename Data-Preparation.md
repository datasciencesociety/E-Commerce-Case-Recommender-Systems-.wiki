For this stage of the task, we explored the data in several environments including R, Jupyter Notebook and KNIME. 

### Data Prep with KNIME

#### DataSet

We created a workflow in KNIME using only two of the datasets (event.csv and item_props.csv)
1. The two csv files item_props1.csv and item_props2.csv are united
2. The duplicates (around 200) in events.csv are removed
3. Timestamp converted into date and time
4. Calculating the week number based on the timestamp
5. Unique items are extracted from item_props and unique weeks are cross-joined with the items in a new dataset so that the events can be easily mapped with each item with its state of properties
6. Rare properties removal ( in under 350 items) which leads to reduced dimensionality (50%) -> 600 unique properties

![KNIME Data Prep Workflow](https://github.com/datasciencesociety/E-Commerce-Case-Recommender-Systems-/blob/master/KNIME%20Data%20Prep/E-Commerce%20Case%20Workflow%20KNIME.jpg)

#### Feature Selection
1. Additional feature selection could be performed in regard to the better classification model

[Data Prep E-Commerce-Case in KNIME](https://github.com/datasciencesociety/E-Commerce-Case-Recommender-Systems-/tree/master/KNIME%20Data%20Prep)


### Data Prep with Python
[E-Commerce Case in Python](https://github.com/datasciencesociety/E-Commerce-Case-Recommender-Systems-/blob/master/recommender.ipynb)

#### DataSet

### Data Prep with R
1. Merge all three datasets together by using week indicator derived all relevant datasets (events and items_ props)
2. Preserve availability and category_id
3. Look into key visualisations (data exploration) of merged datasets

#### DataSet

[E-Commerce-Case in R](https://github.com/datasciencesociety/E-Commerce-Case-Recommender-Systems-/blob/master/R/03.DataPrep.R)
