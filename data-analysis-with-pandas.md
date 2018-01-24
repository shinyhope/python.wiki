### jupyter notebook mode 
- markdown
- code
### keyboard shortcuts

### numba
### seaborn
statistical data visualization

### import libraries

    import pandas as pd
    import numpy as np
    import matplotlib.pyplot as plt
    %matplotlib inline

### python
- list
    [1,2,3,4,5]
    type()
    len()
- dictionary
    menu = {"cheese": 1.99, "pizza": 5.24}
    key/value
- operators
    
- functions
    
### series
    # series object from a list / dicrionary 
    a = ["a", "b", "c", "d"]  
    pd.Series(a)  # display index/value
    b = {"monitor": "good", "mouse": "not good" }
    pd.Series(b)  # display key/value

    # attributes / method
    c = [1.22, 2.32, 3.42]
    d = pd.Series(c)
    d.sum()
    d.product()
    d.mean()

    # parameters and arguments
    fruit = []
    weekdays = []
    pd.Series (data = , key = )

    # read_csv(), .head() .tail()
    a = pd.read_csv("filename.csv", usecols = [""], squeeze = True)    
    a.head()
    a.tail()

    # built-in functions
    len(a)
    type(a)    
    dir(a)
    sorted(a)
    list(a)
    dict(a)
    max(a) / min(a)

    # more series attributes
    a.values
    a.index
    a.dtype
    a.is_unique
    a.ndim
    a.shape
    a.size    
    a.name = "blablabla"
    a.head()

    ### .sort_values()    
    a.sort_values(ascending = False).tail()

    ### inplace Param
    ### .sort_index()     
    a.sort_index(ascending = True, inplace = True)    

    ###  .get() 
    a.get("key", default(""))

    ###  Math Methods
    a.count()
    len(a)
    a.sum()
    a.mean()
    a.sum() / a.count() # = a.mean
    a.std()
    a.min()
    a.max()
    a.median()
    a.mode()
    a.describe()
    
    ###  .idxmax(), .idxmin() 
    a.max()
    a.min()
    a.idxmax() #=a[a.idxmax] = min
    a.idxmin() #=a[a.idxmin] = max
    
    ###  .value_counts()
    a.value_counts()
    a.value_counts().sum()
    a.count()
    a
    a.value_counts(ascending = True)
    
    ###  .apply()
    def classfy_perform():
        if x<100: 
            return "OK"
    a.apply(classfy_perform)
    a.apply(lambda sp : sp + 1 )
       
    ###  .map()        
    a_asd.map(a_types)
    ~.to_dict()

### dataframes
    a = pd.read_csv("filename.csv")

    # shared method, attributes
    a.shape
    a.type
    a.columns
    a.axes
    a.info() # summary 
    a.get_dtype_counts()    

    # differences
    pd.read_csv("filename.csv", index_col = "Date")
    b = pd.series([1,2,3])
    b.sum()
    rev.sum(axis = "index")
    rev.sum(axis = "columns")        

    # select one column
    
    # select two or more columns

    # add new column
    # broadcasting 
    # .value_counts()
    # drop rows
    # fill in null values .fillna()
    # .astype()
    # .sort_values()
    # .sort_index()
    # .rank()

### dataframes II

### dataframes III
 
### with text data

### multiindex

### groupby 

### merging joining concatenating

### dates and times

### panels
#### module + fetch panel
#### axes of panel
#### braket notation
#### .loc, .iloc, .ix
#### .major_xs()
#### .minor_xs()
#### .transpose()
#### .swapaxes()
### input and output

### visualization
#### .plot()
#### templates
#### bar graphs
#### pie charts
#### histograms

### options and settings