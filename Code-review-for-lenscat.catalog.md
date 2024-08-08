## Description
This module implements a python object `Catalog`, which inherits from astropy's data tables object `astropy.table.Table` and implements several new features. Those newly implemented features should be reviewed.

## Source code

The source code for this module, `lenscat.catalog`, is located on the GitHub repository as [catalog.py](https://github.com/lenscat/lenscat/blob/main/lenscat/catalog.py).

## Review items
### Crossmatching with a skymap
This feature is implemented as [`Catalog.crossmatch()`](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L101), which simply calls [`ligo.skymap.postprocess.crossmatch`](https://lscsoft.docs.ligo.org/ligo.skymap/postprocess/crossmatch.html#module-ligo.skymap.postprocess.crossmatch) in the reviewed package `ligo.skymap` to perform the actual crossmatching, and then format the result in a nice way.

### Filtering/searching the catalog
This feature is implemented as [`Catalog.search()`](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L70), which essentially calls internal functions to filter the table successively by different attributes, such as the [right ascension](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L34), the [declination](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L38), the [type of a lens](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L62), the [grading of a lens](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L66), and lastly the [redshift of a lens](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/catalog.py#L42) if available. 