# CHAT-1215-FCS-29

- 着手日時: 2026-12-15（JST）
- 対象issue: #758
- ブランチ: work/1215-fcs-pick

## 指示

【Claude作成】Claude Code 向け指示：選手を探すの欄を空にしても絞り込みを解くようにし、差分のレビューの後に work/1215-fcs-pick をマージする（#758）
Chat-Ref: CHAT-1215-FCS-29
マージ: 承認済み（チャットで。この指示文を貼ることが承認。2026-12-15、平野さん。下の止まる条件に当たらないときだけ）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1215-fcs-pick を続けて使う（CHAT-1215-FCS-28 の続きのため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1215-FCS-28 の判断待ちへの答え。「選手を探す」の欄の文字を全部消したときも絞り込みを解くようにし、レビューを受けていない直しを含めて差分のレビューを受けてから、work/1215-fcs-pick を cloudflare にマージする。
決定（2026-12-15、平野さん）

* FCS-28 の仮置き3つ（絞っている間のシートの見出し「<選手名>の期・リーグ」・`?name=` を残す・絞っている間の送りボタンの動き）はそのままでよい
* 欄の文字を × を使わずに全部消したときも、× と同じく絞り込みを解く（欄は空、シートは全部の期・リーグ、URL の name を外す。表はそのまま）
* マージの前に、自己レビューを受けていない直し（6396b2d83b）とこの指示の直しの差分だけのレビューを受ける
* `?name=` 付きの URL で players.json を読んでから初めの表を出す形（FCS-28 の報告）はそのままでよい（並べて読む形にしない）
* 平野さんが FCS-28 のプレビューを見たうえで、上を足してマージしてよい

前提（チャット側。平野さんの決定ではない）

* 「全部消した」は欄の値が空（空白だけを含む）になった時点とする。入力の途中で1文字ずつ消している間（空になる前）は絞り込みを保つ
* 告知の投稿（2026-12-15 18:00 の予定）より前にマージしてよい（告知動画は作らないので、docs/notes/page-announcement.md の告知の期間中の変更の決まりには当たらない）

手順

1. CHAT-1215-FCS-28 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1215-FCS-29` を足す。#758 に着手中のコメントを書く（本文・状態・ラベルは変えない）
2. 欄を空にしたときの解除を直し、テストを足す。6396b2d83b とこの直しの差分だけのレビューを1回受け、要修正があれば直す。docs/decisions/houou.md の FCS-28 の節に上の決定を足す
3. origin/cloudflare を取り込み、テストと公開対象の検査（check）を回し、プレビューで FCS-28 の報告の操作1〜5 と欄を空にする操作を 360px と 1280px で確かめる。止まる条件に当たらなければ cloudflare にマージし、本番で同じ操作を確かめて #758 に結果をコメントする（#758 は閉じない）

止まる条件

* #758 が Open でない、または他のセッションの着手中のコメントがある
* 差分のレビューで、直しても解けない要修正、または上の決定と食い違う要修正が出た（直さずに止まる）
* 生成物の差分が、昇降級予測のページとその部品のほかに及ぶ（想定外の行は全部ログに書く）。houou/ のほかのページの見た目・挙動が変わった
* テストが通らない、または公開対象の検査（check）が失敗した（報告の check の結果を必ず書く）
* マージの後に本番で、操作1〜5 か欄を空にする操作が期待どおりでない（cloudflare を戻す変更はせず、直ちに報告する）
* 未マージの work/ ブランチが、変えるファイルの同じ行・関数・節を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する（マージの SHA、レビューの結果、本番で確かめたことを書く）
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1215-FCS-29.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 識別子: `git log --all --grep "CHAT-1215-FCS-29"` は0件
- 作業ブランチ: `git fetch --prune` の後、origin/work/1215-fcs-pick はローカルと同じ 008ef8fc59（続けて使った。ログの先行 push 9422291057）
- 0章（指示欄の末尾）: 指示欄の最後の行は指示文の最後の行と一致
- 雛形の行: Chat-Ref・マージ・貼る時機・共通手順の4行とも有り（欠けなし）
- #758: state は open。最後のコメントは CHAT-1215-FCS-28 の結果（このセッション）で、他セッションの着手中なし。着手中のコメントを書いた（id 7719446042）
- CHAT-1215-FCS-28 のログの状態を「判断待ち / 続き: CHAT-1215-FCS-29」にした（6932e26a6c）
- 未マージの work/ ブランチ: 変えるファイル（assets/houou_forecast.js・assets/league.js・scripts/tests/js/forecast_pick.test.js・scripts/tests/js/fake_dom.js）を変えているブランチは無い

### 1. 欄を空にしたときの解除（af5339c7bf）

- `assets/league.js` の昇降級予測の分岐だけ: 欄の input で値が空（`trim()` で空。全角の空白を含む）になったら、× と同じく空の名前を渡す。共有の `assets/suggest.js` は変えていない
- `assets/houou_forecast.js` の `pick('')`: 絞っていなければ何もしない（欄を空にするたびに来るため）
- テスト: `forecast_pick.test.js` に1本（選んだ後、1文字消しても絞り込みは残る → 空〈'' と空白だけ〉で解ける・表はそのまま・URL の name が消える・シートは全部）。`node --test scripts/tests/js/*.test.js` pass 209・fail 0。直す前（9422291057）の league.js・houou_forecast.js では not ok
- docs/decisions/houou.md の FCS-28 の節に、この指示の決定を足した

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 3cf94f3d）: https://github.com/retroeater/mj-logs/tree/main/guide/3cf94f3d

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/3cf94f3d/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/473cd5f7.md
