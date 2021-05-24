

The factor.f() function in this toolbox combines R's factor() and cat() functions, look at their help for more info and see how factor.f() works below.


---------------------------------------------------------------------------------------------------------------------

factor.f <- function (x, by = NULL, breaks, labels = levels(tmp), include.lowest = FALSE, right = TRUE, verbose = FALSE)
{
    if (!is.null(by)) {
        FLOOR <- floor.f(min(x, na.rm = T), by)
        CEILING <- ceiling.f(max(x, na.rm = T), by)
        breaks <- seq(FLOOR, CEILING, by = by)
        MID <- seq(FLOOR + by/2, CEILING, by = by)
        x <- c(MID, x)
    }
    tmp <- cut(c(diff(breaks), x), breaks = breaks, include.lowest = include.lowest, right = right)
    if (verbose) {
        cat("\n")
        printf(breaks)
        printf(levels(tmp))
        cat("\n")
    }
    out <- factor(tmp, labels = labels)
    out <- out[-(1:length(diff(breaks)))]
    if (verbose) {
        catf("\n")
        printf(aggregate(list(x = x), list(x.factor = out), len))
        catf("\n")
        plot(x ~ out, xlab = "Factor", ylab = "Input")
    }
    if (!is.null(by))
        out[-(1:length(MID))]
    else out
}

---------------------------------------------------------------------------------------------------------------------


# Example latitude breaks
latBreaks <- c(50, 48, 47.5, 47, 46.5, 46, 45.5, 45, 44.5, 44, 43.5, 43, 42.5, 42, 41.5, 41, 40.5, 40, 39.5, 39, 38.5, 38, 37.5, 37, 36.5, 36, 35.5, 35, 34.5, 34.41, 34.122, 34, 33.5, 33, 32.5, 32)

# Create some random data
set.seed(707)
towLat = runif(length(2003:2019) * 100, 30, 52)  # Put some test lats outside of the lat breaks to test

# Create a data frame incorporating factor.f(), using verbose = TRUE will give a plot (the real data will not have extra tows between 48 and 50).
# Give the levels any name you like via the labels argument or just edit the level labels later.
# Using 'right = FALSE' is not the default in cut() - done here as an example of functionality.
testTowLat <- data.frame(Year = sort(rep(2003:2019, 100)), towLat = towLat, latFactor = factor.f(towLat, breaks = latBreaks, right = FALSE, verbose = TRUE))


# Note the set notation '[' does include the the number given and ')' does not include the number given
testTowLat[1:4, ]

   Year   towLat latFactor
1 2003 32.19880 [32,32.5)
2 2003 39.63675 [39.5,40)
3 2003 35.90515 [35.5,36)
4 2003 41.70467 [41.5,42)


str(testTowLat)
'data.frame':   1700 obs. of  3 variables:
 $ Year     : int  2003 2003 2003 2003 2003 2003 2003 2003 2003 2003 ...
 $ towLat   : num  32.2 39.6 35.9 41.7 46.7 ...
 $ latFactor: Factor w/ 35 levels "(32,32.5]","(32.5,33]",..: 1 18 10 22 32 29 35 NA 8 26 ...


table(testTowLat$latFactor, testTowLat$Year, useNA = "ifany")

              2003 2004 2005 2006 2007 2008 2009 2010 2011 2012 2013 2014 2015 2016 2017 2018 2019
  [32,32.5)      1    2    1    1    1    3    2    1    2    2 3    3    2    0    1    1    5
  [32.5,33)      4    3    5    4    3    1    2    1    2    4 1    1    2    1    1    4    2
  [33,33.5)      3    3    4    4    7    1    2    5    1    3 2    1    1    3    1    3    0
  [33.5,34)      6    0    2    1    2    2    1    2    2    3 0    3    4    3    3    4    1
  [34,34.1)      1    1    0    0    0    1    1    1    0    0 0    1    1    1    2    1    1
  [34.1,34.4)    0    2    1    1    0    2    0    0    1    2 2    1    1    0    1    1    2
  [34.4,34.5)    0    1    0    1    0    1    0    1    1    0 2    0    1    0    0    0    0
  [34.5,35)      1    3    1    2    1    2    3    6    1    1 3    4    1    0    1    2    3
  [35,35.5)      2    1    2    3    1    0    3    2    5    3 1    4    3    4    2    0    1
  [35.5,36)      3    4    0    5    2    2    5    2    1    1 5    4    2    2    1    3    1
  [36,36.5)      2    1    3    1    3    2    3    2    1    1 1    4    3    5    2    2    4
  [36.5,37)      4    1    4    2    6    2    2    3    2    2 4    3    1    2    2    1    3
  [37,37.5)      1    3    2    1    1    8    3    3    0    2 3    4    1    4    1    1    2
  [37.5,38)      5    3    2    5    0    5    2    1    2    3 1    4    6    0    2    2    2
  [38,38.5)      4    1    2    4    3    3    4    2    3    5 4    0    1    5    4    2    1
  [38.5,39)      0    1    0    3    2    1    0    1    0    4 1    2    2    2    6    0    4
  [39,39.5)      3    4    2    2    2    3    0    2    3    1 5    1    1    1    2    1    3
  [39.5,40)      3    6    3    3    1    3    3    1    4    3 5    4    3    0    1    1    1
  [40,40.5)      1    2    2    1    2    3    3    2    2    0 2    1    0    2    1    2    2
  [40.5,41)      2    0    1    1    1    3    0    3    7    1 3    2    1    3    4    3    1
  [41,41.5)      1    2    2    2    4    3    1    2    2    3 2    4    2    1    4    2    2
  [41.5,42)      4    2    2    4    4    2    4    2    2    2 2    1    6    3    1    0    2
  [42,42.5)      4    2    0    1    3    1    1    4    5    0 1    1    4    5    2    3    0
  [42.5,43)      1    3    3    1    2    1    2    4    2    3 1    0    3    3    2    0    3
  [43,43.5)      1    3    1    2    1    2    3    7    0    2 1    2    2    4    2    0    1
  [43.5,44)      1    4    3    1    2    1    2    0    3    3 6    1    3    1    1    4    1
  [44,44.5)      2    0    3    4    2    2    1    1    1    2 1    1    5    1    3    3    3
  [44.5,45)      3    2    2    0    4    4    1    2    2    2 5    3    2    3    2    3    1
  [45,45.5)      3    2    5    4    3    0    4    1    3    4 0    1    0    2    2    3    3
  [45.5,46)      2    2    3    2    4    2    1    3    4    4 2    1    1    4    3    4    2
  [46,46.5)      1    4    3    8    4    3    3    2    2    2 1    3    4    1    3    0    2
  [46.5,47)      3    1    3    0    3    2    8    1    2    1 1    4    2    1    0    1    5
  [47,47.5)      1    3    1    1    1    1    1    2    3    1 5    3    2    2    4    4    2
  [47.5,48)      0    4    1    1    1    1    3    2    1    3 2    1    1    3    1    4    0
  [48,50)       10   10    8   10   10    9    6   12   10    4 7   12    9    5   13   15    9
  <NA>          17   14   23   14   14   18   20   14   18 23   15   15   17   23   19   20   25


sum(table(testTowLat$latFactor, testTowLat$Year, useNA = "ifany"))
[1] 1700
