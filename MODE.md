## 全体像
```mermaid
flowchart TD
    subgraph PublicBox["namespace Commands（外から見える入口）"]
        MAIN["Commands::mode(server, client, params)"]
    end

    subgraph PrivateBox["無名 namespace { ... }（MODE.cpp だけの秘密の箱）"]
        direction TB

        subgraph Check["① 事前チェック"]
            RC["resolveChannel()<br/>461 / User mode無視 / 403"]
            HP["hasPermission()<br/>442 未参加 / 482 非オペ"]
        end

        VIEW["params.size() == 1<br/>324 現在のモードを返して終了"]

        subgraph Apply["② 5つのモード適用（全部横並び）"]
            direction LR
            MI["applyModeI"]
            MT["applyModeT"]
            MK["applyModeK"]
            ML["applyModeL"]
            MO["applyModeO"]
        end

        subgraph Util["③ 変更メモ・小道具"]
            MC["struct ModeChanges<br/>flags / lastSign / args"]
            AMC["appendModeChange()<br/>変化があったものだけメモ"]
            BMB["buildModeBroadcast()<br/>1通の配信文にまとめる"]
            PARSE["parsePositiveLimit()<br/>sizeToString()"]
        end
    end

    MAIN --> RC
    RC -->|OK| VIEW
    VIEW -->|変更指定あり| HP
    HP -->|OK| Apply

    ML -.->|数値変換| PARSE
    Apply -->|changed == true| AMC
    AMC --> MC
    MC --> BMB
    BMB -->|"変更が1つ以上あれば"| SEND(["server.broadcastToChannel()<br/>全員へ1通で配信"])

    style PublicBox fill:#dcfce7,stroke:#16a34a,color:#14532d
    style PrivateBox fill:#f8fafc,stroke:#64748b,stroke-dasharray: 5 5,color:#1e293b
    style Check fill:#fff1f2,stroke:#e11d48,color:#881337
    style Apply fill:#eff6ff,stroke:#2563eb,color:#1e3a8a
    style Util fill:#fefce8,stroke:#ca8a04,color:#713f12
```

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

## 各コマンド
### applyModeI（+i / -i：招待制）
```mermaid
flowchart TD
    Start(["applyModeI(channel, adding)"]) --> Check{"channel.isInviteOnly() == adding ?"}
    Check -- Yes（すでに同じ状態） --> RetFalse(["return false（変更なし）"])
    Check -- No --> Set["channel.setInviteOnly(adding)"]
    Set --> RetTrue(["return true（変更あり）"])

    style RetFalse fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetTrue fill:#e6ffe6,stroke:#009933,color:#14532d
```

### applyModeT（+t / -t：トピック保護）
```mermaid
flowchart TD
    Start(["applyModeT(channel, adding)"]) --> Check{"channel.isTopicRestricted() == adding ?"}
    Check -- Yes（すでに同じ状態） --> RetFalse(["return false（変更なし）"])
    Check -- No --> Set["channel.setTopicRestricted(adding)"]
    Set --> RetTrue(["return true（変更あり）"])

    style RetFalse fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetTrue fill:#e6ffe6,stroke:#009933,color:#14532d

```

### applyModeK（+k / -k：パスワード）
```mermaid
flowchart TD
    Start(["applyModeK(channel, adding, params, argIdx, appliedArg)"]) --> IsAdd{"adding ?"}

    IsAdd -- "No（-k：解除）" --> HasKey{"channel.hasKey() ?"}
    HasKey -- No --> RetF1(["return false（未設定のため変化なし）"])
    HasKey -- Yes --> Clear["channel.clearKey()"]
    Clear --> RetT1(["return true（変更あり）"])

    IsAdd -- "Yes（+k：設定）" --> HasArg{"argIdx >= params.size() ?"}
    HasArg -- Yes --> RetF2(["return false（引数不足で無視）"])
    HasArg -- No --> Consume["key = params[argIdx]<br/>argIdx++"]
    Consume --> Valid{"key.empty() または<br/>(hasKey() && getKey() == key) ?"}
    Valid -- Yes --> RetF3(["return false（空文字 or 同じキー）"])
    Valid -- No --> Set["channel.setKey(key)<br/>appliedArg = key"]
    Set --> RetT2(["return true（変更あり）"])

    style RetF1 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF2 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF3 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetT1 fill:#e6ffe6,stroke:#009933,color:#14532d
    style RetT2 fill:#e6ffe6,stroke:#009933,color:#14532d

```

### applyModeL（+l / -l：人数制限）
```mermaid
flowchart TD
    Start(["applyModeL(channel, adding, params, argIdx, appliedArg)"]) --> IsAdd{"adding ?"}

    IsAdd -- "No（-l：解除）" --> HasLim{"channel.hasUserLimit() ?"}
    HasLim -- No --> RetF1(["return false（未設定のため変化なし）"])
    HasLim -- Yes --> Clear["channel.clearUserLimit()"]
    Clear --> RetT1(["return true（変更あり）"])

    IsAdd -- "Yes（+l：設定）" --> HasArg{"argIdx >= params.size() ?"}
    HasArg -- Yes --> RetF2(["return false（引数不足で無視）"])
    HasArg -- No --> Consume["limitStr = params[argIdx]<br/>argIdx++"]
    Consume --> Parse{"parsePositiveLimit(limitStr, limit) ?"}
    Parse -- No（不正値・0・オーバーフロー） --> RetF3(["return false（無視）"])
    Parse -- Yes --> Same{"hasUserLimit() &&<br/>getUserLimit() == limit ?"}
    Same -- Yes --> RetF4(["return false（すでに同じ上限）"])
    Same -- No --> Set["channel.setUserLimit(limit)<br/>appliedArg = sizeToString(limit)"]
    Set --> RetT2(["return true（変更あり）"])

    style RetF1 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF2 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF3 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF4 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetT1 fill:#e6ffe6,stroke:#009933,color:#14532d
    style RetT2 fill:#e6ffe6,stroke:#009933,color:#14532d

```

### applyModeO（+o / -o：オペレーター権限）
```mermaid
flowchart TD
    Start(["applyModeL(channel, adding, params, argIdx, appliedArg)"]) --> IsAdd{"adding ?"}

    IsAdd -- "No（-l：解除）" --> HasLim{"channel.hasUserLimit() ?"}
    HasLim -- No --> RetF1(["return false（未設定のため変化なし）"])
    HasLim -- Yes --> Clear["channel.clearUserLimit()"]
    Clear --> RetT1(["return true（変更あり）"])

    IsAdd -- "Yes（+l：設定）" --> HasArg{"argIdx >= params.size() ?"}
    HasArg -- Yes --> RetF2(["return false（引数不足で無視）"])
    HasArg -- No --> Consume["limitStr = params[argIdx]<br/>argIdx++"]
    Consume --> Parse{"parsePositiveLimit(limitStr, limit) ?"}
    Parse -- No（不正値・0・オーバーフロー） --> RetF3(["return false（無視）"])
    Parse -- Yes --> Same{"hasUserLimit() &&<br/>getUserLimit() == limit ?"}
    Same -- Yes --> RetF4(["return false（すでに同じ上限）"])
    Same -- No --> Set["channel.setUserLimit(limit)<br/>appliedArg = sizeToString(limit)"]
    Set --> RetT2(["return true（変更あり）"])

    style RetF1 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF2 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF3 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetF4 fill:#f3f4f6,stroke:#6b7280,color:#374151
    style RetT1 fill:#e6ffe6,stroke:#009933,color:#14532d
    style RetT2 fill:#e6ffe6,stroke:#009933,color:#14532d

```

### 
```mermaid

```