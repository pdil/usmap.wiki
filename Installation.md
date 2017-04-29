Installation is simple with `usmap`.

In an `R` console, type the following code:
```{r}
install.packages("usmap")
```

This will install the most [current version](https://cran.r-project.org/package=usmap) of `usmap` from CRAN. The CRAN version will be the most stable available build and will result in the fewest possible issues since it will have been thoroughly tested and vetted by members of CRAN.

If you are daring then you can also install the current developer build of `usmap`. This will include all code as of the most [recent commit](https://github.com/pdil/usmap/commits/master) so it will be very current. The developer build is not at all guaranteed to work and may break things in your code, so it is only recommended to be used if you are testing, contributing, or really need that one feature that hasn't been submitted to CRAN yet.

To install this version use the following code:
```{r}
# install.packages("devtools")
devtools::install_github("pdil/usmap")
```

Make sure you have the `devtools` package installed.

Feel free to [email me](mailto:paolo@dilorenzo.pl) if you have any questions about installing `usmap` on your computer. [This blog post](https://csgillespie.wordpress.com/2010/11/06/installing-r-packages/) also does a good job of explaining some details around installing `R` packages.