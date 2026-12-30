# UTM インストール手順（Homebrew）

## 1. インストール

```bash
brew install --cask utm
```

### 失敗時のエラー記録（1回目）

```text
It appears Homebrew is already installed
```

* **原因・対処メモ:**
  * 過去にUTMをインストールし、アンインストール時にUTMのファイルやディレクトリが残っている

### 再インストール（2回目）

```bash
brew uninstall --cask utm
brew cleanup
brew install --cask utm
```

## 2. UTM CLI利用設定

### UTMをMacのターミナルで操作するために以下設定を行う

```bash
echo 'alias utmctl="/Applications/UTM.app/Contents/MacOS/utmctl"' >> ~/.zshrc
source ~/.zshrc
```

### 動作確認

```bash
which utmctl
utmctl list
```

## 3. 仮想マシン用Kali linux Installer取得
※これ以降は以下サイトを参考に進めた
https://zenn.dev/take5553/articles/kali-linux-on-mac-utm

### Kali Linuxインストーラー取得
以下URLにアクセスし、**Apple Silicon(ARM64) Installer**をダウンロードする
https://www.kali.org/get-kali/#kali-installer-images

### ダウンロードファイルの正しさ（改ざんされていないか）を確認

```bash
shasum -a sha256　ダウンロードファイル名
```

**Apple Silicon(ARM64) Installer sum**に記載されている値と一致することを確認

## 4. 仮想マシン作成

UTMで以下設定を行う

- 「**新規仮想マシンを作成**」を選択
- 「**仮想化**」を選択
- 「**Linux**」を選択
- メモリ「**6144MiB**」に変更
- CPUコア数「**4コア**」に変更
- 「**続ける**」を押下
- **Boot from ISO image**を選択した状態でパスの**選択**を押下しダウンドーロしたKali Linux ISOファイルを選択する
- 「**続ける**」を押下
- 共有ディレクトリで任意のディレクトリを選択
- 「**続ける**」を押下
- 名前を「**Kali Linux**」に変更し、保存ボタンを押下

## 5. ディスプレイ設定（初期設定のために実施）

仮想マシンの設定変更画面で以下設定を行う

- **+新規**を選択
- **シリアル**を選択

## 6. 仮想マシン Kali Linuxインストール手順

仮想マシンの起動ボタンを押下する
2画面立ち上がるため、小さい画面で操作する

- **install**を選択しEnter
- Languagesの選択画面で**C - No localization**を選択しEnter
- Continent or regionの選択画面で**Asia**を選択しEnter
- Country, territory or areaの選択画面で**Japan**を選択しEnter
- Keymap to useの選択画面で**Japanese**を選択しEnter
- Hostnameの入力画面で**kali**を入力し**Continue**を選択しEnter
- Domain nameは空欄で**Continue**を選択しEnter
- Full name for the new userで**kali**を入力し**Continue**を選択しEnter
- Username for your accountで**kali**を入力し**Continue**を選択しEnter
- Choose a password for the new userで任意のパスワードを設定し**Continue**を選択しEnter
- Re-enter password to verifyで再度パスワードを入力し**Continue**を選択しEnter
- **Guided - use entire disk**を選択しEnter
- Select disk to partitionで**Virtual disk 1 (vda)**を選択しEnter
- Partitioning schemeで**All files in one partition**を選択しEnter
- **Finish partitioning and write changes to disk**を選択しEnter
- Write the changes to disksで**Yes**を選択しEnter
- Choose software to installで**Continue**を選択しEnter
- Please choose <Continue> to reboot.の画面が表示されたタイミングで**CD/DVD(ISO)イメージ**を**取り出す**
- **Continue**を選択しEnter

## 7. 仮想マシン Kali Linux初期セットアップ

### ログイン
インストール時に設定した**Username**と**Password**を入力する

### aptの最新化
仮想マシンのターミナルを起動し、以下コマンドを実行する
```bash
sudo apt update
sudo apt upgrade
sudo apt autoremove
```

### 日本語化
#### ロケールの生成
ターミナルへ以下コマンドを入力する
```bash
sudo apt dpkg-reconfigure locales
```

起動した画面で**ja_JP.UTF-8 UTF-8**を選択しSpaceキーを押下  
**OK**を選択しEnter

#### ロケールの反映
- ターミナルへ以下コマンドを入力する
```bash
sudo update-locale LANG=ja_JP.UTF-8
```

#### 仮想マシン再起動
- 仮想マシンを再起動する

#### 標準フォルダの名前
ロケール変更後の初回サインイン時に「標準フォルダーの名前を現在の言語に合わせて更新します？」と表示される  
**次回から表示しない**を選択した後に**古い名前のままにする**を選択する

#### タイムゾーン設定
- **Usual Applications** - **設定** - **時刻と日付の設定**を選択
- ロックを解除する
- タイムゾーンを選択
- **Asia/Tokyo**を選択
- ロックする

#### スリープ解除
- **Usual Applications** - **設定** - **電源管理**を選択
- **ディスプレイタブ**で**ディスプレイ電源管理**を**オフ**にする
- **スクリーンセーバーの管理**を選択
- **スクリーンセーバーを有効にする**を**オフ**にする
- **ロック画面タブ**を選択し**ロック画面を有効にする**を**オフ**にする

#### Macとクリップボードの共有
ターミナルで以下コマンドを実行する
```bash
sudo apt install spice-vdagent
```

#### Macと共有フォルダの設定
ターミナルで以下コマンドを実行する. 
※UTMのファオル共有に使う9pファイルシステムを扱えるか確認する
```bash
modinfo 9p 9pnet 9pnet_virtio
sudo modprobe 9pnet_virtio
lsmod | grep 9p
grep 9p /proc/filesystems
```

共有フォルダのマウント情報を以下に記載する
```bash
sudo vim /etc/fstab
```
＜記載内容＞
```
# UTM Shared Folder
share /mnt/utm 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail,auto 0 0
```

ターミナルで以下コマンドを実行しマウントポイントを作成
```bash
sudo mkdir /mnt/utm
```

MacユーザーのUID, GIDとKali LinuxのUID, GIDを合わせるために、Kali Linuxの中でUID, GIDを変換しながら再マウントをする
```bash
sudo apt install bindfs
```

Mac、Kali Linuxの良環境で以下コマンドを実行しUID, GIDを確認する
```bash
id
```

再マウント先のマウントポイントを作成する
```bash
mkdir /home/kali/utm
```

ホームディレクトリのマウント情報を以下に記載する
```bash
sudo vim /etc/fstab
```
＜記載内容＞
```
# bindfs mount to remap UID/GID
/mnt/utm /home/kali/utm fuse.bindfs map=501/1000:@20/@1000,x-systemd.requires=/mnt/utm,_netdev,nofail,auto 0 0
```

#### 日本語入力インストール

ターミナルで以下コマンドを実行
```bash
sudo apt install --install-recommends fcitx5 fcitx5-mozc
sudo apt install fonts-noto-cjk fonts-noto-cjk-extra
im-config -n fcitx5
```

仮想マシン再起動後、ターミナルで以下コマンドを実行
```bash
fcitx5-confingtool
```

以下設定を行う
- 入力メソッドを有効にする: Macの**かな**キーを設定
- 入力メソッドをオフにする: Macの**英数**キーを設定

#### シリアルの削除

仮想マシン終了後、仮想マシン設定変更画面で以下設定を行う

- **シリアル**を削除

## 参考: UTM 共有フォルダ構成（9p + bindfs）

Mac（例: UID `501` / GID `20`）と Kali（例: UID `1000` / GID `1000`）で ID がズレるため、権限トラブルを避ける目的で UID/GID を変換して再マウントしている。

- **`/mnt/utm`（9p マウント）**：UTM の共有タグ（例: `share`）経由で載せた元共有。原則 Mac 側の UID/GID がそのまま見える。
- **`/home/kali/utm`（bindfs 再マウント）**：`/mnt/utm` の UID/GID を Kali ユーザー用（`1000:1000`）に変換して見せる作業用ディレクトリ。

### `/etc/fstab` 例
```text
share /mnt/utm 9p trans=virtio,version=9p2000.L,rw,_netdev,nofail,auto 0 0
/mnt/utm /home/kali/utm fuse.bindfs map=501/1000:@20/@1000,x-systemd.requires=/mnt/utm,_netdev,nofail,auto 0 0
```

### 確認コマンド
```bash
id
ls -ldn /mnt/utm /home/kali/utm
sudo mount -a
```