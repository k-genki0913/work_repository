# Volatility Framework

メモリ解析ツール

## インストール方法

1. Githubからcloneする  
https://github.com/volatilityfoundation/volatility3

```bash
cd $HOME
git clone https://github.com/volatilityfoundation/volatility3
```

2. PATHを通す ※zsh環境の設定を記載  
```bash
cd $HOME
echo "export PATH=$PATH:$HOME/volatility3" >> ~/.zshrc
source ~/.zshrc
```

PATHを通すことで、システム内すべてから`vol.py`コマンドを実行できるようになる

## プラグイン

### windows.info.Info

Windows OSに関する基本情報を表示する  
以下コマンドを実行することでプラグインのインストールから調査まで実行される

```bash
vol.py -f [対象ファイル] windows.info.Info
```

### windows.pslist.PsList

Windows OSに関する現在活動中のプロセス一覧を表示できる

```bash
vol.py -f [対象ファイル] windows.pslist.PsList
```

#### PsListで表示されているプロセスから実行可能コードを抽出

```bash
vol.py -f [対象ファイル] windows.pslist.PsList --pid [プロセスID] --dump
```

### windows.psscan.PsScan

Windows OSに関するメモリに残っているすべてのプロセス(消去されたものも含めて)を表示する

```bash
vol.py -f [対象ファイル] windows.psscan.PsScan
```

### windows.pstree.PsTree

プロセスツリーを表示する

```bash
vol.py -f [対象ファイル] windows.pstree.PsTree
```

### windows.cmdline.CmdLine

特定のプロセス実行時のコマンドラインを表示する

```bash
vol.py -f [対象ファイル] windows.cmdline.CmdLine --pid [プロセスID]
```

### windows.dumpfiles.DumpFiles

メモリに読み込まれた使用可能な状態になったファイルを網羅的に抽出する

#### プロセスID
```bash
vol.py -f [ファイル名] windows.dumpfiles.DumpFiles --pid [プロセスID]
```

#### 物理オフセット
```bash
vol.py -f [ファイル名] windows.dumpfiles.Dumpfiles --physaddr [物理オフセット]
```

### windows.memmap.Memmap

プロセスが使用するメモリ用域全体を抽出する

```bash
vol.py -f [対象ファイル] windows.memmap.Memmap --pid [プロセスID] --dump
```

### windows.handles.Handles

指定プロセスが保持しているハンドル情報を表示

```bash
vol.py -f [対象ファイル] windows.handles.Handles --pid [プロセスID]
```

### windows.filescan.FileScan

メモリ上に展開されたファイルのデータを一覧表示する

```bash
vol.py -f [対象ファイル] windows.filescan.FileScan
```