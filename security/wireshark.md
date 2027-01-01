# WireShark

## パケットファイルの通信を確認する

- [Statistics] - [Conversations]を選択し、[IPv4]や[TCP]タブからパケットファイル内の送信先などを確認する  
　※重複データは削除された状態で表示される

## リクエスト先を確認する

- [Statistics] - [HTTP] - [Requests]を選択すると、パケットファイル内のリクエスト先一覧を確認できる

## リクエスト内容を確認する

- [Packet List]で確認したいリクエストで右クリックし[Follow] - [HTTP Stream]を選択すると、リクエストやレスポンス内容を確認できる

## パケットファイル内のダウンロードファイルを抽出する

- [File] - [Export Objects] - [HTTP]を選択し、表示された一覧から抽出するファイルを選択し保存ボタンを押下するとダウンロードファイルを抽出できる

## リクエストのフローを確認する

- [Statistics] - [Flow Graph]を選択すると、パケットファイル内のリクエストのフロー図を確認できる

## 電子証明書の抽出

- [Packet List]で証明書を抽出したいリクエストを選択し、[Packet Detail]で[Certificate[...]]を右クリックし、[Export Selected Packet Bytes]を選択する