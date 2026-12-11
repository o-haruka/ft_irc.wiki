# <message> 全体の構造
```Plaintext
message = [ ":" prefix SPACE ] command [ params ] crlf
```
※ 参考：同じ内容を RFC 1459（疑似 BNF）で書くと   
`<message> ::= [':' <prefix> <SPACE> ] <command> <params> <crlf>`

## 記号の意味
- =：定義（左の message は、右の並び順で構成される）
- [ ]：省略可能（[ ":" prefix SPACE ] と [ params ] はあってもなくてもよい）
- " "：その文字そのもの（ここではコロン :）
- 記号なしの英単語（prefix, SPACE, command, params, crlf）：別の行で詳しく定義されているパーツの名前

パーツ | 必須／省略 | スペース・区切りのルール | 具体例（:alice PRIVMSG #42 :Hi all\r\n）
-- | -- | -- | --
prefix | 省略可能 | 行の1文字目が : のときだけ存在。: と中身はくっつき、末尾に必ず1つ以上のスペースが入る | alice
command | 必須 | 前後に自前のスペースは持たない（prefix の末尾や params の先頭スペースで区切られる） | PRIVMSG
params | 省略可能（0個OK） | 存在するときだけ先頭に1つ以上のスペースが入る。QUIT\r\n のように引数0個ならスペース不要 | #42, Hi all
crlf | 必須 | メッセージの終端（\r\n）。ft_irc では受信時に \n 単体も許容し、Server 側で除去してから Message に渡す | \r\n
        
## BNF 上の「隙間」と `SPACE` の違い
- 要素間のただの隙間（例：`":" prefix`）は見やすさのためだけで、**実データではピタッとくっつく**。
- 明示的な `SPACE` の箇所だけ、**実データに1つ以上の半角スペースが入る**（RFC 1459 では連続スペース `' ' { ' ' }` を許容）。

### スペース定義の違い
仕様書 | SPACE の定義 | 連続スペース（例：NICK alice）の扱い
-- | -- | --
RFC 1459 | <SPACE> ::= ' ' { ' ' } | 許容する（1つ以上の半角スペース）
RFC 2812 | SPACE = %x20 | 許容しない（厳密に半角スペース1文字のみ）
Modern IRC | 1つ以上の %x20（ASCII 0x20） | 許容する（複数のスペースは1つの区切りとして扱う）

※ いずれの仕様書でも、タブ文字（<code>\t</code>）は <code>SPACE</code> に含まれません（あくまで半角スペース <code>0x20</code> のみ）。  
> [!NOTE]ft_ircでは現状1つ以上の半角スペースを許容している

# prefix
スペースの扱い：RFC 1459 は要素間の連続スペース（' ' { ' ' }）を許容、RFC 2812 では単一スペース（%x20）と定義されている。  
`nc`での手動テストや緩やかな互換性を考え、パース時はRFC1459寄りに連続スペースを許容する。

## prefix の定義

仕様書 | 定義 | ポイント
-- | -- | --
RFC 1459 | <prefix> ::= <servername> \\| <nick> [ '!' <user> ] [ '@' <host> ] | nick!user、nick@host、nick!user@host のすべてを許容
RFC 2812 | prefix = servername / ( nickname [ [ "!" user ] "@" host ] ) | !user は @host があるときだけ許容（nick!user 単体は不可）
Modern IRC | <source> ::= <servername> / ( <nickname> [ "!" <user> ] [ "@" <host> ] ) | 呼び名が prefix から source に変わったが、形は RFC 1459 と同じ

※ いずれも「サーバー名」または「ニックネーム（＋任意のユーザー名・ホスト名）」という送信元を表す構造  

## 構文ルール

- **先頭（インデックス 0）が `:` のときだけ存在する**
  - 先頭が `:` でなければ `prefix` は無し（`""`）として、そのまま `command` の解析に進みます。       
- **`:` の直後にスペースを入れてはいけない（空 `prefix` 禁止）**
  - 例：`: NICK alice` は `prefix` の中身が空になるため **不正** です。
- **`prefix` の後ろには必ず `SPACE` と `command` が続く**
  - 例：`:alice`（スペースが無い）や `:alice` （スペースの後ろが空）は、必須の `command` が欠落しているため **不正** です。
- **`prefix` の中にスペース・NUL・CR・LF を含まない**
  - 最初の半角スペース `' '` が来るまでを1つの塊として切り出します。
- **行頭にスペースがある場合（例： `:alice NICK bob`）は `prefix` にならない**
  - インデックス 0 が `:` ではないため `prefix` 扱いされず、そのまま `command` 解析へ渡されます（結果的に `:alice` がコマンドとして不正になり弾かれます）。

## テストケース

入力例 | 判定 | 理由
-- | -- | --
NICK alice | 正常 | prefix なし、command = NICK
:alice NICK bob | 正常 | prefix = alice、command = NICK
:alice!user@host PRIVMSG #42 :hi | 正常 | prefix = alice!user@host、command = PRIVMSG
: NICK alice | 不正 | : の直後が空白で prefix が空
:alice | 不正 | prefix のみで後ろにスペース・command がない
:alice | 不正 | スペースはあるが command が欠落している
:alice NICK bob | 不正 | 先頭スペースの扱いに依存（厳格なら command が :alice になり不正）

# command

## command の定義

仕様書 | 定義 | 読み方
-- | -- | --
RFC 1459 (2.3.1) | <command> ::= <letter> { <letter> } \\| <number> <number> <number> | 英字1文字以上の並び、または数字3文字
RFC 2812 (2.3.1) | command = 1*letter / 3digit | 1*＝1回以上の繰り返し、3＝ちょうど3回
Modern IRC | <command> ::= <letter>+ / <digit>{3} | +＝1回以上、{3}＝ちょうど3回

※ ここでの letter は ASCII 英字（A-Z / a-z）、digit / number は ASCII 数字（0-9） のみ。

## 構文ルール


- **① 空文字・先頭スペースは禁止（必須パーツ）**
    
    - `data` が空（例：`""` や `":alice "`）の場合は、必須の `command` が欠落しているため **構文エラー（`false`）**。
        
    - `data[0] == ' '`（例：`" NICK alice"`）の場合は、`prefix` 後ろのスペースはすでに消化済みなので「行頭に不正なスペースがある」と確定し、**構文エラー（`false`）**。
        
- **② 最初のスペースの手前（スペースが無ければ行末）までを切り出す**
    
    - スペースがある場合（例：`"PRIVMSG #42 :Hi"`）：最初のスペースの手前まで（`"PRIVMSG"`）を取り出し、残りを `parseParams()` へ渡す。
        
    - スペースが無い場合（例：`"QUIT"`）：引数0個の正常なコマンドなので、残り全部を `_command` にして `data` を空にする。
        
- **③ 文字種は「2パターン」のみ許可（RFC 1459 / 2812 / Modern 共通）**
    
    - **パターンA**：1文字以上の ASCII 英字のみ（`A-Z` / `a-z`）
        
    - **パターンB**：ちょうど3桁の ASCII 数字のみ（`0-9`）
        
    - 記号（`NI!CK`）、英数字の混在（`N1CK`）、3桁以外の数字（`42`, `1234`）はすべて **構文エラー（`false`）**。
        
- **④ 大文字・小文字を区別しない**
    
    - `nick` や `Nick` も正常なコマンドとして通し、大文字（`"NICK"`）に統一して保存する。
        
- **⑤ 存在するコマンド名かどうかはチェックしない**
    
    - `FOOBAR` のように英字のみであれば構文としては正常（`true`）とし、未知のコマンドかどうかの判定は `Server::handleCommand()` 側に任せる。


## テストケース

入力例（元の1行） | parsePrefix() 後の data | parseCommand() の判定 | 理由
-- | -- | -- | --
NICK alice | "NICK alice" | 正常 ("NICK") | 先頭が英字、後ろに引数あり
:alice NICK bob | "NICK bob" | 正常 ("NICK") | prefix 後ろの連続スペースは消化済み
QUIT | "QUIT" | 正常 ("QUIT") | 引数0個も正常
001 alice :Hi | "001 alice :Hi" | 正常 ("001") | ちょうど3桁の数字
NICK alice | " NICK alice" | 不正 | 先頭がスペース（行頭スペース違反）
:alice | "" | 不正 | data が空（command 欠落）
NI!CK alice / N1CK | "NI!CK alice" | 不正 | 英字のみ／3桁数字のルールに違反
42 alice / 1234 | "42 alice" | 不正 | 数字は3桁のみ許可

