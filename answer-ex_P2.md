# 2021/06/30 現在 前回のもの(https://github.com/nibb-unix/gitc202011-unix/wiki/answer-ex_P1/) のコピペ

1.	セパレータはタブ(sep="\t")、ヘッダはなし(header=F)、1列目を行の名前として読み込む（row.names=1）。
```
> eco_rna <- read.table("ecoli.result_all", sep="\t", header=F, row.names=1)
```

2.	eco_rnaから2-13列目を抽出した行列を、1列目を抽出したベクトルで割る。
```
> eco_rna_tmp <- eco_rna[,2:13] / eco_rna[,1] * 1000
```

3.	eco_rnaの2-13列目を列方向にベクトルとして取り出してsum関数を適用する。
```
> eco_rna_readsum <- apply(eco_rna[,2:13], 2, sum)
```

4.	eco_rna_tmpを行方向のベクトルとみて、同じ要素数のベクトルeco_rna_readsumで割る。それを1,000,000倍する。その後、転置行列をとる。
```
> div <- function(x,y){x/y}
> eco_rna_rpkm0 <- apply(eco_rna_tmp, 1, div, eco_rna_readsum) * 1000000
> eco_rna_rpkm <- t(eco_rna_rpkm0)
```
（別解）行方向にベクトル演算をしたい場合、まず転置行列をとって列方向のベクトルとして演算した後（これは簡潔に書ける）、再度転置行列をとる方法もある（結果を比べてみよ）。
```
> eco_rna_rpkm2 <- t(t(eco_rna_tmp) / eco_rna_readsum) * 1000000
```
