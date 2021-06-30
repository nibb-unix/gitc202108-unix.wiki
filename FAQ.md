## UNIX入門

#### cat の使いどころは？
 * cat コマンドで複数のファイルを指定し、出力先をリダイレクト「>」でファイル名にすれば、複数のファイルを結合することができる。```~/data/1_unix/exercise/``` にある「HUMAN」を含む fasta ファイルを結合して all_human.fasta というファイルを作成する。

```
cd ~/data/1_unix/exercise
cat *_HUMAN.fasta > all_human.fasta
```

#### ディレクトリのコピー

  * コピーしたいディレクトリ名の最後に「/」をつけると、そのディレクトリ内のファイルがコピーされ、ディレクトリそのものはコピーされない

```
cd ~/data/1_unix
mkdir unixtest
cp -r fastq unixtest
ls unixtest
  fastq
cp -r fastq/ unixtest　　### fastq ディレクトリ内のファイルが unixtest 内にコピーされる
ls unixtest
  CFT_mpos_1.fastq	CFT_urine_2.fastq	MG_mpos_3.fastq
  CFT_mpos_2.fastq	CFT_urine_3.fastq	MG_urine_1.fastq ...
```

#### brew と miniconda3 のおすすめはどちらですか

まず、brew と Miniconda ではその性質が異なります。
Miniconda とは、Anaconda の縮小版であり、本家 Anaconda とは、Python およびそのパッケージを管理するものです。Python 環境を整えるために Anaconda はあります。 Homebrew は、Python に限らず、Mac にあらゆるアプリケーションをインストールするものです。必要に応じて使い分けてください。筆者の Python 環境に関する推奨は conda よりも 「pyenv で Python 本体のバージョンを管理して、Python パッケージは pip でインストールする」です。



#### ファイル名に任意の文字列を「含まない」ものを指定する

  * ```~/data/1_unix/fastq``` 内で、「MG」で始まり「mpos」を含まず、.fastqで終わるファイルのリスト

```
ls MG_[!mpos]*.fastq
  MG_urine_1.fastq	MG_urine_2.fastq	MG_urine_3.fastq
```

#### Control-D と Control-C の違いは？

* Control-D はコマンドへの「入力の終わり」 (正確にはファイルの終わり、EOF = End Of File)　コマンドの途中で入力待ちの状態に「入力終了」を告げる
* Control-C は実行中のプロセスに割り込みシグナルを送ってプロセスを終了させる

## R入門
#### ```row.names=列番号``` で行の名前として指定した列では、その列の名前がなくなる
 * 「行の名前」として使われた列はデータフレームの変量としては取り除かれる。データではない列の名前も必要なくなるので消える