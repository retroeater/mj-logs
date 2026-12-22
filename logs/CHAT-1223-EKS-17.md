# CHAT-1223-EKS-17

- 着手日時: 2026-12-23
- 対象issue: #785
- ブランチ: work/1221-eks
- 着手時HEAD: c6b71d9917

## 指示

【Claude作成】Claude Code 向け指示：番組の見出しの丸い写真が Safari で名前の次の行に回るのを、改行を禁じる字（U+2060）で直し、WebKit でも測ってプレビューで止まる（#785、CHAT-1223-EKS-16 の続き）

Chat-Ref: CHAT-1223-EKS-17

マージ: 判断待ちで止まる

貼る時機: いつでも（CHAT-1223-EKS-16 は判断待ちで止まっている）

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1221-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1221-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1221-eks を続けて使う（CHAT-1223-EKS-16 が止めた #785 の直しに足すため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
番組の見出しの丸い写真が、Safari（WebKit）で名前の次の行に回るのを直す（#785 の (1)）。CHAT-1223-EKS-16 の「判断が必要なこと」の案 A を work/1221-eks に足し、プレビューで止まる。

### 決定（2026-12-23、平野さん）
- #785 の (1) は、EKS-16 の案 A（今の直しに加え、名前と丸の間に改行を禁じる字〈U+2060〉を置く）で直す

### 前提（チャット側。平野さんの決定ではない）
- チャット側の判断: 2026-12-23 03:25 の「iPhone の Safari で問題なし、マージ可」（EKS-16 の「決定」）は取り下げる。頼んだ3ページが、幅の広い iPhone では見出しが1行に収まり、確かめにならなかった（EKS-16 の見立て。チャット側がページを選び誤った）。実機の確かめは、この指示のプレビューでやり直す
- チャット側の判断: マージは事前に承認しない。Code が実装してプレビューで止まり、チャット側が画像を見て、平野さんが実機で見てから決める
- チャット側の判断: 合否の目安は EKS-16 の試しの値（WebKit・Chromium とも、360px・390px で丸が別の行のページ 0、名前の途中での折れ 0、はみ出し 0、リンク 44×44px、名前との間 8px）。届かないものがあっても止まらず、届かない理由と残るものを書く
- チャット側の判断: U+2060 を置く場所は Code が決めてよい（EKS-16 の試しは `</h1>` と写真のリンクの間）。見出し（`h1`）の読み上げ・写真のリンクの名前（`alt`・`aria-label`）・ページの題（`<title>`）・検索や共有に出る文字に U+2060 が入らない置き方にする。入るなら、どこに入るかを書いて止まる
- チャット側が実物で見たこと（`origin/work/1221-eks` c6b71d9917 と `origin/cloudflare`、2026-12-23 8時台）: 作業ブランチは cloudflare を取り込み済み（0739f388fe）で、その後 cloudflare が 93 コミット進んでいる。#785 は open、コメント 6 件。EKS-16 の画像は docs/logs/CHAT-1223-EKS-16/ にある
- EKS-16 の「未確認の項目」の、Actions から pbs.twimg.com の名前解決に失敗した件は、この指示では扱わない（再生成でまた起きたら、起きた回数とそのときの扱いを報告に書く）

## 手順
1. **前のログをつなぎ、案 A を入れる。** docs/logs/CHAT-1223-EKS-16.md の `## 報告` の状態の末尾に「 / 続き: CHAT-1223-EKS-17」を足す。#785 に他のセッションの着手中のコメントが無いことを確かめ、着手中のコメントを書く。その時点の `origin/cloudflare` を取り込む。案 A を実装し、検査を足す（CLAUDE.md「コード規約」の検査の決まり。直す前のコードで落ちることを確かめる）。同じ部品を使うページ（帰り道・Mつくの各話と一覧、ほかにあれば全部）を挙げ、再生成する（セッションに Sheets の鍵は無い。docs/notes/github-actions.md「ワークフローを手動実行するとき」）。
2. **WebKit と Chromium で測る。** 見出しの写真のある全ページを、EKS-16 と同じ測り方で、WebKitGTK と Chromium の両方で測る（360・375・390・393・402・430・440px。文字 200% は 360・390px）。丸が別の行のページ、名前の途中で折れるページ、はみ出し、リンクの矩形、名前との間を、直す前（cloudflare）・今の直し（EKS-16 の値）・案 A で並べる。あわせて、幅ごとに「案 A で見出しが2行になり、直す前は丸だけが次の行だったページ」の一覧を出す（平野さんの実機で見るページを、その iPhone の幅で選ぶため）。
3. **レビューして、プレビューで止まる。** CLAUDE.md「判断・作業の原則」のとおり新しい文脈のサブエージェントに差分をレビューさせる。WebKitGTK の 390px と 430px で、案 A の前後を並べた画像を docs/logs/CHAT-1223-EKS-17/ に置く（各幅で、丸が次の行だったページを2枚と、変わらないはずの Mつくのページを1枚）。docs/logs/CHAT-1223-EKS-16/ は消す。作業ブランチを push し、Workers Builds のプレビューができたことを確かめ（docs/notes/cloudflare.md「work/ ブランチのプレビュー」）、マージせずに止まる。結果を #785 にコメントで書く（本文・状態・ラベルは変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、#785 が closed、他のセッションの着手中のコメントがある
- 上の「前提」の事実が実物と食い違う（食い違いを書いて止まる。コミットの数・SHA・コメントの件数の違いは止まらない）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- 案 A で、名前の途中で折れるページ・はみ出すページ・丸が名前に重なるページが、文字 100% で1つでも出た（ページと幅を全部書いて止まる）
- U+2060 が、見出しの読み上げ・リンクの名前・`<title>`・JSON-LD・検索用のデータに入らないと置けない
- 未マージの work/ ブランチが、style.css の `.mj-video-hero-title`・`.mj-video-hero-event`・`.mj-video-player-*` の規則、scripts/lib/wayhome.py の `build_player_links_html()`・`player_photo_html()`、見出しを組み立てる生成スクリプトの同じ箇所を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
- テスト・検査（check-assets）が通らないまま、またはレビューの要修正が残ったままになる（プレビューで止まるときの報告に、通らないもの・残ったものを全部書く）
- 再生成の差分に、見出しの写真の部品（U+2060 と `span.mj-video-hero-event`）と、その時点のシートの変化・cloudflare 側の変更で説明できるもののほかが出た（種類と件数を全部書いて止まる。シートの変化だけだと確かめられた分は、成果物と別のコミットにして進めてよい）
- WebKitGTK が入らない・測れない（Chromium だけで進めず、測れた所までを書いて止まる。この指示の目的が WebKit での直りのため）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。手順2の表（ブラウザ×幅ごとの数とページの一覧）、U+2060 を置いた場所と読み上げ・題に入らないことの確かめ方、変わったページの種類と数、幅ごとの「実機で見るページ」の候補（ページのパスと見る点。URL は書かない）、画像のパスを書く
- マージは冒頭の「マージ:」の行のとおり（マージしない。作業ブランチの push まで）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-EKS-17.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj bbbc2f23）: https://github.com/retroeater/mj-logs/tree/main/guide/bbbc2f23

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/bbbc2f23/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/433ecbd6.md
