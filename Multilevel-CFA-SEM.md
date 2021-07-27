# Multilevel CFA

- https://groups.google.com/g/lavaan/c/MzzmRLciXwA
- https://francish.netlify.app/post/multilevel-cfa-mlf/
``` r
library(lavaan)

model <- '
    level: 1
        fw =~ y1 + y2 + y3
        fw ~ x1 + x2 + x3
    level: 2
        fb =~ y1 + y2 + y3
        fb ~ w1 + w2
'

fit <- sem(model = model, data = Demo.twolevel, cluster = "cluster")
```
## Get prediction

```R
lavPredict(fit, level = 1) |> head()
#>              fw
#> [1,]  0.3477950
#> [2,] -1.1081867
#> [3,] -0.7223419
#> [4,] -0.1357647
#> [5,] -0.1405448
#> [6,] -0.6897045
lavPredict(fit, level = 2) |> head()
#>              fb
#> [1,]  0.2120073
#> [2,] -0.2403016
#> [3,] -1.8793882
#> [4,] -0.8920244
#> [5,]  0.0652589
#> [6,] -0.1636176
```

## Inspect
```R
lavInspect(fit, "icc")
#>    y1    y2    y3    x1    x2    x3 
#> 0.331 0.263 0.232 0.000 0.000 0.000
lavInspect(fit, "h1")
#> $within
#> $within$cov
#>    y1     y2     y3     x1     x2     x3    
#> y1  2.000                                   
#> y2  0.789  1.674                            
#> y3  0.749  0.564  1.557                     
#> x1  0.489  0.393  0.376  0.982              
#> x2  0.416  0.322  0.299  0.001  1.011       
#> x3  0.221  0.160  0.155 -0.006  0.008  1.045
#> 
#> $within$mean
#>     y1     y2     y3     x1     x2     x3 
#>  0.001 -0.002 -0.001 -0.007 -0.003  0.020 
#> 
#> 
#> $cluster
#> $cluster$cov
#>    y1     y2     y3     w1     w2    
#> y1  0.992                            
#> y2  0.668  0.598                     
#> y3  0.548  0.391  0.469              
#> w1  0.125  0.119  0.036  0.870       
#> w2  0.086  0.057  0.130 -0.128  0.931
#> 
#> $cluster$mean
#>     y1     y2     y3     w1     w2 
#>  0.019 -0.017 -0.043  0.052 -0.091
lavInspect(fit, "rsquare")
#> $within
#>    y1    y2    y3    fw 
#> 0.507 0.363 0.351 0.461 
#> 
#> $cluster
#>    y1    y2    y3    fb 
#> 0.942 0.800 0.684 0.036
```

# Cross level SEM interaction

Make some data:

``` r
n <- 100
k <- 3
x <- rnorm(n)
ID <- rep(seq_len(n), each = k)
x <- x[ID]
z <- rnorm(n * k)
z <- by(z, ID, scale) |> unlist()
y <- x + z + x * z + rnorm(n * k)
d <- data.frame(x, z, y, ID)
```

With `lme4`

``` r
library(lme4)
#> Loading required package: Matrix
m <- lmer(y ~ z * x + (1|ID), data = d)
#> boundary (singular) fit: see ?isSingular
summary(m)
#> Linear mixed model fit by REML ['lmerMod']
#> Formula: y ~ z * x + (1 | ID)
#>    Data: d
#> 
#> REML criterion at convergence: 870.5
#> 
#> Scaled residuals: 
#>      Min       1Q   Median       3Q      Max 
#> -2.74167 -0.67634  0.00919  0.71668  2.69797 
#> 
#> Random effects:
#>  Groups   Name        Variance Std.Dev.
#>  ID       (Intercept) 0.000    0.000   
#>  Residual             1.031    1.015   
#> Number of obs: 300, groups:  ID, 100
#> 
#> Fixed effects:
#>             Estimate Std. Error t value
#> (Intercept)  0.06070    0.05874   1.033
#> z            0.92257    0.07194  12.825
#> x            1.03975    0.06610  15.731
#> z:x          1.02876    0.08095  12.709
#> 
#> Correlation of Fixed Effects:
#>     (Intr) z      x     
#> z    0.000              
#> x   -0.063  0.000       
#> z:x  0.000 -0.063  0.000
#> optimizer (nloptwrap) convergence code: 0 (OK)
#> boundary (singular) fit: see ?isSingular
```

With `lavaan` (same)

``` r
library(lavaan)
#> This is lavaan 0.6-9
#> lavaan is FREE software! Please report any bugs.

mod <- "
level: 1
  y ~ z + x:z

level: 2
  y ~ x
"
fit <- sem(mod, data = d, cluster = "ID")
#> Warning in lav_object_post_check(object): lavaan WARNING: some estimated ov
#> variances are negative
summary(fit)
#> lavaan 0.6-9 ended normally after 18 iterations
#> 
#>   Estimator                                         ML
#>   Optimization method                           NLMINB
#>   Number of model parameters                         6
#>                                                       
#>   Number of observations                           300
#>   Number of clusters [ID]                          100
#>                                                       
#> Model Test User Model:
#>                                                       
#>   Test statistic                                 0.000
#>   Degrees of freedom                                 0
#> 
#> Parameter Estimates:
#> 
#>   Standard errors                             Standard
#>   Information                                 Observed
#>   Observed information based on                Hessian
#> 
#> 
#> Level 1 [within]:
#> 
#> Regressions:
#>                    Estimate  Std.Err  z-value  P(>|z|)
#>   y ~                                                 
#>     z                 0.923    0.073   12.667    0.000
#>     x:z               1.029    0.082   12.552    0.000
#> 
#> Intercepts:
#>                    Estimate  Std.Err  z-value  P(>|z|)
#>    .y                 0.000                           
#> 
#> Variances:
#>                    Estimate  Std.Err  z-value  P(>|z|)
#>    .y                 1.057    0.106   10.000    0.000
#> 
#> 
#> Level 2 [ID]:
#> 
#> Regressions:
#>                    Estimate  Std.Err  z-value  P(>|z|)
#>   y ~                                                 
#>     x                 1.040    0.063   16.494    0.000
#> 
#> Intercepts:
#>                    Estimate  Std.Err  z-value  P(>|z|)
#>    .y                 0.061    0.056    1.083    0.279
#> 
#> Variances:
#>                    Estimate  Std.Err  z-value  P(>|z|)
#>    .y                -0.040    0.057   -0.702    0.483
```

<sup>Created on 2021-07-27 by the [reprex package](https://reprex.tidyverse.org) (v2.0.0)</sup>

