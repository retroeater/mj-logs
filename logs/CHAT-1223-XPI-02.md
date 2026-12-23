# CHAT-1223-XPI-02

- 着手日時: 2026-12-23
- 対象issue: なし（手順1で起票する）
- ブランチ: work/1223-xpi-ego
- 着手時HEAD: 548232be052358970e599379ec191a0e713f5f93

## 指示

【Claude作成】Claude Code 向け指示：ryoei.pro・@retroeater・「平野良栄」に触れた X の投稿を毎朝取る（件数を測って作り、マージの前で止まる）
Chat-Ref: CHAT-1223-XPI-02
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1223-XPI-01 とは別のセッション・別の作業ブランチで、同時に動かしてよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-xpi-ego の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1223-xpi-ego を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
サイトの誤りの指摘や反響に早く気づくため、ryoei.pro・@retroeater・平野良栄に触れたほかの人の X の投稿を毎朝 X API で取り、朝の報告で読めるようにする。
決定（2026-12-23、平野さん）

* ryoei.pro に触れた投稿を朝の報告に出す。@retroeater・「平野良栄」等のエゴサーチも含める

前提（チャット側。平野さんの決定ではない）

* チャット側の判断:
   * 投稿の本文・投稿者・投稿の URL は、公開される所に出さない。 `actions/morning.md` は public の mj-logs にあり、相手は一般の個人なので、国家サイバー統括室・Claude 公式の節と同じ形で本文を載せない。morning.md には件数・取得の成否・run の URL だけを書き、中身は private の mj の Actions のジョブのログにだけ出す。朝の報告のチャットは mj を読み取りでつなぎ、REST でジョブのログを読む（2026-12-23 に、チャット側で run-daily のジョブ xcyber のログを読めた）
   * 作業ログ・issue・テストのデータにも、実際の投稿の本文・投稿者・URL を書かない（テストは作り物で書く）
   * 毎朝の `run-daily` で取る。今の仕組み（`scripts/fetch_cyber_forecast.py` とそのワークフロー）を使えるなら使い、新しいワークフローは足さない。この取得の失敗で、morning.md の7節・10〜12節を落とさない
   * 本人の投稿（from:retroeater）とリポストは除く。引用・返信は含める。複数の語に当たった投稿は1件にまとめる
   * 語の候補: `ryoei.pro`（本文の文字とリンク先の両方）、`@retroeater`、「平野良栄」、「平野 良栄」、「ヒラノリョウエイ」、「良栄プロ」。「平野プロ」は同じ姓の人が混ざる見込みなので、件数だけ測る
   * 費用の上限は定数で持ち、入力では上げられない形にする（今の持ち方と同じ）。仮の上限は1回 100件・$0.50
* 投稿の数は未確認。月の費用も、手順1で測るまで分からない
* マージすると毎月の費用が増えるので、件数と見込みを見て平野さんが決める

手順

1. 同じ目的の issue と未マージの work/ ブランチが無いことを確かめ、無ければ issue を1件起票して（関係: #689・#743）着手中のコメントを残す。X の公式の文書で検索の式の書き方を確かめ、作業ブランチの手動実行で語ごとの直近7日の件数を投稿数の API（Post counts）で測る（この試しの費用は合計 $0.10 まで）
2. 件数から式と取る期間を決めて実装する。dry-run を既定にし、作業ブランチで1回だけ実際に取り（$0.50 まで）、ジョブのログに投稿日時・投稿者・種類・本文・URL・当たった語が出ることと、目で見て関係の無い投稿の割合を確かめる。morning.md に件数・成否・run の URL だけが出て、本文・投稿者・投稿の URL が出ないことをテストで確かめる（確かめる対象を外すと落ちることも確かめる）
3. マージせずに止まり、次を報告する: 語ごとの7日の件数、関係の無い投稿の割合、1日あたりの件数と月の費用の見込み、採った式、morning.md の節の見本（件数の行だけ）、朝の報告のチャットがジョブのログを読む手順（ジョブ名と行の印）、ジョブのログに投稿の本文が残る期間と X の規約（消えた投稿の扱い）との関係

止まる条件

* 同じ目的の issue・未マージの work/ ブランチ、または他セッションの着手中コメントがある
* 件数を測る API が今の権限で呼べない（検索で全件を取って数える方法に切り替えず、報告する）
* 測った件数で、合計が1日 50件を超える見込み（実装の前に、語ごとの件数を書いて止まる）
* 公開の mj-logs に投稿の本文・投稿者・URL が写る経路を塞げない
* 未マージの work/ ブランチが、変えるファイルの同じ関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 外の API の一時的な接続の失敗は、失敗したジョブだけを1回再実行して success なら止まらない

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-XPI-02.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 548232be）: https://github.com/retroeater/mj-logs/tree/main/guide/548232be

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/548232be/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/548232be.md
