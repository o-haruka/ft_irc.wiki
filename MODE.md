```mermaid
flowchart TD
    Start(["MODE コマンド受信<br/>MODE &lt;target&gt; [&lt;modestring&gt; [&lt;args&gt;...]]"]) --> CheckParam{"1. 引数はあるか？<br/>(params が空でない)"}
    CheckParam -- No --> Err461["461 ERR_NEEDMOREPARAMS<br/>(本人にエラー送信)"]
    CheckParam -- Yes --> CheckPrefix{"2. target は '#' で始まるか？<br/>(チャンネル宛てか)"}

    CheckPrefix -- "No (User mode)" --> IgnoreUser["User mode は対象外<br/>何もせず return<br/>(irssi の自動 MODE 対策)"]
    CheckPrefix -- "Yes (Channel mode)" --> CheckChan{"3. チャンネルは存在するか？<br/>(_channels に見つかる)"}

    CheckChan -- No --> Err403["403 ERR_NOSUCHCHANNEL<br/>(本人にエラー送信)"]
    CheckChan -- Yes --> HasModeStr{"4. 第2引数 modestring はあるか？<br/>(params.size >= 2)"}

    HasModeStr -- "No (確認のみ)" --> Rpl324["324 RPL_CHANNELMODEIS<br/>現在のモード文字列を本人に送信"]

    HasModeStr -- "Yes (変更する)" --> CheckMember{"5. 本人は参加中か？<br/>(hasMember が true)"}
    CheckMember -- No --> Err442["442 ERR_NOTONCHANNEL<br/>(本人にエラー送信)"]
    CheckMember -- Yes --> CheckOp{"6. 本人はオペレーターか？<br/>(isOperator が true)"}
    CheckOp -- No --> Err482["482 ERR_CHANOPRIVSNEEDED<br/>(本人にエラー送信)"]

    CheckOp -- Yes --> LoopStart["7. modestring を1文字ずつ走査<br/>(符号 + / - を切り替えながら処理)"]

    LoopStart --> BranchMode{"モード文字の判定"}

    BranchMode -- "i / t<br/>(引数なし)" --> ModeIT["招待制 / トピック制限を<br/>設定(+)/解除(-)して変更を記録"]
    BranchMode -- "k<br/>(+は引数あり / -はなし)" --> ModeK["+k: 引数があればキー設定<br/>-k: キー解除<br/>(引数不足なら無視)"]
    BranchMode -- "l<br/>(+は引数あり / -はなし)" --> ModeL["+l: 正の整数引数で上限設定<br/>-l: 上限解除<br/>(引数不足/不正なら無視)"]
    BranchMode -- "o<br/>(+/- とも引数あり)" --> ModeO{"対象ニックは<br/>部屋にいるか？"}
    BranchMode -- "その他の文字" --> Err472["472 ERR_UNKNOWNMODE<br/>(本人にエラー送信し次の文字へ)"]

    ModeO -- No --> Err441["441 ERR_USERNOTINCHANNEL<br/>(本人にエラー送信し次の文字へ)"]
    ModeO -- Yes --> ApplyO["オペレーター権限を<br/>付与(+)/剥奪(-)して変更を記録"]

    ModeIT --> LoopNext{"次の文字があるか？"}
    ModeK --> LoopNext
    ModeL --> LoopNext
    ApplyO --> LoopNext
    Err472 --> LoopNext
    Err441 --> LoopNext

    LoopNext -- Yes --> LoopStart
    LoopNext -- No --> AnyChanged{"8. 1つ以上モードが<br/>実際に変更されたか？"}

    AnyChanged -- No --> EndNoOp(["通知せず終了"])
    AnyChanged -- Yes --> Broadcast["適用された変更をまとめて<br/>チャンネル全員へ MODE 通知を配信"]

    style Err461 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err403 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err442 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err482 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err472 fill:#ffe6e6,stroke:#cc0000,color:#333
    style Err441 fill:#ffe6e6,stroke:#cc0000,color:#333
    style IgnoreUser fill:#f2f2f2,stroke:#666666,color:#333
    style EndNoOp fill:#f2f2f2,stroke:#666666,color:#333
    style Rpl324 fill:#e6f3ff,stroke:#0066cc,color:#333
    style LoopStart fill:#fff9e6,stroke:#cc9900,color:#333
    style Broadcast fill:#e6ffe6,stroke:#009933,color:#333

```