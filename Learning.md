# Data Science Educational Resources

## R 
### Learning R 
  - [Stat 133 at Berkeley](http://www.stat.berkeley.edu/~s133/all2011.pdf)
  - [Advanced R](http://adv-r.had.co.nz/) Hadley Wickham's interactive companion for his Advanced R book. If you want to learn how the language actually works (including its weirdo 3-teired OO framework and what's *really* going on with its lazy evaluation), go here. The metaprogramming aspects are extremely useful (code that writes code!).
  - [Writing Fast R Code](http://datascienceplus.com/strategies-to-speedup-r-code/) Crucial. Naive for loops can be real bad in R. 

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

## Python
Python is powerful. You can do just about everything purely in Python.

### Packages
- Fancy plots with [seaborn](https://web.stanford.edu/~mwaskom/software/seaborn/)!
- Standard plots with [matplotlib](http://matplotlib.org/)!
- Data wrangling with [pandas](http://pandas.pydata.org/)!
- Maths ([numpy](http://www.numpy.org/)) and sciences ([scipy](https://www.scipy.org/))
- Machine learning with [scikit-learn](http://scikit-learn.org/stable)
- Workbooks with [ipython notebooks](https://ipython.org/notebook.html)


