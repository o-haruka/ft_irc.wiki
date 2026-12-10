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



# 