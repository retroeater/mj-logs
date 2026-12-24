# CHAT-1224-SNR-26

- 着手日時: 2026-12-24
- 対象issue: #792・#797
- ブランチ: work/1224-snr
- 着手時HEAD: 526f4e9128（origin/cloudflare）

## 指示

【Claude作成】Claude Code 向け指示：未公開の /pro/sns/ の名前を「SNS」に替え、所属別・入会期別を選択肢で切り替える形にする

Chat-Ref: CHAT-1224-SNR-26

マージ: 条件つき承認

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1224-snr を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1224-snr の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1224-snr を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
公開（#797）の前に、平野さんが実物と試作を見て決めた直しを、未公開（noindex・リンクなし）のまま /pro/sns/ の9ページに入れる。

### 決定（2026-12-23、平野さん）
- ページの名前は「SNS」にする（仮の「SNSランキング」を置き換える。見出し・パンくず・title・構造化データ）
- 見出しの横の時点は「X・12月21日時点」の形にする（文字だけ。X のロゴは置かない）。全ページ
- 新着: 見出しの「開設日」と値を、その列の中央揃えにする。日付の桁は今のままでよい
- 公開時の入口は /pro/ の上部だけにする。選手比較（VS）の右に、丸に「SNS」の文字のアイコンを足す。共通メニューには載せない（実装は公開の指示で行う。この指示では作らない）

### 決定（2026-12-24、平野さん）
- 所属別: 12か所の選択肢をすべて並べ（4列3行）、押すと表が切り替わる。最初は東京。地図などの演出は入れない
- 入会期別: 所属別と同じ形にする。3D の演出は入れない
- 数字の見せ方（書体・大きさ）は今のまま変えない
- 上の2つは、docs/decisions/sns.md の「区分を縦に並べ」の決定（2026-12-22）を置き換える

### 前提（チャット側。平野さんの決定ではない）
- 入会期別の選択肢は、試作で「42」「41」…の数字だけのボタンを7列に並べ、平野さんに見せた（読み上げの名前は「42期」）。最初に出すのはいちばん新しい期。期の数が変わっても並びが崩れない形にする
- 試作の選択肢は、部門のメニューの下に置き、部門のメニューとは形と選択中の色で見分けが付くようにした。押せる高さは 44px。pro/ に既にあるボタンの部品で足りれば、それを使ってよい
- 表の上の「東京（478名）」「42期（73名）」の見出しは残し、選択に合わせて替える。載せる人数（所属は上位5人、入会期は上位3人）・対象の期・並び順は変えない
- 全部の区分の表は HTML に入れておき、JS で選んだものだけを見せる。JS が動かないときは、今のように全部が縦に並ぶ
- ページの下部の説明文（「…フォロワー数のランキングです」）は、並び順の説明なので変えない
- X の値（数値・名前・ID・日時）は、ログ・issue・コミットメッセージに書かない（件数だけにする）。画面の写真もログに載せない。未公開のページの URL はパスだけを書く
- 1/1 の月次の後に外す暫定の分岐（HEADER_BEFORE_LAST_POST など）と、#792 のコメントに残る細かい点は、この指示では触らない

## 手順
1. #792・#797 の状態と着手中のコメント、未マージの work/ ブランチとの重なりを確かめ、着手のコメントを書く
2. 上の決定を実装する。検査は、名前と見出しの横の字・最初に見える区分・選んだときの切り替わり・JS なしで全部見えること・新着の中央揃えを足す
3. 作業ブランチで `regenerate-page.yml` を `target_page: pro_sns` で手動実行して9ページを作り直し、ブラウザで確かめる（360px と PC の幅、明暗。選択肢・見出し・表のはみ出しと折り返し、キーボードでの操作）
4. docs/notes/pro-pages.md の /pro/sns/ の記述と docs/decisions/sns.md を直し、#797 の「仮置き」「公開の条件」「メニューの位置」のうち、上の決定で決まったものを決定に書き換える

## 止まる条件
- #792 か #797 が閉じている、またはほかのセッションの着手中のコメントがある
- 差分が次の範囲を超える: /pro/sns/ の生成のコードと検査、`pro/sns/` の9ページ、/pro/sns/ のための JS と CSS（生成される `style.min.css` を含む）、docs/notes/pro-pages.md・docs/decisions/sns.md・ログ。JS を足すのに要る一覧・検査の行の追加は、理由をログに書けば範囲の内とする
- /pro/sns/ のほかのページの見た目が変わる
- 9ページのどれかから noindex が外れる、またはメニュー・サイトマップ・`llms.txt`・既存のページに /pro/sns/ が載る
- 360px で、選択肢か見出しが横にはみ出す
- 載せる人・値・並び順が変わる（在籍者・所属の変更で説明できるものを除く）
- 未マージの work/ ブランチが、/pro/sns/ の生成のコードか、変える CSS の同じ規則を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1224-SNR-26.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 19ce6b40）: https://github.com/retroeater/mj-logs/tree/main/guide/19ce6b40

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/19ce6b40/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/19ce6b40/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/19ce6b40/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/19ce6b40/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/526f4e91.md
