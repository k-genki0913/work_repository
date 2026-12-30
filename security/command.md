# コマンド一覧メモ

## パッケージ管理
### apt
- `apt update`: ローカル環境のaptパッケージ情報(リスト)を最新化する
- `apt upgrade`: ローカル環境のaptパッケージ情報を元に、aptでインストール済みのパッケージをアップグレードする
- `apt autoremove`: ローカル環境で不要になった依存パッケージを削除する
- `apt autoremove --dry-run`: `apt autoremove`で削除対象のパッケージを表示する(削除はされない)

## Kali linux
### コマンド
- `modinfo モジュール名`: モジュールの詳細情報を表示する
- `modprobe モジュール名`: モジュールの依存関係を解決しながらロードする
- `lsmod`: Linuxカーネルにロードされているカーネルモジュールの一覧を表示
- `id`: 現在のユーザーのUID, GID, 所属グループを表示する
- `ls -ldn`: 指定したディレクトリの所有者とグループなど詳細情報を表示する
- `ssh ユーザー名@ipアドレス`: 対象サーバーへ対象ユーザーへSSH接続する
- `timedatectl`: 現在のシステム時刻・タイムゾーン・NTP同期などの状況を一覧表示する  
　　　　　　　　　　※`timedatectl status`と同じ処理
- `timedatectl set-timezone タイムゾーン`: システムのタイムゾーンを指定したタイムゾーンへ変更する
- `whoami`: コマンドを実行しているユーザー名を表示する
- `passwd`: パスワードを変更するコマンド
- `file`: ファイルの形式を判別する
- `shasum -a [ハッシュ関数]　[ファイル名]`: 対象ファイルを指定したハッシュ関数でハッシュ化する
- `unzip`: zipファイルを解凍する
- `wc -l [対象ファイル]`: 対象ファイルの行数をカウントする
- `awk [オプション] 'パターン {アクション}' ファイル名`: 
  - `フィールド`: 区切り文字で区切った列の値
    - `$0`: 行全体
    - `$1, $2`: 各列
    - `$NF`: 最後の列(NFはその行の行数)
    - `NR`: 現在の行番号
  - `オプション`:
    - `F`: 区切り文字を指定できる
  - `パターン(条件)`: どの行を対象にするか(省略すると全行が対象)
  - `アクション(処理)`: 対象行に何をするか(省略すると行全体を表示)
    - `print`: 表示する
- `uniq -c`: 出現回数を数える

### 設定
- `dpkg-reconfigure locales`: Linuxの言語・文字コードなどのロケール設定を再選択・再生成する
- `update-locale LANG=ja_JP.UTF-8`: Linux全体の規定ロケール(/etc/default/locale)を更新する(※事前にlocale生成が必要)
- `modinfo 9p 9pnet 9pnet_virtio`: 9p系カーネルモジュールの存在を確認する
- `modprobe 9pnet_virtio`: 9pnet_virtioモジュールをカーネルへ読み込む(依存する9p/9pnetも連動して読み込まれる)
- `lsmod | grep 9p`: 現在メモリ上に9p系モジュールが存在することを確認
- `grep 9p /proc/filesystems`: カーネルがマウント可能なファイルシステム一覧に9pが存在することを確認する
- `im-config -n fcitx5`: ユーザー環境(`~/.xinputrc`など)で使う規定のインプットメソッドフレームワークを`fcitx5`に切り替える  
※`-n`: 対話確認を省いて指定した名前をそのまま利用する

### インストールパッケージ
- `apt install spice-vdagent`: SPICE 仮想環境向けのゲストエージェント（クリップボード共有等）をインストールする
- `apt install bindfs`: UID/GID や権限を変換しながらディレクトリを再マウントする FUSE ツールを導入する
- `apt install --install-recommends fcitx5 fcitx5-mozc`:
  - `--install-recommends`: 必須依存だけでなく、推奨パッケージも一緒にインストールする
  - `fcitx`: 日本語などの入力切り替えを仲介するインプットメソッドフレームワーク(IM)  
  ターミナルやブラウザ、GUIアプリに入力したキーを変換候補へ渡す窓口になる
  - `fcitx5-mozc`: インプットメソッドフレームワークに設定する日本語変換エンジン(Mozc)  
  Google日本語入力のオープンソース版ベースで、実際の変換辞書や予測変換を担当する
- `apt install fonts-noto-cjk fonts-noto-cjk-extra`:
  - `fonts-noto-cjk`: 基本のCJK(Chinese, Japanese, Korean)フォントセット
  - `fonts-noto-cjk-extra`: 太さのバリエーションなど追加のフォントデータ  
  UIやドキュメント表示の見た目を整える
