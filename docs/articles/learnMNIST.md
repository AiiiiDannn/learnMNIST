# learnMNIST vignette 1

``` r

library(caret)
```

    3/47 packages newly attached/loaded, see sessionInfo() for details.

``` r

library(dslabs)
```

    1/0 packages newly attached/loaded, see sessionInfo() for details.

``` r

if (!exists("allm")) allm = read_mnist()
str(allm)
```

    List of 2
     $ train:List of 2
      ..$ images: int [1:60000, 1:784] 0 0 0 0 0 0 0 0 0 0 ...
      ..$ labels: int [1:60000] 5 0 4 1 9 2 1 3 1 4 ...
     $ test :List of 2
      ..$ images: int [1:10000, 1:784] 0 0 0 0 0 0 0 0 0 0 ...
      ..$ labels: int [1:10000] 7 2 1 0 4 1 4 9 5 9 ...

``` r

library(irlba)
```

    2/0 packages newly attached/loaded, see sessionInfo() for details.

``` r

pca = prcomp_irlba(allm$train$images*1.0, 5)
pairs(pca$x[,1:5], pch=".", col=factor(allm$train$labels))
```

![](learnMNIST_files/figure-html/chk1-1.png)

``` r

library(cluster)
```

    1/0 packages newly attached/loaded, see sessionInfo() for details.

``` r

cl1 = kmeans(pca$x, 10)
table(cl1$cluster-1, allm$train$labels)
```


           0    1    2    3    4    5    6    7    8    9
      0  211    3  224 1493    1  935   45    2 1281   50
      1 2571    0   57   68    1  230   36   43   27   20
      2   67   24 3632   90  234   70 2986   33  113    6
      3   21 6546  632  332  342  785  590  591  445  300
      4  152    1  243   11 1344   63 1933   83   61  545
      5  317  107  142  766   91 1332  195  152 2325  239
      6   22    4   28   41 1857  500    4 3143  199 2349
      7 2478    0   89   33    6   31   55    6   21   11
      8   15   24  108  217 1966  315   11 2207  270 2364
      9   69   33  803 3080    0 1160   63    5 1109   65

``` r

mydf = data.frame(y = ifelse(allm$train$labels==4, 1, 0), pca$x)
m1 = glm(y~., data=mydf, family="binomial")
summary(m1)
```


    Call:
    glm(formula = y ~ ., family = "binomial", data = mydf)

    Coefficients:
                 Estimate Std. Error z value Pr(>|z|)
    (Intercept) -4.55e+00   4.88e-02   -93.2   <2e-16 ***
    PC1          2.56e-03   6.46e-05    39.6   <2e-16 ***
    PC2          4.91e-03   6.65e-05    73.9   <2e-16 ***
    PC3          1.04e-03   4.56e-05    22.9   <2e-16 ***
    PC4         -3.00e-03   5.49e-05   -54.7   <2e-16 ***
    PC5         -1.61e-03   5.37e-05   -29.9   <2e-16 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 38311  on 59999  degrees of freedom
    Residual deviance: 23856  on 59994  degrees of freedom
    AIC: 23868

    Number of Fisher Scoring iterations: 8

``` r

boxplot(split(predict(m1, type="response"), mydf$y))
```

![](learnMNIST_files/figure-html/chk1-2.png)
