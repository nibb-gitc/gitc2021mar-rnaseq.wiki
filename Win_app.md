### windows WSLでの環境構築

GITC準備編で使用する各ソフトウェアを、Windows10 で使用するための設定方法です。<br>
なお、事前に Windows Subsystem for Linux （WSL）がインストールされていることが前提です。<br>
WSL/WSL2 のいずれでも構いません。

参考）https://docs.microsoft.com/ja-jp/windows/wsl/install-win10

以下、使用したディストリビューションは Ubuntu 18.04 LTS です。

***

0. WSLとWindowsのディレクトリ位置

* WSLを起動するとカレントディレクトリが /mnt/c/Users/(Windowsのユーザー名） になります。<br>これはWindowsでいうところの 「C:\ユーザー\ユーザー名」 にあたります。<br>
* WSLでのホームフォルダは /home/ユーザー名 であり、起動時のカレントディレクトリとは異なります。

* lsコマンドで確認すると、デスクトップやダウンロードが見えます。<br>
Windowsのデスクトップに置いたファイルをWSLで扱いたい場合、以下のディレクトリを参照します。<br>
```
/mnt/c/Users/ユーザー名/Desktop/
```
1. Ubuntuの更新

* WSL上で以下のコマンドを順番に実行します。
```
sudo apt update
sudo apt dist-upgrade  #（更新されたファイルをDLしてアップデートします。時間がかかる場合があります）
```

2. 続けて各種ソフトウェアのインストール
```
sudo apt install ncbi-blast+
sudo apt install diamond-aligner
sudo apt install bowtie2
sudo apt install samtools
sudo apt install cutadapt
sudo apt install salmon
sudo apt install stringtie
sudo apt install hisat2
```

3. pip3 をインストール
```
sudo apt install python3-pip
```

4. [stringtie](https://github.com/gpertea/stringtie) から、```prepDE.py``` および ```prepDE.py3``` をダウンロードしておく

5. [gffread](https://github.com/gpertea/gffread) を ```git``` および ```make``` コマンドでインストール
```
git clone https://github.com/gpertea/gffread
cd gffread
make release
```
* 同じ gffread ディレクトリ内にインストールされます

6. [gffcompare](https://github.com/gpertea/gffcompare) を ```git``` および ```make``` コマンドでインストール
```
git clone https://github.com/gpertea/gffcompare
cd gffcompare
make release
```
* 同じ gffcompare ディレクトリ内にインストールされます


1. パスを通す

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

3. バイナリで実行できるファイルの準備

以下のソフトウェアをダウンロードします。

bowtie2	http://bowtie-bio.sourceforge.net/bowtie2/index.shtml<br>
seqkit	https://bioinf.shenwei.me/seqkit/download/<br>
sratoolkit  https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=software

OSを選択する場合、「Ubuntu/Debian」または「Linux」を選んでください。これらのソフトウェアはWSL上で動作するので、Windows版を選択しても動作しません。<br>
DLしたファイルは、展開したあと、実行形式のファイルを ~/bin に置きます。
ls
