Data Science Tools
===================

**NOTE:   If you would like to suggest a tool to be added to this page please send a DM to Rocio on Slack with a link to the tool and a short description.**
* **Please limit suggestions to tools you have had some experience using**


# R

### IDEs
* [R-Studio](https://www.rstudio.com/) Just don't use R without this. Just don't..


### Packages
- [Hadley Wickham](https://github.com/hadley) Anything that this guy has made. Over the past [10 years](http://priceonomics.com/hadley-wickham-the-man-who-revolutionized-r/), he's made a bunch of tools that have made R a much less clunky language.
    - [ggplot2](http://ggplot2.org/) The best plotting. 
    - [ggvis](http://ggvis.rstudio.com/) An upcoming alternative to `ggplot2`; offers some nice features at the moment for web displays (including interactivity).
    - [dplyr](https://cran.rstudio.com/web/packages/dplyr/vignettes/introduction.html) An incredibly useful `data.frame` manipulation package. Supports all sorts of things like aggregation, grouping, and even lets you lazily evaluate manipulations of connections to SQL databases (or BQ!) 
    - [tidyr](https://github.com/hadley/tidyr) For making your data [tidy](http://vita.had.co.nz/papers/tidy-data.html). An extension of [reshape2](https://cran.r-project.org/web/packages/reshape2/index.html). 
    - [httr](https://github.com/hadley/httr) Simple manipulation of HTTP.
    - [rvest](https://github.com/hadley/rvest) Simple web scraping.  
- [bigrquery](https://github.com/rstats-db/bigrquery) A decent interface to BigQuery.
- [magrittr](https://github.com/smbache/magrittr) Understand this as soon as possible. It will make your life much easier. 
- [pipeR](https://github.com/renkun-ken/pipeR) A competing version of the `magrittr` package. Do the [tutorial](http://renkun.me/pipeR-tutorial/). 
- [rlist](http://renkun.me/rlist/) Like `dplyr` but for lists. 
- [data.table](https://www.datacamp.com/courses/data-table-data-manipulation-r-tutorial) Offers an alternative to data.frames, is very fast and incorporates some of the features of `dplyr` in its DF manipulation syntax.  Do the [tutorial](https://www.datacamp.com/courses/data-table-data-manipulation-r-tutorial).
- [purrr](https://github.com/hadley/purrr) Functional programming additions for R. Lets you do a lot of useful function composition/application easily.
- [sparkTable](https://github.com/alexkowa/sparkTable) Makes Tufte-style spark-* charts or tables. Compatible with shiny.
- [ShinyJS](https://github.com/daattali/shinyjs) Great for incorporating interactive javascript into Shiny apps and markdowns via R code.
* [caret](http://caret.r-forge.r-project.org/) Functional and easy package for prototyping and comparing different machine learning models. Streamlines, pre-processing, cross-validation, hyper-parameter tuning etc with minimal code




# Python

### IDEs
* [jupyter notebooks](https://ipython.org/notebook.html) Interactive workbooks for data analysis in Python
* [Rodeo](https://www.yhat.com/products/rodeo) Promising IDE similar to RStudio for data analysis in Python.  Still a fairly new project so may be buggy
* [PyCharm](https://www.jetbrains.com/pycharm/) Python IDE with integrated terminal and neat features such as smart autocomplete and SQL database interfaces


### Packages
- [pandas](http://pandas.pydata.org/) Data wrangling/manipulation
- [numpy](http://www.numpy.org/) and [scipy](https://www.scipy.org/) Data analysis and statistics tools
* [matplotlib](http://matplotlib.org/) Most commonly used library for data visualization and plotting
* [seaborn](https://web.stanford.edu/~mwaskom/software/seaborn/) For creating 'prettier' data visualizations
* [scikit-learn](http://scikit-learn.org/stable) Commonly used machine learning library

* [psycopg](http://initd.org/psycopg/) PostgreSQL adapter for Python. Easy to use and reliable
* [nltk](http://www.nltk.org/) Extensive library for doing natural language processing (NLP).  However to take advantage of different corpora they need to be downloaded separately using nltk.download()
* [itertools](https://docs.python.org/2/library/itertools.html) Extremely useful library for faster/efficient looping in Python.  Not the easiest for beginners, but read [this](http://jmduke.com/posts/a-gentle-introduction-to-itertools/) and give it a shot

# Spark

- [Data Bricks powered by Spark] (https://databricks.com/try-databricks) 
    * Free Community Edition that lets you spin up a small Spark cluster from any browser!

# APIs and Misc Resources

- [GeoNames](http://www.geonames.org/export/web-services.html) REST API that returns ZIP Codes, and other properties, from Lat/Lon points
- [Data Science Toolkit](http://www.datasciencetoolkit.org/) Variety of tools including Street Address to Coordinates, Coordinates to Political Areas, Coordinates to Statistics, and several Text parsing/sentiment tools.
- [FCC Census Block Conversions](https://www.fcc.gov/general/census-block-conversions-api) API for getting the census tract from a Lat/Lon
- [SoQL](https://dev.socrata.com/docs/functions/) Socrata, which hosts SF Open Data, has API access for every data set and a variety of SQL-like functions that make queries powerful
- [CitySDK](https://github.com/uscensusbureau/citysdk) The Census Bureau has a SDK package and [API](https://github.com/uscensusbureau/citysdk/blob/master/src/api/README.md). You'll have to sign up for a key, but it's free.


## R vs. Python - Which to use?
* You may have come across this so called wars between the two languages and endless forums/blog posts/articles discussing the merits between the two. Most people who argue one is "better" than the other usually has way more experience in the language they are rooting for. Read this [blog post] (http://wesmckinney.com/blog/the-problem-with-the-data-science-language-wars/) by Wes Mckinney (avid python and pandas developer) on the topic.  

  - [This KD Nuggets articles](http://www.kdnuggets.com/2015/05/r-vs-python-data-science.html) provides a nice overview on the pros and cons of the two languages.
  - In short there is no clear answer and it depends on your level and career goals.  
  - Personally, I code in both and use the language I think is best/fastest for the job at hand.  I feel that it has been advantageous to be able to use both since I can take advantage of the strengths each individual language has to offer.
  - If you are new to coding I recommend learning Python first since it is much more interpretable than R and is a true scripting language, which makes it easier to learn.

