| 色 | 処理 | 内容 |
|---|---|---|
| 🔴 エラー終了 | エラーチェック | 上から 1 → 2 → 3 → 4 の順にチェックする。条件に引っかかった時点で本人に数値リプライを返して終了する。ただし、複数ユーザー指定時の `441` は対象ユーザーをスキップし、次のユーザーを処理する。 |
| 🔵 複数指定の分割 | ユーザーごとに処理 | `KICK #ch Alice,Bob :spam` のようなカンマ区切りの指定は、JOIN と同じく `splitComma` で分割する。分割後は、仕様どおり1人ずつ単体の `KICK` メッセージとして処理する。 |
| 🟢 通知と削除 | 処理順序に注意 | 先に `broadcastToChannel`（パターンA）で通知し、そのあと `removeMember(targetFd)` を呼ぶ。先に削除すると、キックされた本人に通知が届かない。自分をキックして最後のメンバーがいなくなった場合は、`_channels.erase` で空のチャンネルを削除する。 |

```mermaid
flowchart TD
    Start(["KICK コマンド受信"]) --> CheckParam{"1. 引数は2つ以上あるか？<br/>(params.size >= 2)"}
    CheckParam -- No --> Err461["461 ERR_NEEDMOREPARAMS<br/>(本人にエラー送信)"]
    CheckParam -- Yes --> CheckChan{"2. チャンネルは存在するか？<br/>(_channels に見つかる)"}
    CheckChan -- No --> Err403["403 ERR_NOSUCHCHANNEL<br/>(本人にエラー送信)"]
    CheckChan -- Yes --> CheckMember{"3. 本人は参加中か？<br/>(hasMember が true)"}
    CheckMember -- No --> Err442["442 ERR_NOTONCHANNEL<br/>(本人にエラー送信)"]
    CheckMember -- Yes --> CheckOp{"4. 本人はオペレーターか？<br/>(isOperator が true)"}
    CheckOp -- No --> Err482["482 ERR_CHANOPRIVSNEEDED<br/>(本人にエラー送信)"]
    CheckOp -- Yes --> SplitUsers["5. 第2引数をカンマ分割<br/>(targets を1人ずつループ)"]

    SplitUsers --> CheckTarget{"6. 対象ユーザーは存在し<br/>そのチャンネルに参加中か？"}
    CheckTarget -- No --> Err441["441 ERR_USERNOTINCHANNEL<br/>(本人にエラー送信 / 次の対象へ)"]
    CheckTarget -- Yes --> Broadcast["7. 全員へ KICK 通知を配信<br/>(本人・対象者も含む / コメント省略時はデフォルト)"]
    Broadcast --> Remove["8. 対象者をチャンネルから削除<br/>(removeMember で権限も同時削除)"]
    Remove --> CheckEmpty{"9. チャンネルは空になったか？<br/>(isEmpty が true)"}
    CheckEmpty -- Yes --> EraseChan["チャンネル自体を削除して終了<br/>(_channels.erase)"]
    CheckEmpty -- No --> NextTarget(["次の対象ユーザーへ / ループ終了"])

    style Err461 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err403 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err442 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err482 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err441 fill:#ffe6e6,stroke:#cc0000,color:#333
    style SplitUsers fill:#e6f3ff,stroke:#0066cc,color:#333
    style Broadcast fill:#e6ffe6,stroke:#009933,color:#333
    style Remove fill:#e6ffe6,stroke:#009933,color:#333
    style EraseChan fill:#e6ffe6,stroke:#009933,color:#333
```

