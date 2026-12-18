## 書式
```Planetext
コマンド: KICK
パラメータ: <channel> <user> *( "," <user> ) [<comment>]
```
KICKコマンドは、チャンネルからユーザーを強制的に退室させるよう要求するために使用される。これにより、\<user> は \<channel> から強制的に削除される。

## 処理の流れ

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

## テストケース

### 準備
**端末1（Alice：#test のオペレーター）**  
PASS pass  
NICK Alice  
USER alice 0 * :Alice  
JOIN #test  

**端末2（Bob：#test の一般メンバー）**  
PASS pass  
NICK Bob  
USER bob 0 * :Bob  
JOIN #test  

**端末3（Charlie：最初は部屋の外）**  
PASS pass  
NICK Charlie  
USER charlie 0 * :Charlie  

### 1. エラー系テスト

| # | 確認項目 | 実行者 | 送信コマンド | 期待される結果 |
|---|---|---|---|---|
| 1 | 引数なし | Alice | `KICK` | `461` (`Not enough parameters`) |
| 2 | 引数1つだけ | Alice | `KICK #test` | `461` (`Not enough parameters`) |
| 3 | 存在しないチャンネル | Alice | `KICK #nochan Bob` | `403` (`No such channel`) |
| 4 | 部屋の外から実行 | Charlie | `KICK #test Bob` | `442` (`You're not on that channel`) |
| 5 | 非オペレーターが実行 | Bob | `KICK #test Alice` | `482` (`You're not channel operator`) |
| 6 | 存在しないユーザー | Alice | `KICK #test Ghost` | `441` (`They aren't on that channel`) |
| 7 | 部屋にいないユーザー | Alice | `KICK #test Charlie` | `441` (`They aren't on that channel`) |

### 2. 正常系テスト

| # | 確認項目 | 実行者 | 送信コマンド | 期待される結果 |
|---|---|---|---|---|
| 8 | 理由なしキック | Alice | `KICK #test Bob` | Alice・Bob 両方に `:Alice!... KICK #test Bob :Alice` が届き、Bob が退室 |
| 9 | 理由ありキック | Alice | Bob 再JOIN後：`KICK #test Bob :Spam` | 両方に `:Alice!... KICK #test Bob :Spam` が届き、Bob が退室 |
| 10 | 空コメント | Alice | Bob 再JOIN後：`KICK #test Bob :` | デフォルト理由 `:Alice` で両方に配信され、Bob が退室 |
| 11 | 大文字・小文字混在 | Alice | Bob 再JOIN後：`KICK #TEST bob :case` | チャンネル名 `#test`・ニック `Bob` で正常に配信され、Bob が退室 |

### 3. 複数指定・エッジケーステスト

| # | 確認項目 | 実行者 | 送信コマンド | 期待される結果 |
|---|---|---|---|---|
| 12 | 複数人を同時キック | Alice | Bob・Charlie がJOIN後：`KICK #test Bob,Charlie :clean` | Bob用とCharlie用に **1通ずつ計2通** の `KICK` 通知が配信され、2人とも退室 |
| 13 | 存在しない人が混在 | Alice | Bob がJOIN後：`KICK #test Ghost,Bob :partial` | Alice に `441 Ghost` が返りつつ、Bob は正常にキックされる |
| 14 | 末尾・連続カンマ | Alice | Bob がJOIN後：`KICK #test ,Bob, :comma` | 空要素は無視され、Bob だけ正常にキックされる |
| 15 | 先頭に自己キック | Alice | Bob がJOIN後：`KICK #test Alice,Bob :self` | Alice のみ退室してループ終了（Bob は `#test` に残る） |
| 16 | 最後の1人が自己キック | Alice | `#solo` にJOIN後：`KICK #solo Alice :bye` | Alice に通知が届いて部屋が消滅。直後に `KICK #solo Alice` を打つと `403` が返る |
