# CHAT-1223-EKS-18

- 着手日時: 2026-12-23
- 対象issue: #785
- ブランチ: work/1221-eks
- 着手時HEAD: 1c2a1ac448

## 指示

【Claude作成】Claude Code 向け指示：番組の見出しの写真のリンクの直し（#785、work/1221-eks）を、cloudflare を取り込み全ページの再生成で確かめてからマージし、#785 を閉じる
Chat-Ref: CHAT-1223-EKS-18
マージ: 承認済み（チャットで）
貼る時機: いつでも（CHAT-1223-EKS-17 は判断待ちで止まっている）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1221-eks を続けて使う（CHAT-1223-EKS-17 の直しをマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
番組の見出しの写真のリンクの直し（#785。CHAT-1223-EKS-17 がプレビューで止めた work/1221-eks）を、その時点の `origin/cloudflare` を取り込み、全ページの再生成で差分を確かめたうえで cloudflare にマージし、#785 を閉じる。
決定（2026-12-23、平野さん）

* EKS-17 のプレビューを iPhone の Safari で見て OK（12:49 の申告。頼んだページは wayhome/fQnv5PivP30.html・wayhome/9drvti0iySM.html・wayhome/RVXat9zRycQ.html・wayhome/bD_I1lc9uZE.html・mtsuku/2FOsXsIqTAA.html。見る点は「見出しが2行になったページで、2行目が選手名＋丸」「Mつくは今までと同じ」。申告は「プレビューOK」の一言で、機種と、どのページが2行だったかは聞いていない）
* work/1221-eks を cloudflare にマージしてよい（13:47）

前提（チャット側。平野さんの決定ではない）

* チャット側の判断: #785 は、マージと本番の確かめの後に閉じる（本文の2点とも直り、WebKit・Chromium の計測と実機の確かめが済んだ）
* チャット側の判断: EKS-17 の「未確認の項目」の既知の制限（パソコンの Chrome で、丸の右の空きから左へドラッグしても名前を選べない）と、文字 200% で名前と丸が1行に入らないページで丸が次の行に回ることは、このまま残す（#785 を閉じるコメントに残ることとして書く）
* チャット側の判断: 「マージ可」の1行ではなく指示文にした。理由は、全ページの再生成での確かめと、#785 を閉じる手順が要るため
* チャット側が実物で見たこと（`origin/cloudflare` と `origin/work/1221-eks` 1c2a1ac448、2026-12-23 13時台。手元で試しにマージした結果）:
   * 作業ブランチは cloudflare より 20 コミット先・313 コミット後ろ
   * 衝突するのは docs/decisions/site-review.md だけ（両側が末尾に節を足した衝突。docs/notes/branch-operations.md の決まった解き方）。コードと生成物は衝突なしでマージされる
   * 作業ブランチの差分（生成物とログを除く）: scripts/lib/wayhome.py・scripts/generate_wayhome_episodes.py・style.css・style.min.css・検査4つ・docs/notes/video-wayhome.md・docs/decisions/site-review.md・sitemap-wayhome.xml・sitemap-mtsuku.xml
   * `git branch -r --no-merged origin/cloudflare` のうち、work/1204-prp-nenpyo・work/1221-top・work/1223-abt・work/1223-gmf・work/1223-uix-totop が style.css を変えている（同じ規則かは見ていない〈要確認〉）
   * #785 は open、コメント 8 件、「状況:」ラベルは付いていない
   * 確認用の画像は docs/logs/CHAT-1223-EKS-17/ にある（6枚）
* マージで動く自動処理の見込み: cloudflare への push で regenerate-page.yml が変更ファイルから対象を決めて再生成する（scripts/lib/wayhome.py・style.css が入るので、番組のページが対象になりうる）。その再生成には、この直しのほかに、その時点のシートの変化が混ざることがある
* GitHub Actions の使用量が多い月なので（朝のチャットからの伝言）、全ページの再生成は手順1の1回にまとめる。同じ確かめのための2回目は流さない（差分が出て直した後のやり直しは除く）

手順

1. 取り込んで、確かめ直す。 docs/logs/CHAT-1223-EKS-17.md の `## 報告` の状態の末尾に「 / 続き: CHAT-1223-EKS-18」を足す。#785 に他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く。`origin/cloudflare` を取り込み、衝突を解く。style.min.css を取り込んだ後の style.css から作り直す。CLAUDE.md「判断・作業の原則」の共有の関数を変えたときの決まりのとおり、全ページを再生成して差分を確かめる（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）。テストと検査（check-assets）をやり直す。取り込んだ後の「丸が別の行のページ数」（WebKitGTK と Chromium、360・390・430px、文字 100%）とリンクの矩形を、EKS-17 と同じ測り方で測る。
2. レビューして、マージする。 取り込みで変わった所（衝突を解いた文書、style.min.css、再生成の差分）を、CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントにレビューさせる。docs/logs/CHAT-1223-EKS-17/ を消す。冒頭の「マージ:」の行のとおりマージする。
3. 本番を確かめ、#785 を閉じる。 本番の wayhome/fQnv5PivP30.html を WebKitGTK の 390px で開き、「第20期女流桜花」の次の行に選手名と丸が並ぶことを確かめる（15分で本番が古いままなら、判断待ちにせず「未確認の項目」に回して進める）。#785 に結果（直した2点、WebKit・Chromium の前後の数、平野さんの実機の確かめ、残ること2点）をコメントして閉じる（「状況:」ラベルが付いていれば外す）。

止まる条件

* 同じ Chat-Ref のコミットがある、#785 が closed、他のセッションの着手中のコメントがある
* 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。コミットの数・SHA・コメントの件数の違いは止まらない）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* 取り込んだ後の計測で、丸が別の行のページが WebKitGTK か Chromium のどちらかで 0 でない、名前の途中での折れ・はみ出し・重なりが出た、またはリンクの矩形が 44×44px でない（EKS-17 の値と比べ、違いと理由を書いて止まる）
* 未マージの work/ ブランチが、style.css の `.mj-video-hero-title`・`.mj-video-hero-event`・`.mj-video-player-*`・`.mj-video-no-break` の規則、scripts/lib/wayhome.py の `build_player_links_html()`・`player_photo_html()`・`NO_BREAK_HTML`、見出しを組み立てる生成スクリプトの同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* テスト・検査（check-assets）が通らない、レビューの要修正が残った（生成物・画面を変えない要修正は直して docs/notes/self-review.md「収束」の上限内で再レビューしてよい。変えるものと上限超えは止まる）
* 全ページの再生成の差分に、見出しの写真の部品（U+2060 の span と `span.mj-video-hero-event`）と、その時点のシートの変化・cloudflare 側の変更で説明できるもののほかが出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）
* WebKitGTK が入らない・測れない（Chromium だけでマージせず、測れた所までを書いて止まる）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。取り込んだ後の計測の表、全ページの再生成の差分の種類と件数、マージの範囲、本番で見た結果、#785 の状態を書く
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-18.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 97f19706）: https://github.com/retroeater/mj-logs/tree/main/guide/97f19706

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/97f19706/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/97f19706.md
