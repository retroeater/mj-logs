# CHAT-1212-SRV-38

- 着手日時: 2026-12-12
- 対象issue: #734
- ブランチ: work/1211-srv
- 着手時HEAD: 627180b68d（work/1211-srv。origin/cloudflare e79fc99b2a を merge して着手）

## 指示

【Claude作成】Claude Code 向け指示：CHAT-1211-SRV-37 の続き（レビューの要修正を直し、/about/ に保存の段落を足し、駅データ.jp の段取りを調べてマージする）
Chat-Ref: CHAT-1212-SRV-38
マージ: 承認済み（チャットで）
作業ブランチ: クラウドセッションで実行する。未マージの work/1211-srv を続けて使う（CHAT-1211-SRV-37 の検索の直しを直してマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1211-srv を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1211-srv の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的

CHAT-1211-SRV-37 のレビューで出た要修正を直し、平野さんが iPhone で確かめたプレビューを cloudflare へマージする。あわせて、/about/ の「記録の扱い」にお気に入りなどの保存の段落を足し、log/ の駅名の読みに使う駅データ.jp の表をどう手に入れて渡すかを調べる。

### 決定（2026-12-11〜12、平野さん）

- SRV-37 のプレビューを iPhone で見て、マージしてよい（2026-12-12「よい」）
- SRV-37 の判断1（レビューの要修正2件）: 案A。次の指示で両方を直す。直すのは、scripts/regenerate.py の RUN_LAST に exam・study を足してコメントを直し、wayhome.py の `簡略化:` を実際に合わせること。もう1つは、最強戦で名簿を読む対象を careers() と latest_photos() の名前の和に広げ、テストを1本足すこと。提案4〜6も直す。regenerate.py は共有の部品なので、全ページを再生成して差分を確かめる
- SRV-37 の判断2（log/ の駅名の読みの出どころ）: 案A。平野さんが駅データ.jp に登録して表を手に入れ、Code に渡す
- SRV-37 の判断3（log/ の描く量）: 案B。今のままにし、P4 の基準の数（遅い端末で何ms以内）を決めたときに改めて見る
- お気に入りの保存の説明（TOP からの伝言、トップから外す注記）: /about/ の「記録の扱い」の節に1段落を足す（案A）。文面の案は次のとおり
  > お気に入り（★）と最近見た選手は、この端末のブラウザにだけ保存されます。ほかの端末には引き継がれず、ブラウザの閲覧データを消すと消えます。

### 前提（チャット側。平野さんの決定ではない）

- チャット側の判断: SRV-37 の判断4（saikyo/vs は search_match.js を読まず saikyo.js の playerKey で寄せた）は、挙動が同じなのでこのままにする。決定の文言との差として docs/decisions に1行残す
- /about/ の段落の文面は、実物で事実を確かめてから入れる（要確認）。サイトがブラウザに保存しているもの（`localStorage`・`sessionStorage`・Cookie）をリポジトリ全体から洗い出し、お気に入りと最近見た選手のほかに、利用者が気にしうるものがあるか、それらをサーバー（AI 検索の Worker を含む）へ送っているかを確かめる。2つのほかに保存しているもの・送っているものがあれば、段落を入れずに止まり、一覧を報告に書く（平野さんに文面を伺い直すため）
- 駅データ.jp の調べ（入れはしない）: 無料の表に駅名の読みがなの列があるか、サイトでの使い方の条件（出典の表示など）、平野さんの登録とダウンロードの手順、手に入れた表を Code に渡す方法の案（シートの新しいタブに貼る・セッションにファイルで渡す など、今の仕組みで読めるもの）。サイトが外から読めなければ、読めなかったことと、平野さんに見てもらう画面の URL を書く
- マージの後の自動再生成（regenerate-page.yml）では、再生成した系統（最強戦・動画の一覧4番組・log/・about/）のほかに、シート側の変更が反映されうる。マージの後の差分は、その範囲を見込んで確かめる

## 手順

1. 未マージの work/1211-srv を用意する（「作業ブランチ」の行のとおり）。docs/logs/CHAT-1211-SRV-37.md の `## 報告` の状態の末尾に ` / 続き: CHAT-1212-SRV-38` を足す（`## 指示` の欄は変えない）。ブラウザへの保存の洗い出しをして、前提の条件に当たれば止まる。
2. 要修正2件と提案4〜6を直し、/about/ に段落を足す。全ページを再生成し、`python3 -m unittest discover -s scripts/tests` と当たる JS のテストを回す。駅データ.jp を調べる。docs/decisions の分野のファイルに、この指示の決定を `## 2026-12-12（CHAT-1212-SRV-38）` の節で書く。
3. 確かめる: (a) 再生成の差分が、直したもの（最強戦・動画の一覧4番組・log/・about/）のほかに出ていない（出たら、どの系統で何が変わったかを書く）(b) SRV-37 の手順3 の (a) の表のうち、直した所の結果が変わっていない (c) /about/ の段落を明暗×390 で撮る (d) SRV-37 からの差分だけをサブエージェントに1回レビューさせる（docs/notes/self-review.md）。要修正が出たら、直さずに止まる。すべて満たしたら、CLAUDE.md「ブランチ運用」の手順で cloudflare へマージする。マージの後に、本番で saikyo/vs に「かつまた」と打って候補が出ることを確かめる。#734 にコメントする。`## 報告` の「判断が必要なこと」に、駅データ.jp の調べの結果と、平野さんにお願いする手順（リンク付き）を書く。

## 止まる条件

- 「指示」欄の末尾がこの指示文の末尾と一致しない。work/1211-srv がリモートに無い
- ブラウザへの保存・サーバーへの送りが、お気に入りと最近見た選手のほかにある（/about/ の段落を入れずに止まる）
- (a) で、見込みの外の系統に、シート側の変更では説明できない差分が出た。(d) で要修正が出た
- 再生成で、Sheets API の 429 などによりページが欠けた
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件

- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（ブラウザへの保存の洗い出しの結果、再生成の差分の範囲、駅データ.jp の調べ、マージした日時〈JST〉を含める）
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1212-SRV-38.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 8d2b7712）: https://github.com/retroeater/mj-logs/tree/main/guide/8d2b7712

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/8d2b7712/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/e79fc99b.md
