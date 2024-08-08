## Description
This module implements several helper routines, and some of the non-trivial ones (see below) should be reviewed.

## Source code

The source code for this module, `lenscat.utils`, is located on the GitHub repository as [utils.py](https://github.com/lenscat/lenscat/blob/main/lenscat/utils.py).

## Review items
### `convert_from_ICRS_to_healpy_convention`
See docstring in [here](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/utils.py#L113).
### `get_ra_dec_from_skymap`
See docstring in [here](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/utils.py#L135).
### `parse_skymap`
The function implemented [here](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/utils.py#L104) first tries to parse its input with [`parse_skymap_str`](https://github.com/lenscat/lenscat/blob/1077ad2ddf9e2ceacc8e2afb30f3f224a84fcd00/lenscat/utils.py#L58) to accommodate different possible/supported inputs. If that is successful, the function then simply calls the [`ligo.skymap.io.fits.read_skymap`](https://lscsoft.docs.ligo.org/ligo.skymap/io/fits.html#ligo.skymap.io.fits.read_sky_map) function in the reviewed package `ligo.skymap` to do the actual IO.