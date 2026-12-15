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