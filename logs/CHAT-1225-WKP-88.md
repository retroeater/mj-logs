# CHAT-1225-WKP-88

- 着手日時: 2026-12-25
- 対象issue: #564
- ブランチ: work/1225-wkp
- 着手時HEAD: 752431c232

## 指示

【Claude作成】Claude Code 向け指示：番組のページの写真切れの知らせを、朝の SNS ブックの更新の後の再生成だけ失敗にし、ほかは注意の表示にする（#564）
Chat-Ref: CHAT-1225-WKP-88
マージ: 条件つき承認
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1225-wkp を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1225-wkp の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。work/1225-wkp を使う（origin/cloudflare から新しく作る）。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
選手が X の写真を変えると、次の朝の SNS ブックの更新で直るものまで再生成のジョブが失敗になり、本当の失敗が見分けにくい。自動で直る見込みのあるあいだは注意の表示にし、更新の後も直っていないときだけ失敗で知らせる。
決定（2026-12-25、平野さん）

* 番組のページの写真切れは、ふだんの再生成では失敗にせず、注意の表示だけにする。朝の SNS ブックの更新の後も直っていないときだけ、失敗として知らせる。昼間に切れた写真の知らせが翌朝になることは了解済み（docs/decisions/automation.md「2026-12-23（CHAT-1223-WKP-81、#564）」と、同じ日の wayhome.md・mtsuku.md・study.md の「ジョブは最後に失敗で終わらせ、今までどおり通知が届くようにする」を置き換える）
* CHAT-1224-WKP-87 は取り下げる（2026-12-24、平野さん。同じ直しが CHAT-1224-AUT-12 で入っていたため）

前提（チャット側。平野さんの決定ではない）

* 2026-12-25 の run-daily（51648749576）で、`live / regenerate / regenerate` が写真1人の 404 で失敗した。約2分後に終わった `sns / update` が新しい URL に直し、続く `sns / regenerate / regenerate`（全ページ）は成功した。12/24 のマージ後の再生成でも、CHAT-1224-YTA-07・YTA-08・KLD-01 のログに同じ失敗がある
* 失敗にしているのは `regenerate-page.yml` の段「写真が読めない人を報告」。`update-sns-book.yml` のジョブ `regenerate` は、毎朝の定期実行では SNS の更新の結果に関係なく全ページで動く
* チャット側の判断: `regenerate-page.yml` に、写真切れを失敗にするかの入力（既定は注意だけ）を足し、`update-sns-book.yml` のジョブ `regenerate` だけが失敗にする側を渡す。ほかによい形があれば Code が選んでよい
* チャット側の判断: 写真が無い人を頭の1字の丸で出すこと、写真を外す・残すの分け方、`dry_run` と `check` の扱いは変えない

手順

1. 前提を実物で確かめ（食い違えば止まる）、上の決定のとおりに直す。注意の表示の文面は、次の朝の SNS ブックの更新で直ることがあり、直らなければ朝に失敗で知らせることが分かるようにする。
2. 検査を直す・足す: 既定では写真切れがあってもジョブは成功で注意が出る／SNS ブックの更新の後の再生成では失敗になる／飛ばしたページなど、ほかの失敗の知らせは変わらない。直す前のコードで落ちることを確かめる。
3. 説明（docs/notes/github-actions.md・video-wayhome.md と、同じことを書いたほかの箇所）を直し、古い決定に置き換えの印を付ける。docs/logs/CHAT-1224-WKP-87.md の `## 報告` の状態を「取り下げ」に、「判断が必要なこと」を「なし（回答: 取り下げ）」に直す（書き方は docs/logs/_template.md）。

止まる条件

* 毎朝の定期実行で、SNS ブックの更新の後に番組のページを作り直さない場合がある（写真切れが誰にも知らされなくなる）
* 変えるファイルが `regenerate-page.yml`・`update-sns-book.yml`・`scripts/regenerate.py` の知らせの部分・`scripts/tests/`・`docs/` の外に出る（注釈の直しは除く）
* 朝の報告（`scripts/morning_report.py`）が、この段の名前や注釈の1行目を読んでいて、直すと読めなくなる
* 未マージの work/ ブランチが `regenerate-page.yml`・`update-sns-book.yml` の同じ段・ジョブを変えていて、試しに合わせると（`git merge-tree`）コードが衝突するか、検査が落ちる（自動で合わさって検査が通るなら止まらず、ログに書く。docs/decisions・docs/logs の追記どうしの衝突は数えない。試すのは実装の直後）
* 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ワークフローの変更の確かめを `.claude/rules/workflows.md` のとおりに行う。本物の写真切れが今は無くて手動実行で再現できなければ、段のスクリプトを写真切れの値で動かす検査で代え、その旨を書く
* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1225-WKP-88.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

### 着手前の確認

- 指示の末尾は一致。同じ Chat-Ref のコミット・識別子の重複なし。#564 は open。冒頭の雛形の行の欠けなし
- 前提は実物と合っていた
  - run 51648749576: `live / regenerate / regenerate` 失敗（04:07:16 JST）→ `sns / update` 成功（04:09:03）→ `sns / regenerate / regenerate`（全ページ）成功
  - `run-daily.yml` の `sns` は `!cancelled()` で動き、予約の起動なら mode=update。`update-sns-book.yml` の `regenerate` は、そのとき `update` の結果に関係なく全ページを作り直す。止まる条件の「作り直さない場合」は見つからなかった（ジョブの取り消し・30分の打ち切りを除く。前から同じ）
  - `morning_report.py` が読むのは段「飛ばしたページを報告」の名前と注釈だけで、写真の段は読まない
- 未マージのブランチで `regenerate-page.yml`・`update-sns-book.yml` を変えているものは無い。`work/1224-yta-pub` が `scripts/regenerate.py` の別の所を変えている（`git merge-tree` で自動で合わさる。衝突はこの指示で触らないファイルだけ）

### したこと

- `regenerate-page.yml`: 呼び出しの入力 `photo_fail`（既定偽）を足した。段「写真が読めない人を報告」は、偽・空（push・手動実行）なら警告の注釈でジョブは成功、真なら今までどおり失敗。`dry_run` は前と同じ
- `update-sns-book.yml`: ジョブ `regenerate` だけが `photo_fail: true` を渡す
- 警告の文面: 「X の写真が読めない人がいます: <名前と理由>」の後に「ページは止めずに生成しました（写真が無い人は名前の頭の1字の丸）。次の朝の SNS ブックの更新で直ることがあります。直らなければ、その後の再生成が失敗で知らせます。」
- 注釈: `scripts/regenerate.py`・`scripts/lib/wayhome.py` の説明を今の動きに合わせた（`wayhome.py` はコメントだけ）
- 文書: github-actions.md・video-wayhome.md・sns-book.md。decisions の automation・wayhome・mtsuku・study に置き換えの印
- docs/logs/CHAT-1224-WKP-87.md の状態を「取り下げ」に直した

### 検証

- `test_workflow_failures.py`: 段のスクリプトを写真切れの値で6通り動かす検査と、`photo_fail` を渡すのが1か所だけの検査は、直す前のワークフローで落ち、直した後は通る。飛ばしたページの知らせの検査は前後とも通る（変えていないことの見張り）
- 全テスト: Python 4,579件・JS 663件が通った
- 手動実行（作業ブランチ）
  - 番組のページの dry_run: run 51690615498 success。今は写真切れが無く、段は動かない。写真切れのときの動きは上の検査で代えた
  - 同じ dry_run の1回目（51690457455）は、ページ名の打ち間違いで failure
  - SNS ブックの更新 mode=check: run 51690460988 success（`photo_fail` を渡す形で起動できることの確かめ。`regenerate` は check では動かない）

### レビュー（作業の文脈を持たないサブエージェント、1往復）

| 指摘 | 扱い |
|---|---|
| 要修正: `scripts/lib/wayhome.py` の docstring に古い動きの説明が残っている | 直した（コメントだけ） |
| 提案: 失敗の文面に「SNS の更新が失敗していれば先にそちらを」を足す | 見送り（その朝は `sns / update` も失敗で見える） |

### 検査（check-assets.yml）の1回の失敗

- run 51690464686（5654d9861a）success → run 51690780870（wayhome.py のコメントを足した後）が `scripts/tests/js/sheet_back.test.js` の「menu: 今いるページの行は、足した分を戻してから同じページを読み直す」1件で failure → 同じコミットでやり直した run 51691168536 success
- この指示は JS を変えていない。手元では単独30回・8並列60回とも落ちず、再現できなかった。待ちの長さに左右される検査のたまの失敗と見ている（原因は確かめていない。検査は変えていない）

### マージ

- cloudflare を取り込んだ（衝突なし）後の検査: run 51691384492 success（f567f3b315）
- `check_before_merge.py merge` を通して push した。範囲 b3f92dbb90..f567f3b315
- マージで起動した再生成: run 51691631828 success（写真切れは無し）。本番の Workers Builds（mj・mj-ask）の check-run は success

## 報告

- 状態: 完了
- ブランチ: work/1225-wkp
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1225-WKP-88.md
- 比較URL: https://github.com/retroeater/mj/compare/b3f92dbb90...f567f3b315
- 確認用URL: なし（ページの見た目は変わらない）
- マージ: 済（f567f3b315）。写真切れは、ふだんの再生成では警告の注釈だけでジョブは成功、朝の SNS ブックの更新の後の全ページの再生成でも残っていればジョブが失敗して知らせる
- issue: #564（開いたまま）
- 判断が必要なこと: なし
- 未確認の項目:
  - 本物の写真切れでの動き。今は写真切れが無く、段のスクリプトを写真切れの値で動かす検査で代えた。次に誰かが X の写真を変えたとき、昼の再生成が成功のまま警告を出し、翌朝の `sns / regenerate / regenerate` まで直らなければ失敗になるかで分かる
  - この変更と関係の無い検査 `scripts/tests/js/sheet_back.test.js` の1件が、マージ前の検査で1回だけ落ちた（やり直しは成功、手元の90回では再現せず、原因は未調査）。また落ちるようなら調べる
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj dc43dfaf）: https://github.com/retroeater/mj-logs/tree/main/guide/dc43dfaf

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/dc43dfaf/docs/notes/chat-side-operations.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/752431c2.md
