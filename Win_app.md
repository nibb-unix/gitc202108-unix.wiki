### windows WSLでの環境構築

NGS解析入門で使用する各ソフトウェアを、Windows10 で使用するための設定方法です。<br>
なお、事前に Windows Subsystem for Linux （WSL）がインストールされていることが前提です。<br>
WSL/WSL2 のいずれでも構いません。

参考）https://docs.microsoft.com/ja-jp/windows/wsl/install-win10

以下、使用したディストリビューションは Ubuntu 18.04 LTS です。

***

0. WSLとWindowsのディレクトリ位置

WSLを起動するとカレントディレクトリが /mnt/c/Users/(Windowsのユーザー名） になります。<br>
これはWindowsでいうところの 「C:\ユーザー\ユーザー名」 にあたります。<br>
WSLでのホームフォルダは /home/ユーザー名 であり、起動時のカレントディレクトリとは異なります。

lsコマンドで確認すると、デスクトップやダウンロードが見えます。<br>
Windowsのデスクトップに置いたファイルをWSLで扱いたい場合、以下のディレクトリを参照します。<br>
```
/mnt/c/Users/ユーザー名/Desktop/
```
1. Ubuntuの更新

WSL上で以下のコマンドを順番に実行します。
```
sudo apt install emacs
```

完了したら確認をしましょう。
```
emacs --version
```
バージョン表記がされれば成功です。今回インストールしたemacsは"テキストエディタ"というコマで実行します。


sudo apt dist-upgrade は更新されたファイルをDLしてアップデートします。時間がかかる場合があります

2. aptコマンドを利用してemacs(テキストエディタ)をインストール

WSL上で以下のコマンドを順番に実行します。
```
sudo apt update
sudo apt dist-upgrade
```

3. パスを通す

DLしたバイナリ形式のファイルや、pip（Pythonパッケージのユーティリティ）でインストールしたファイルは、bashから参照できないのでパスを通します。<br>
~/.bash_profile を作成・編集し、以下を記載して保存します。
```
PATH=$PATH:~/bin
PATH=$PATH:~/.local/bin
export PATH
```
その後、.bash_profile の内容を反映させます。
```
source ~/.bash_profile
```
また、ホームディレクトリに bin ディレクトリを作成しておきましょう。
```
mkdir ~/bin
```

4. バイナリで実行できるファイルの準備

以下のソフトウェアをダウンロードします。

bowtie2	http://bowtie-bio.sourceforge.net/bowtie2/index.shtml<br>
seqkit	https://bioinf.shenwei.me/seqkit/download/<br>
sratoolkit  https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software

OSを選択する場合、「Ubuntu/Debian」または「Linux」を選んでください。これらのソフトウェアはWSL上で動作するので、Windows版を選択しても動作しません。<br>
DLしたファイルは、展開したあと、実行形式のファイルを ~/bin に置きます。

5. pipでインストールできるファイルの準備

Pythonで動かすソフトウェアを準備します。まずはpip3をインストールします。（実行に長い時間がかかることがあります）
```
sudo apt install python3-pip
```
（注：Ubuntu 18.04 はPython2とPython3環境が混在しています。pipコマンドはPython2を、pip3コマンドはPython3をデフォルトで呼び出します。<br>
Python2は事実上使用しないので、Python3で以下説明を行います）

次に、以下のソフトウェアをpip3でインストールします。

cutadapt
```
　python3 -m pip install --user --upgrade cutadapt
```
HTSeq
```	
　pip3 install HTSeq
```
（この方法でインストールされたファイルは  ~/.local/bin に置かれます。）

6. samtools のインストール

samtoolsのインストールはバイナリがなく、ソースファイルからmakeする必要があります。<br>
また、WSLは必要最低限のライブラリーしか入っていないので、makeをした際にエラーが出るたびに、ライブラリーをaptを用いてインストールする必要があります。

まず、samtoolsのサイトからソースをダウンロードします。（2020/11/13現在のバージョンは 1.11です）
http://www.htslib.org/download/

ファイルを適当な場所に置いて、解凍します。
```
tar xfv samtools-1.11.tar.bz2
```
解凍したディレクトリに移動します。
```
cd samtools-1.11
```
./configureを実行します。
```
./configure
```
prefixは必要な場合に付けてください。その後、makeします。
```
make
```
デフォルトのUbuntu 18.04の場合、ライブラリーが見つからずエラーで止まります。
逐次必要なライブラリーをインストールします。（以下は一例です）
```
sudo apt install zlib1g-dev
sudo apt install libncurses5-dev
sudo apt install libbz2-dev
sudo apt install liblzma-dev
sudo apt install libcurl4-nss-dev
```
最後にmakeでエラーが出なければOKです。フォルダに samtools という実行形式のファイルができているはずなので、~/bin にコピーしましょう。
```
cp samtools ~/bin/
```
6. ソフトウェアの確認

それぞれのソフトウェアがインストールされているかどうかを確認してください。
```
which (command-name)
```
とすることで、インストールされているかどうか、あるならばどこのpathにあるかを確認できるでしょう。


7. GUIで動かすソフトウェアのインストール

以下の２つのソフトウェアはWindowsのGUIで動作します。

R　https://cran.r-project.org<br>
FastQC　https://www.bioinformatics.babraham.ac.uk/projects/fastqc/

それぞれのWindows版をDLし、インストールを行ってください。FastQCは追加でJavaランタイムが必要な場合があります。