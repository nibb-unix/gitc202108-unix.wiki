# 2021/06/30 現在 前回のもの(https://github.com/nibb-unix/gitc202011-unix/wiki/answer-ex3/) のコピペ

### 復習問題３　統計学入門
### 1. 以下のシミュレートしたデータを使って、線形モデルのあてはめを行ってみる。

* 問1-1. 生成されたデータ`dataMatrix`の内容を確認し、barplot関数でstrain、repおよび残差で観察値`observed.value`を構成しているかを確認しなさい（ヒント：行列の転置が必要です）。

下記のresidualは乱数発生し得ているので毎回異なります。よって、下記residual、observed.valueは一例です。

```R
> dataMatrix
      genotype replicate    residual observed.value
 [1,]        3         2  0.08617822       5.086178
 [2,]        3         5 -0.36373252       7.636267
 [3,]        3         1 -0.64732017       3.352680
 [4,]        5         2 -0.13692730       6.863073
 [5,]        5         5 -0.71168865       9.288311
 [6,]        5         1  0.68113961       6.681140
 [7,]        7         2 -0.51255856       8.487441
 [8,]        7         5  0.23269009      12.232690
 [9,]        7         1 -0.13235088       7.867649

> barplot(t(dataMatrix[,1:3]), legend.text=c("residual", "replicate", "strain"))
```

* 問1-2.`dataFrame`、lm関数を使ってstrainを説明変数、valueを応答変数とする線形モデルのあてはめを行い、推定された係数を確認しなさい。
```R
> fm1 <- lm(value ~ strain, data=dataFrame)
> summary(fm1)

Call:
lm(formula = value ~ strain, data = dataFrame)

Residuals:
    Min      1Q  Median      3Q     Max 
-2.0057 -1.0418 -0.7478  1.6775  2.7034 

Coefficients:
              Estimate Std. Error t value Pr(>|t|)
(Intercept)      5.358      1.171   4.576  0.00379
strainstrain1    2.252      1.656   1.360  0.22263
strainstrain2    4.171      1.656   2.519  0.04536

Residual standard error: 2.028 on 6 degrees of freedom
Multiple R-squared:  0.5145,	Adjusted R-squared:  0.3526 
F-statistic: 3.179 on 2 and 6 DF,  p-value: 0.1144
```
* 問1-3. 同様にstrainとrepを説明変数とする線形モデルのあてはめを行い、推定された係数を確認しなさい。
```R
> fm2 <- lm(value ~ strain+rep, data=dataFrame)
> summary(fm2)

Call:
lm(formula = value ~ strain + rep, data = dataFrame)

Residuals:
       1        2        3        4        5        6        7        8        9 
 0.41506  0.05829 -0.47336 -0.06051 -0.54213  0.60263 -0.35456  0.48383 -0.12928 

Coefficients:
              Estimate Std. Error t value Pr(>|t|)
(Intercept)     4.6711     0.4467  10.456 0.000473
strainstrain1   2.2525     0.4894   4.603 0.010011
strainstrain2   4.1709     0.4894   8.523 0.001040
rep2            2.9069     0.4894   5.940 0.004029
rep3           -0.8451     0.4894  -1.727 0.159277

Residual standard error: 0.5994 on 4 degrees of freedom
Multiple R-squared:  0.9717,	Adjusted R-squared:  0.9435 
F-statistic: 34.37 on 4 and 4 DF,  p-value: 0.002353
```

#### 2. t検定における帰無仮説とp値をRを使って確認してみよう。
* 問2-1. nullPvaluesのヒストグラムを描き、この帰無仮説のもとのp値の分布を求めなさい。

```R
 hist(nullPvalues)
```
ヒストグラムのビンの幅を指定して再度ヒストグラムを描いてみる(breaks引数）。

```R
 hist(nullPvalues, breaks=seq(0,1, by=0.05))
```

* 問2-2. nullPvaluesのうち、0.05以下の検定はいくつあったか？　length, which等を使って確認しなさい。
```R
length(which(nullPvalues <= 0.05))
```

* 問2-3. このシミュレーションを再度行った際には同様な結果が得られるか？確認しなさい。
`sapply(1:1000, function(x) generate.null.t.test(200,3))`から再度行うことで確認できる。

```R
nullPvalues <- sapply(1:1000, function(x) generate.null.t.test(200,3))
hist(nullPvalues, breaks=seq(0,1, by=0.05))
length(which(nullPvalues <= 0.05))
```
（もう一歩踏み込んだ場合）上記を繰り返してp値が0.05以下となる頻度を調べてみる。

```R
NlowerThan0.05 <- sapply(1:100, function(x)
  length(which(sapply(1:1000, function(x) generate.null.t.test(200,3)) <= 0.05))
)
hist(NlowerThan0.05)
```