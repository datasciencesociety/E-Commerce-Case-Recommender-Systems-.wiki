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

#### Feature Selection
1. Additional feature selection could be performed in regard to the better classification model


![KNIME Data Prep Workflow](https://github.com/datasciencesociety/E-Commerce-Case-Recommender-Systems-/blob/master/KNIME%20Data%20Prep/E-Commerce%20Case%20Workflow%20KNIME.jpg)

### Data Prep with Python
To be added

#### DataSet


### Data Prep with R
To be added

#### DataSet
