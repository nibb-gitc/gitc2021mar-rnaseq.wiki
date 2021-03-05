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
* 同じ gffread ディレクトリ内にインストールされます
```
git clone https://github.com/gpertea/gffread
cd gffread
make release
```


6. [gffcompare](https://github.com/gpertea/gffcompare) を ```git``` および ```make``` コマンドでインストール
* 同じ gffcompare ディレクトリ内にインストールされます
```
git clone https://github.com/gpertea/gffcompare
cd gffcompare
make release
```

7. miniconda を利用して [BUSCO](https://busco.ezlab.org/) をインストール　**600MBの空き容量が必要です**
    * Minicondaは、Pythonの環境構築パッケージである Anacondaの縮小版です。必要最低限の物がパッケージされています
    * [Anaconda](https://ja.wikipedia.org/wiki/Anaconda_(Python%E3%83%87%E3%82%A3%E3%82%B9%E3%83%88%E3%83%AA%E3%83%93%E3%83%A5%E3%83%BC%E3%82%B7%E3%83%A7%E3%83%B3))　(Wikipedia) 
    * [Miniconda](https://docs.conda.io/en/latest/miniconda.html)（本家）

* 作業ディレクトリ miniconda を作成し、その中で作業します。
```
mkdir miniconda
cd miniconda
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
bash Miniconda3-latest-Linux-x86_64.sh
　（インストール、問いかけにはすべてyesをタイプしてEnterキーを押す）
```
* ホームディレクトリのminiconda3/bin 内 ```~/miniconda3/bin``` にインストールされます。各自必要なら ```.bash_profile``` などを編集してパスを追加しましょう。ここでは全てフルパスで記述します。
```
~/miniconda3/bin/conda init `basename ${SHELL}`
~/miniconda3/bin/conda config --set auto_activate_base false

（ここでUbutu~を再起動）

conda activate base
```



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
