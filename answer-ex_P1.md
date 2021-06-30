# 2021/06/30 現在 前回のもの(https://github.com/nibb-unix/gitc202011-unix/wiki/answer-ex_P1/) のコピペ

1.	ファイルが 1,2,3,...の順に表示されるのはB)の方。
```
$ paste results/ecoli.{?,1?}.htseq > ecoli.paste_all
```

2.	遺伝子にヒットしなかったリードの情報の行は、_で始まっているのでこれを除く。
grep –v はマッチする行を除いて出力する。
```
$ cut –f 1,2,4,6,8,10,12,14,16,18,20,22,24 ecoli.paste_all | grep -v '^_' > ecoli.count_all
```

3.	長さは （終了位置）—（開始位置）＋１で計算される
```
$ awk '$3=="exon" {print $10, $5-$4+1}' ecoli.gtf | sed 's/[";]//g' > ecoli.gene_length
```

4.	行の先頭からアルファベット順に並べたい場合はsortのオプションは不要。また、join のキーがどちらも1列目であるときはjoinのオプションは不要。最後のsedコマンド中の```<TAB>```は、Control-v を押してからTab キーを押す。
```
$ sort ecoli.gene_length > ecoli.gene_length_sorted
$ join ecoli.gene_length_sorted  ecoli.count_all | sed 's/ /<TAB>/g' > ecoli.result_all
```
