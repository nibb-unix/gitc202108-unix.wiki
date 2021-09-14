1.	ファイルが 1,2,3,...の順に表示されるのはB)の方。
```
$ paste results/ecoli.{?,1?}.htseq > ecoli.paste_all
```

2.	遺伝子にヒットしなかったリードの情報の行は、_で始まっているのでこれを除く。
grep –v はマッチする行を除いて出力する。
```
$ cut –f 1,2,4,6,8,10,12,14,16,18,20,22,24 ecoli.paste_all | grep -v '^_' > ecoli.count_all
```
