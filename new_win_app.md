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

WSL上で以下のコマンドを実行します。
```
sudo apt update
sudo apt dist-upgrade
```
sudo apt dist-upgrade は更新されたファイルをDLしてアップデートします。時間がかかる場合があります

2. 続けて各種ソフトウェアのインストール
```
sudo apt install emacs
sudo apt install bowtie2
sudo apt install samtools
sudo apt install cutadapt
```

3. パスを通す

DLしたバイナリ形式のファイルや、pip（Pythonパッケージのユーティリティ）でインストールしたファイルは、bashから参照できないのでパスを通します。<br>
パスの詳細についてはUNIX基本コマンドで触れていきます。<br>
~/.bash_profile を作成・編集し、以下を記載して保存します。

メモ帳で "bash_profile.txt"というファイルを作成します。ここではデスクトップに保存してください。
```
PATH=$PATH:~/bin
PATH=$PATH:~/.local/bin
export PATH
```
その後WSL2を起動し、cd コマンドでデスクトップに移動し、mvコマンドでホームディレクトリ(~)に"bash_profile.txt"を移動させます。
さらに"bash_profile.txt"という名前を".bash_profile"に変更します。
```
cd Desktop
mv bash_profile.txt ~/
cd ~/
mv bash_profile.txt .bash_profile
```

その後、.bash_profile の内容を反映させます。
```
source ~/.bash_profile
```
また、ホームディレクトリに bin ディレクトリを作成しておきましょう。
```
mkdir ~/bin
```

4. バイナリで実行できるファイル(seqkit)の準備

以下のソフトウェアをダウンロードします。

seqkit	https://bioinf.shenwei.me/seqkit/download/<br>
sratoolkit https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software

OSを選択する場合、「Ubuntu/Debian」または「Linux」を選んでください。これらのソフトウェアはWSL上で動作するので、Windows版を選択しても動作しません。<br>
DLしたファイルは、展開したあと、実行形式のファイルを ~/bin に置きます。

```
cd Downloads/
cp seqkit ~/bin
cp sratoolkit.2.10.9-ubuntu64/bin/* ~/bin/
```

5. pipでインストールできるファイルの準備

Pythonで動かすソフトウェアを準備します。まずはpip3をインストールします。（実行に長い時間がかかることがあります）
```
sudo apt install python3-pip
```
（注：Ubuntu 18.04 はPython2とPython3環境が混在しています。pipコマンドはPython2を、pip3コマンドはPython3をデフォルトで呼び出します。<br>
Python2は事実上使用しないので、Python3で以下説明を行います）

次に、以下のソフトウェアをpip3でインストールします。

cutadapt #version 3.4
```
　python3 -m pip install --user --upgrade cutadapt
```
（この方法でインストールされたファイルは  ~/.local/bin に置かれます。）