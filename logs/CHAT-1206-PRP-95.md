# CHAT-1206-PRP-95

- 着手日時: 2026-12-06
- 対象issue: なし
- ブランチ: work/1206-prp-birthplace
- 着手時HEAD: 4c1879651

## 指示

【Claude作成】Claude Code 向け指示：pro/ に出身地を出す（個別ページのチップとトップの絞り込みのカテゴリ、説明文）
Chat-Ref: CHAT-1206-PRP-95
マージ: 判断待ちで止まる
貼る時機: いつでも（CHAT-1205-PRP-94 は完了・マージ済み）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1206-prp-birthplace の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1206-prp-birthplace を使う。リモートに無ければ origin/cloudflare から作る。リモートにあってマージ済み（`git merge-base --is-ancestor origin/work/1206-prp-birthplace origin/cloudflare` が真）なら origin/cloudflare から作る（`checkout -B` は使わない。ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）。マージ済みでなければ止まる
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
ブック「R_選手」のシート「プロ」の「出身地」の列を pro/ で使う。個別ページの名前の面のチップと、トップの絞り込みのカテゴリに出身地を足し、説明文にも足す。マージはプレビューを平野さんが見てから（判断待ちで止まる）。

### 決定（2026-12-06、平野さん）
- 「プロ」の「出身地」の列は消さずに pro/ で表示する（07:42）
- 出し方は、個別ページのチップとトップの絞り込みの両方（07:43）: チップは2段目の最後（並びは 所属・入会期・誕生日・段位・性別・出身地）。押すと同じ値の選手に絞った一覧へ（ほかのチップと同じ動き）。トップの絞り込みのシートに「出身」のカテゴリを足す。説明文「…名前・所属・入会期・段位・性別・所属リーグ等で検索できます。」に出身地を足す
- 同じ洗い出し（CHAT-1205-PRP-94 の表）の #1 R_タイトル戦_成績のタブ「対局」と #2 R_タイトル戦_マスタのタブ「リーグ」は、平野さんが手で消す（コードは読んでいないので、この指示では何もしない）

### 前提（チャット側。平野さんの決定ではない）
- 出していなかった理由: 旧 jpml_pros は「所属／出身地」の列に出していた。2026-10-30 の決定（docs/decisions/pros.md「名簿の属性のうち個別ページに出すのは、所属（支部）・入会期・誕生日」）の元になったチャット側の案に出身地が入っておらず、「出さない」の決定の記録は無い（チャット側の調べ）
- 「プロ」の今の見出しは 登録名・ソートキー・出身地・鳳凰Ampai・桜花Ampai・最終更新・表示（docs/decisions/pros.md の 2026-10-12 の節。CHAT-1205-PRP-94 の実物の列数とは違うので要確認）。読み方は今の `scripts/lib/` の「プロ」の読み取り（見出しの名前で読む）に足す
- チップの文の案（チャット側の案）: 誕生日の「8/27生」にならい「北海道出身」の形。値が空の選手にはチップを出さない。値の形（「北海道」「東京都」「東京」など、都道府県の書き方のゆれ・国外）を実物で数え、ゆれがあれば直さずに一覧を報告に書く（シートを直すのは平野さん）
- 絞り込みのカテゴリの名前は「出身」、値の並びは件数の多い順か都道府県の順（チャット側の案。今の所属・段位のカテゴリの並びの決まりに合わせる）。カテゴリの一覧（B 案）の中の位置は、性別の次
- AI 検索（mj-ask）・`llms.txt`・構造化データへの出身地の追加は、この指示ではしない
- 説明文は画面の文・meta description・og:description の3か所（docs/decisions/pros.md の説明文の決定）

## 手順
1. 「プロ」の「出身地」を読み、値の件数と形（空の数・ゆれ）をログに表で書く。個別ページのチップ・トップの絞り込みのカテゴリ・説明文に出身地を足す（`scripts/generate_pro_pages.py`・`assets/pro.js`・必要なら `style.css`）。値を整える処理を足すなら `scripts/tests/` に検査を足す。docs/notes/pro-pages.md の該当の節を直す
2. 確かめ: テスト。pro/ を作り直して、差分が pro/ だけ（個別ページ・トップ・`search.json` など pro/ のデータ）であることを見る。headless Chromium で、白鳥翔・鈴木大介と出身地の空の選手1人の個別ページ、トップの絞り込みのシートで「出身」を開いたところ、出身のチップから来たトップ（絞り込み中の1行）を 360px・1280px、明るい・暗い配色で写し、ログのフォルダに残す。CLAUDE.md の自己レビュー（docs/notes/self-review.md）を行う
3. 作業ブランチの Workers Builds のプレビューの別名 URL（docs/notes/chat-side-operations.md「確認用 URL」。URL はログ・issue に書かず、ターミナルへの最終報告にだけ書く）で同じページが見えることを確かめ、判断待ちで止まる

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- 「プロ」に「出身地」の見出しが無い、または値がほとんど空（どちらも作らずに実物を報告する）
- 値のゆれを直さないと絞り込みが成り立たない（同じ県が別の値に分かれる）。作るのは進め、ゆれの一覧と直し方の案を報告に書く
- pro/ 以外のページの生成物が変わる
- テストが通らない（変更と無関係な失敗は、原因を報告に書いて止まらない）
- （未マージの work/ ブランチとの重なり）未マージの work/ ブランチが同じ行・関数・節を変えている（work/1205-top は docs/notes/pro-pages.md を変えている）。重なる対象だけ外して進め、外したものと理由を報告に書く。全部が重なるときだけ止まる

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり（判断待ちで止まる）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1206-PRP-95.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。origin/work/1206-prp-birthplace は無い → `git checkout -b work/1206-prp-birthplace origin/cloudflare`（4c1879651）

## 報告
- 状態: 作業中
- ブランチ: work/1206-prp-birthplace
- ログ: https://github.com/retroeater/mj/blob/work/1206-prp-birthplace/docs/logs/CHAT-1206-PRP-95.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 未
- issue: なし
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c187965）: https://github.com/retroeater/mj-logs/tree/main/guide/4c187965

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c187965/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c187965/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c187965/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c187965/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c187965/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c187965/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/846f456d.md
