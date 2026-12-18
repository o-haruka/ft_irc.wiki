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
