```mermaid
flowchart TD
    Start(["INVITE &lt;nickname&gt; &lt;channel&gt; 受信"]) --> CheckParams{"引数が2つ以上あるか？"}
    CheckParams -- No --> Err461["461 ERR_NEEDMOREPARAMS<br/>パラメータ不足"]
    CheckParams -- Yes --> CheckChan{"対象チャンネルは存在するか？"}

    CheckChan -- No --> Err403["403 ERR_NOSUCHCHANNEL<br/>チャンネルが存在しない"]
    CheckChan -- Yes --> CheckMember{"送信者はそのチャンネルの<br/>メンバーか？"}

    CheckMember -- No --> Err442["442 ERR_NOTONCHANNEL<br/>自分が参加していない"]
    CheckMember -- Yes --> CheckMode{"チャンネルが +i (招待専用)<br/>かつ 送信者が非オペレーターか？"}

    CheckMode -- Yes --> Err482["482 ERR_CHANOPRIVSNEEDED<br/>オペレーター権限が必要"]
    CheckMode -- No --> CheckNick{"対象 &lt;nickname&gt; の<br/>ユーザーは存在するか？"}

    CheckNick -- No --> Err401["401 ERR_NOSUCHNICK<br/>対象ユーザーが存在しない"]
    CheckNick -- Yes --> CheckAlready{"対象ユーザーはすでに<br/>チャンネルに参加しているか？"}

    CheckAlready -- Yes --> Err443["443 ERR_USERONCHANNEL<br/>すでに参加済み"]
    CheckAlready -- No --> AddList["チャンネルの招待リストに<br/>対象ユーザーを追加"]

    AddList --> Send341["送信者へ返信<br/>341 RPL_INVITING"]
    Send341 --> SendInvite["対象ユーザーへ転送<br/>:sender!user@host INVITE target #ch"]
    SendInvite --> End(["終了（他メンバーには通知しない）"])

    Err461 --> EndErr(["エラーを返して終了"])
    Err403 --> EndErr
    Err442 --> EndErr
    Err482 --> EndErr
    Err401 --> EndErr
    Err443 --> EndErr
```

## 通信シーケンス図（成功時のメッセージの流れ）
```mermaid
sequenceDiagram
    participant Alice as Alice (送信者 / #test参加中)
    participant Server as ft_irc (サーバー)
    participant Bob as Bob (招待相手 / 未参加)
    participant Charlie as Charlie (#testの他メンバー)

    Alice->>Server: INVITE Bob #test
    Note over Server: 各種エラーチェック通過<br/>#test の招待リストに Bob を登録
    Server-->>Alice: :ft_irc 341 Alice Bob #test (RPL_INVITING)
    Server-->>Bob: :Alice!user@host INVITE Bob #test
    Note over Charlie: 通知なし（ブロードキャストしない）
```

### 他コマンドとの違い
KICK / TOPIC との一番の違いは「ブロードキャストしないこと」。  
KICK や TOPIC はチャンネル全員に通知しますが、INVITE は「送信者への 341」と「相手への INVITE」の2通だけ  


