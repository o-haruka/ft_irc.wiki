
| 色 | 処理 | 内容 |
|---|---|---|
| 🔴 赤色（エラー終了） | エラーチェック | 上から順に 1 → 2 → 3 と確認します。条件に引っかかった時点で本人に数値リプライを返し、処理を終了します。 |
| 🔵 青色 | トピックの確認 | 第2引数がなければ権限チェックをせず、本人にだけ現在のトピック（または未設定通知）を返します。 |
| 🟢 緑色（変える・消すルート） | トピックの変更・削除 | `+t` の権限チェックを通過したら、`Channel::setTopic()` で内容を書き換え、`broadcastToChannel`（パターンA）で本人を含むチャンネル全員へ通知します。 |

```mermaid
flowchart TD
    Start(["TOPIC コマンド受信"]) --> CheckParam{"1. 引数はあるか？<br/>(params が空でない)"}
    CheckParam -- No --> Err461["461 ERR_NEEDMOREPARAMS<br/>(本人にエラー送信)"]
    CheckParam -- Yes --> CheckChan{"2. チャンネルは存在するか？<br/>(_channels に見つかる)"}
    CheckChan -- No --> Err403["403 ERR_NOSUCHCHANNEL<br/>(本人にエラー送信)"]
    CheckChan -- Yes --> CheckMember{"3. 本人は参加中か？<br/>(hasMember が true)"}
    CheckMember -- No --> Err442["442 ERR_NOTONCHANNEL<br/>(本人にエラー送信)"]
    CheckMember -- Yes --> HasTopicArg{"4. 第2引数 topic はあるか？<br/>(params.size >= 2)"}

    HasTopicArg -- "No（見る）" --> IsTopicEmpty{"トピックは未設定か？<br/>(getTopic が空)"}
    IsTopicEmpty -- Yes --> Rpl331["331 RPL_NOTOPIC<br/>(本人に送信)"]
    IsTopicEmpty -- No --> Rpl332["332 RPL_TOPIC<br/>(本人に送信 / 推奨で333も)"]

    HasTopicArg -- "Yes（変える・消す）" --> CheckPerm{"5. 保護モード(+t) かつ<br/>オペレーターではない？"}
    CheckPerm -- Yes --> Err482["482 ERR_CHANOPRIVSNEEDED<br/>(本人にエラー送信)"]
    CheckPerm -- No --> IsEmptyStr{"第2引数は空文字か？<br/>(TOPIC #ch : の形)"}
    IsEmptyStr -- "Yes（消す）" --> ClearTopic["トピックを空文字に更新<br/>全員に TOPIC #ch : を配信"]
    IsEmptyStr -- "No（変える）" --> SetTopic["トピックを新しい文字に更新<br/>全員に TOPIC #ch :new を配信"]

    style Err461 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err403 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err442 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err482 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Rpl331 fill:#e6f3ff,stroke:#0066cc,color:#333
    style Rpl332 fill:#e6f3ff,stroke:#0066cc,color:#333
    style ClearTopic fill:#e6ffe6,stroke:#009933,color:#333
    style SetTopic fill:#e6ffe6,stroke:#009933,color:#333
```


## 1. 3つの使い方（引数の数と中身で分岐）
TOPICは、チャンネルのトピック（見出し・お知らせ文）を「見る・変える・消す」ためのコマンド。

入力例 | 動作 | 成功時のレスポンス
-- | -- | --
TOPIC #test | 見る（第2引数なし） | ・トピックあり → 本人に 332 RPL_TOPIC（推奨で 333 も）  ・トピックなし → 本人に 331 RPL_NOTOPIC
TOPIC #test :New topic | 変える（第2引数あり） | 本人を含むチャンネル全員に TOPIC #test :New topic を配信
TOPIC #test : | 消す（第2引数が空文字） | トピックを空にして、本人を含むチャンネル全員に TOPIC #test : を配信

## 2. エラーになる条件（チェックする順番）

コマンドを受け取ったら、上から順にチェックして NG ならエラー番号を返して終了。

1. **引数がない（`TOPIC` だけ）** → `461 ERR_NEEDMOREPARAMS`
    
2. **指定したチャンネルが存在しない** → `403 ERR_NOSUCHCHANNEL`
    
3. **コマンドを送った本人がそのチャンネルにいない** → `442 ERR_NOTONCHANNEL` （※ 閲覧時のみ返さなくてもよい場合もあるが、ft_irc では閲覧・変更どちらも弾いてOK）
    
4. **変更・消去しようとしたが、チャンネルが `+t`（保護モード）で、本人がオペレーターではない** → `482 ERR_CHANOPRIVSNEEDED`
    

## 3. 細かい仕様の補足

- **同じトピックで上書きされた場合**：内容が変わっていなくても、そのまま全員に通知してOK（特別に弾く必要はない）。
    
- **`333 RPL_TOPICWHOTIME`（誰がいつ設定したか）**：仕様上は「送るべき（SHOULD）」だけど必須ではない。ft_irc ではまず `331` / `332` を確実に返すのが優先。
    
- **後から `JOIN` してきた人への表示**：設定されたトピックは `Channel` に保存しておき、後から別の人が入室したときに `JOIN` 側が `332 RPL_TOPIC` で見せる。