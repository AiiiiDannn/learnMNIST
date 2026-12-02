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
      0   69   39  804 3042    0 1142   62    5 1094   64
      1  203    3  223 1513    1  948   46    2 1258   50
      2  156    1  248   10 1328   63 1955   78   59  541
      3 2569    0   55   68    1  222   36   44   27   20
      4   66   24 3636   97  238   71 2979   33  120    6
      5   16   23  110  214 1983  314   11 2205  272 2364
      6  322  103  141  782   88 1343  184  147 2358  241
      7 2479    0   90   33    6   31   56    6   20   11
      8   22    4   29   41 1859  505    4 3153  199 2351
      9   21 6545  622  331  338  782  585  592  444  301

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
    PC1         -2.56e-03   6.46e-05   -39.6   <2e-16 ***
    PC2          4.91e-03   6.65e-05    73.9   <2e-16 ***
    PC3          1.04e-03   4.56e-05    22.9   <2e-16 ***
    PC4          3.00e-03   5.49e-05    54.7   <2e-16 ***
    PC5          1.61e-03   5.37e-05    29.9   <2e-16 ***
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

``` r

par(mfrow=c(4,4), mar=c(3,2,2,2))
tail(order(predict(m1, type="response")), 16) -> inds
for (i in 1:16)image(im1 <- matrix(allm$train$images[inds[i],], 28)[,28:1])
```

![](learnMNIST_files/figure-html/dig-1.png)
