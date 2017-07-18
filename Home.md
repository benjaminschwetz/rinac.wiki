Welcome to the rinac wiki!

## Purpose
A package that provides easy-to-use tools to import, annotate and restructure data, exported from the iCinac software, in order to perform statistical analysis.

## Development
The latest version can be found on github: <https://github.com/benjaminschwetz/rinac>

## Installation

The devtools package needs to be installed. This can be done by running the following command in an R session:
```{r, eval=FALSE}
install.packages("devtools")
```

### Download and Installation via `devtools`

In R run:
```{r, eval=FALSE}
devtools::install_github("benjaminschwetz/rinac")
```
to download and install the package from github. It can then be loaded using
```{r, eval=FALSE}
library(rinac)
```

### Manual Download

Alternatively, go to <https://github.com/benjaminschwetz/rinac> and download the folder. Place it in a directory of your choice and load the package using
```{r, eval=FALSE}
devtools::load_all("/directory/")
```
## Functions

### `import_cinac()`
This function creates a *tidy* data frame from two files: an exported table from the iCinac and an annotation table. It makes use of the lower level functions: 

* `read_cinac()`
* `annotate_cinac()`




### `find_extremes()`
This function determines turn points in a series, using `pastecs::turnpoints()` and is compatible with `dplyr::filter()`




### `multiplot()`
An adaptation of the `multiplot` function found in the Cookbook for R




### `fmt_dcimals()`
A function to help formatting axis labels with `ggplot2`

**More information on the functions can be found in the code documentation**


## Development

Report issues here:
<https://github.com/benjaminschwetz/rinac/issues>




## License

GNU GPL 3.0: 
<https://github.com/benjaminschwetz/rinac/blob/master/LICENSE>
