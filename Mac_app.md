### Macに解析用ソフトウェアをインストール

1. [Mac UNIX環境構築ガイド](https://github.com/nibb-unix/gitc202108-unix/blob/main/documents/terminal.pdf) に従って、Command Line Tools と Homebrew をインストール

2. Homebrew の formula を最新のものに更新
```
brew update
```

3. Homebrew に生物学用のformulaが収録されている brewsci/bio を tap で追加する
```
brew tap brewsci/bio
```

4. Homebrew を用いて各種ソフトウェアをインストール

```
brew install bowtie2
brew install fastqc (未インストールの場合）
brew install seqkit
brew install cutadapt
brew install sratoolkit
brew install samtools
brew install emacs
```

5. Homebrew を用いて python3系をインストール

```
brew install python3
```

6. python3 と pip3 がインストールされたか確認、Python 3.8.1、pip 20.0.2... 等と出ればOK

```
python3 -V
pip3 -V
```

7. pip3 で pythonの数値計算用ライブラリ numpy をインストール
```
pip3 install numpy
```

8. pip3 でHTSeqをインストール
```
pip3 install HTSeq
```

#### 参考：
* [Homebrew(パッケージ管理システム）(wikipedia)](https://ja.wikipedia.org/wiki/Homebrew_(%E3%83%91%E3%83%83%E3%82%B1%E3%83%BC%E3%82%B8%E7%AE%A1%E7%90%86%E3%82%B7%E3%82%B9%E3%83%86%E3%83%A0))
* [Homebrewの使い方と用語集](https://github.com/nibb-unix/gitc202108-unix/blob/main/documents/brew.pdf)
* [python (wikipedia)](https://ja.wikipedia.org/wiki/Python)
* [pip (wikipedia)](https://ja.wikipedia.org/wiki/Pip)

