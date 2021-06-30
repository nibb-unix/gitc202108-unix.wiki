### 主なUNIXコマンド早見表

|動作|コマンド|語源|用法|
|-|-|-|-|
|ディレクトリの内容をリスト表示|**ls**|LiSt|ls _directory_|
|現在のディレクトリを確認|**pwd**|Print Working Directory|pwd|
|ディレクトリを移動|**cd**|Change Directory|cd _directory_|
|ディレクトリを作成|**mkdir**|MaKe DIRectory|mkdir _directory_|
|ディレクトリを削除|**rmdir**|ReMove DIRectory|rmdir _directory_|
|ファイルの内容を表示|**less**|antonym of more|less _file_|
|ファイルの内容を一括表示|**cat**|ConcATinate|cat _file_|
|ファイルの先頭10行を表示|**head**|HEAD|head _file_|
|ファイルの末尾10行を表示|**tail**|TAIL|tail _file_|
|ファイルコピー|**cp**|CoPy|cp _file1_ _file2_|
|ファイル移動|**mv**|MoVe|mv f_file1_ _file2_|
|ファイル削除|**rm**|ReMove|rm _file_|
|ファイルの権限を変更|**chmod**|Change MODe|chmod u+x _file_|
|シンボリックリンクを作成|**ln -s**|LiNk|ln -s _file_ directory|
|ファイルの行数・単語数をカウント|**wc**|Word Count|wc _file_|
|ファイル内のパターン検索|**grep**|Global Regular Expression Print|grep _pattern_ _file_|
|ファイルの圧縮および解凍|**gzip**|-|gzip _file_<br>gzip -d _file.gz_|
|ファイルの圧縮および解凍|**bzip2**|-|bzip2 _file_<br>bzip2 -d _file.bz2_|
|複数ファイルをまとめる|**tar**|Tape ARchive|tar cvf _file.tar_<br>tar xvf _file.tar_|
|マシンの稼働状況をリアルタイム表示|**top**|TOP|top|
|実行中のジョブをID付きで表示|**jobs**|JOBS|jobs|
|ジョブをフォアグラウンドで実行|**fg**|ForeGround|fg %jobid|
|ジョブをバックグラウンドへ移行|**bg**|BackGround|bg %jobid|
|コマンドのマニュアルを表示|**man**|MANual|man command|
|引数の文字列/変数を表示|**echo**|ECHO|echo string|
|テキストエディタ(vi)を起動|**vi**|VIsual editor|vi|
|テキストエディタ(emacs)を起動|**emacs**|EMACS|emacs|
|暗号化された通信経路で別のマシンにログイン|**ssh**|Secure SHell|ssh _username@hostname_|
|暗号化された通信経路で別のマシンにファイルコピー|**scp**|Secure CoPy|scp _file1_ _username@hostname:file2_|
|ウェブサーバからファイルを取得|**curl**|Client for URLs|curl _url_|
|gitで管理されたリポジトリの取得|**git**|git|git clone _url_|
