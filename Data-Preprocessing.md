# What is Machine Learning?
Machine Learning is a field of computer science that gives computers the ability to learn without being explicitly programmed. This is done through algorithms that learn from data you have trained them on. 

## Table of Contents
* [Importing Data](#importing-data)
* [Missing Data](#missing-data)
* [Categorical Data & Label Encoding](#categorical-data--label-encoding)
* [Dummy Encoding](#dummy-encoding)
* [Splitting the Dataset](#splitting-the-dataset)
* [Feature Scaling](#feature-scaling)

## Data Preprocessing
This is a core fundamental of a Machine Learning model. It is used to ensure that your data is prepared correctly for the model to accept the data from your dataset or database. 

Preprocessing your data can be different for every model and dataset that is being used, it's important to understand the following rules when doing this.

### Importing Data
By far the most important step - importing the data. This can be done simply by using the pandas library via the [.read_csv](https://pandas.pydata.org/pandas-docs/stable/generated/pandas.read_csv.html) function.

Here is an example:
```python
# Importing the dataset
dataset = pd.read_csv('data.csv')
```

From there, you need to make sure the dependent variables and independent variables are being selected correctly.

A dependent variable (DV) – is a variable that you are trying to explain. For example: How does a person’s salary change with the years of experience they have.

An independent variable (IV) – is a variable that is causing the dependent variable to change. 

![dataset example](https://acius.co.uk/wp-content/themes/acius/machine_learning/imgs/ml/dataset-example.png)

We can use the pandas [.iloc](http://pandas.pydata.org/pandas-docs/version/0.17.0/generated/pandas.DataFrame.iloc.html) function to output all columns and rows for both variables. To get the values we would add .values to the end of the function.

```python
# Outputs the columns Country -> Salary + all it's values - Independent Variable (IV)
X = dataset.iloc[:, :-1].values

# Outputs the last column + all its values - Dependent Variable (DV)
y = dataset.iloc[:, 3].values
```

### Missing Data
Sometimes our dataset will have empty fields. In order to prevent any errors with our models we need to occupy this space. One method is to fill them with the mean of each column. This can be done using the [imputer class](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.Imputer.html) from the Scikit-Learn library.

```python
# Import library and class
from sklearn.preprocessing import Imputer

# Initalize Imputer
imputer = Imputer(missing_values="NaN", strategy="mean", axis=0)

# Grab only the columns with the missing data
imputer = imputer.fit(X[:, 1:3])

# Replace the missing fields of data with the mean of the column
X[:, 1:3] = imputer.transform(X[:, 1:3])
```

### Categorical Data & Label Encoding
If your categorical data isn't a set of numbers, this needs to be converted to allow them to be recognised within our models. This can be done using the classes [Label Encoding](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.LabelEncoder.html) and [One Hot Encoder](http://scikit-learn.org/stable/modules/generated/sklearn.preprocessing.OneHotEncoder.html) from the Scikit-Learn library.

```python
# Import library and classes
from sklearn.preprocessing import LabelEncoder, OneHotEncoder

# Initalize LabelEncoder for IV
labelEncoder_X = LabelEncoder()

# Change IV Values to an array of 'label numbers' & add them to X
X[:, 0] = labelEncoder_X.fit_transform(X[:, 0])

# Split the IV into 3 separate columns - only first column
oneHotEncoder = OneHotEncoder(categorical_features=[0])

# Initalize OneHotEncoder for IV & convert to array
X = oneHotEncoder.fit_transform(X).toarray()

# Initalize LabelEncoder for DV
labelEncoder_y = LabelEncoder()

# As yes & no responses - don't need to OneHotEncoder DV (binary responses)
y = labelEncoder_y.fit_transform(y)
```

### Dummy Encoding



### Splitting the Dataset



### Feature Scaling


