# CHAT-1205-PRP-85

- 着手日時: 2026-12-05
- 対象issue: #645・#596・#547・#237
- ブランチ: work/1205-prp-retire
- 着手時HEAD: 5c8e9da8a

## 指示

【Claude作成】Claude Code 向け指示：旧 jpml_pros.html の退役（CHAT-1205-PRP-84）をマージし、#645・#596・#547・#237 を閉じる
Chat-Ref: CHAT-1205-PRP-85
マージ: 承認済み（チャットで。2026-12-05 18:14、平野さん「よい」）
貼る時機: いつでも（CHAT-1205-PRP-84 は判断待ちで止まっている。同じセッションに貼ってよい）
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → origin/cloudflare を起点に work/<識別子>〈手順は docs/notes/cloud-sessions.md〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1205-prp-retire の push と cloudflare へのマージを許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1205-prp-retire を続けて使う（CHAT-1205-PRP-84 の差分をマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1205-PRP-84 で作った旧「連盟プロ」`jpml_pros.html` の退役（#645）の差分を cloudflare へマージし、退役の日に閉じる issue を閉じる。

### 決定（2026-12-05、平野さん）
- CHAT-1205-PRP-84 の差分（work/1205-prp-retire。jpml_pros.html・jpml_pros.js・generate_jpml_pros.py・test_jpml_pros.py の削除、jpml_pros だけが使っていた関数・CSS の除去、YouTube の画像を引く関数の update_sns_book.py への移動、コメント・docs の直し）を cloudflare へマージしてよい（18:14）
- 退役の日に閉じる issue は #596・#547・#237（2026-12-03 の決定、docs/decisions/pros.md）と #645。#135 はこの指示では閉じない（閉じるか残すかは平野さんがまだ決めていない）

### 前提（チャット側。平野さんの決定ではない）
- CHAT-1205-PRP-84 の `## 報告`: 全ページの dry run の比べで生成物の差は「差分なし」。配信するページの見た目は変えていない。本番の /jpml_pros.html は Worker `mj-pros-redirect` が 301 している
- PRP-84 の「判断が必要なこと」の 4（work/1205-top と重なる5か所）・5（残した項目）・#135 は、この指示では扱わない（後で平野さんに聞く）
- マージの後の自動の再生成（push 検知の regenerate-page.yml）は、生成スクリプトを変えたので動く見込み。見込みは「配信するページの差なし」（sitemap の lastmod の揺れは除く）（要確認）

## 手順
1. CHAT-1205-PRP-84 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1205-PRP-85` を足す（`## 指示` 欄は変えない）。origin/cloudflare を取り込み（衝突したら下の止まる条件）、取り込んだ後に `python3 -m unittest discover -s scripts/tests`・`workers/pros-redirect/test/`・`python3 scripts/regenerate.py --list` を回し直す。取り込みで生成スクリプト・`scripts/lib/`・`style.css` に他の変更が入ったときは、PRP-84 と同じ全ページの dry run の比べ（作業ブランチの ref、比べは `origin/cloudflare`）をもう一度行う
2. CLAUDE.md「ブランチ運用」のとおり cloudflare へマージする。マージの後、本番の `https://ryoei.pro/jpml_pros.html` と `https://ryoei.pro/jpml_pros.html?name=白鳥翔` が 301 で pro/ のトップ・個別ページへ移ること（UA に mj-internal）と、push 検知の再生成の結果（変わったページの有無）を確かめる。15分で本番の反映・再生成が終わらなければ、判断待ちにせず「未確認の項目」に回して完了にする
3. #645・#596・#547・#237 を、PRP-84 の `## 報告` の「判断が必要なこと」の 2 のコメントの案（#645 の文と、#596・#547・#237 の「同上の文」）にマージの SHA を添えたコメントを付けて閉じる（`gh issue close`。「状況:」ラベルがあれば外す）。#135 には触らない（着手中のコメントを、閉じずに残すと決まるまで中断する旨のコメントにだけ直す）

スプレッドシートを読み書きする実行（ほかのセッションの分を含む）が無いことを見てから起動する。読み書きするかどうかは Code がワークフローとスクリプトで確かめる。

## 止まる条件
- origin/cloudflare の取り込みで衝突した: `docs/decisions/*.md`・`docs/logs/` の末尾の追記どうしと生成物は docs/notes/branch-operations.md のとおり解く。両方の変更が両立する衝突（追記どうし・隣り合う行）は、両方を残して解いてよい。解いた後の該当箇所をログに引用する。それ以外の衝突は解かずに止まる
- 取り込んだ後のテスト・dry run の比べで、PRP-84 に無かった失敗・差分が出た（変更と無関係な失敗は、原因を報告に書いて止まらない）
- マージの後、/jpml_pros.html が 301 でない（404・200 など）。issue は閉じずに止まる
- push 検知の再生成で、配信するページに差が出た（sitemap の lastmod の揺れは除く）。差分の一覧を報告に書き、issue は閉じずに止まる
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1205-PRP-85.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前の確認: 同じ Chat-Ref のコミット・ログは無し。`PRP` は同じセッションの続き。指示欄の末尾は指示文の最後の行と一致。雛形の行（Chat-Ref・マージ・貼る時機・共通手順）はそろっている。work/1205-prp-retire はリモートにあり、ローカルの HEAD と同じ（5c8e9da8a）
- 手順1: PRP-84 のログの `## 報告` の状態を「判断待ち / 続き: CHAT-1205-PRP-85」にした（`## 指示` 欄は無変更）。`git merge-base --is-ancestor origin/cloudflare HEAD` は真（origin/cloudflare は 65eac8235 のまま）で、取り込みは不要。dry run の比べのやり直しも不要（取り込みで入った変更が無い）。テストを回し直した: Python 2656 OK、`node --test 'workers/pros-redirect/test/*.test.mjs'` 7 pass、`regenerate.py --list` 31ページ。起動前に進行中・待ちの Actions の実行が無いことを確かめた
- 手順2: 再 fetch して祖先を確かめ、`git push origin work/1205-prp-retire:cloudflare`（65eac8235..ad0daefcc、09:16 UTC）
  - push 検知: 「ページの再生成」（run 47503430513）success・「サイトマップの lastmod の同期」（run 47503430515）success。どちらもコミットを足していない（`git log ad0daefcc..origin/cloudflare` は空）＝配信するページの差なし
  - check-runs（ad0daefcc）: Workers Builds: mj success（09:17:21Z）
  - 本番（UA mj-internal、09:20 UTC）: `/jpml_pros.html` → 301 `https://ryoei.pro/pro/`、`/jpml_pros.html?name=白鳥翔` → 301 `https://ryoei.pro/pro/sho.shiratori.23/`。あわせて `/style.css` に `pros_table` 0件、`/jpml_pros.js` は 404（新しい版が配信されている）。ブラウザでの見え方は確かめていない（見た目は変えていない）
- 手順3: #645・#596・#547・#237 に PRP-84 の案の文＋マージの SHA のコメントを付けて閉じた（completed）。#645 の「状況: 待ち」ラベルを外した（ほかの3件は「状況:」ラベル無し）。`gh issue close` はこの環境では使えない（porcelain が拒否される）ため、`gh api -X PATCH repos/retroeater/mj/issues/<n> -f state=closed` で閉じた。#135 は閉じず、着手中のコメントを「中断」の旨（件数0・CSP に外す行が無い・判断待ち）に書き換えた（「状況: 待ち」ラベルは残したまま）

### 報告から移した項目（CHAT-1221-ACF-61）

- 判断が必要なこと: PRP-84 の「判断が必要なこと」の 4（work/1205-top と重なる文書5か所）・5（残した項目: `final_counts()`・`pro_stats.fetch_sources()` の読む範囲・ワークフローのコメント2か所・`fetch_youtube_channels.py`）と #135 を閉じるか（指示どおりこの指示では扱っていない）

## 報告
- 状態: 完了
- ブランチ: work/1205-prp-retire
- ログ: https://github.com/retroeater/mj/blob/cloudflare/docs/logs/CHAT-1205-PRP-85.md
- 比較URL: なし
- 確認用URL: なし
- マージ: 済（cloudflare ad0daefcc。承認済み〈チャットで、2026-12-05 18:14〉）
- issue: #645・#596・#547・#237 を閉じた。#135 は開いたまま（中断のコメント）
- 判断が必要なこと: なし
- 未確認の項目: なし
- エラー: なし

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj ac3ea45f）: https://github.com/retroeater/mj-logs/tree/main/guide/ac3ea45f

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/ac3ea45f/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/2e6591c0.md
