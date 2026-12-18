# CHAT-1219-EKS-12

- 着手日時: 2026-12-19
- 対象issue: #779, #781
- ブランチ: work/1218-eks
- 着手時HEAD: 9ba7917c85

## 指示

【Claude作成】Claude Code 向け指示：絞り込みのシートの直し（#781）を取り下げて今の本番の形に戻し、検索の候補の直し（#779）だけを cloudflare へマージする

Chat-Ref: CHAT-1219-EKS-12

マージ: 承認済み（チャットで）

貼る時機: CHAT-1218-EKS-11 の完了または判断待ちの後

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1218-eks を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1218-eks の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。未マージの work/1218-eks を続けて使う（CHAT-1218-EKS-11 の直しの一部を取り下げてマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
CHAT-1218-EKS-11（判断待ち）の2つの直しのうち、検索の候補を本文の上に重ねて出す直し（#779）だけを本番に入れる。絞り込みのシートの高さをそろえる直し（#781）は、最初の面で下に大きな空きができるので取り下げ、今の本番の形に戻す。

### 決定（2026-12-19、平野さん）
- #779 の直し（EKS-11）を cloudflare へマージしてよい。#781 の直しは取り下げ、シートは今の本番の形に戻して、#781 は直さずに閉じる（プレビューと今の本番の画面を見比べたうえで。高さをそろえると最初の面でシートが画面の大半を覆い、下に 362〜550px の空きができる。面を替えたときに上端が動く点は残してよい）

### 前提（チャット側。平野さんの決定ではない）
- 知見 → 選んだ層 → 理由:

| 知見 | 選んだ層 | 理由 |
|---|---|---|
| 絞り込みのシートの高さを面によらずそろえると、値の少ない面で 362〜550px の空きができ、開いた瞬間に後ろの一覧がほとんど隠れる。上端の動きは、面を選んだ結果として起きる（EKS-01 の分類も「判断がつかない」） | ガイド文（docs/notes/design.md の「絞り込みのシートの高さ」の行を、平野さんの決定に合わせて置き換える） | 2026-12-18 に足した決まり（面を替えても上端が動かない高さにする）が、今日の決定と逆になった。決まりを残すと次の指示がまた高さをそろえる |

- チャット側の案（文面は追記先の書き方に合わせてよい）: design.md「3. 文字・寸法」の「絞り込みのシートの高さ」の行は、「面の中身の高さに合わせる（面を替えると上端が動いてよい。高さをそろえて値の少ない面に大きな空きを作らない）」の趣旨に置き換え、出典をこの指示の決定に替える。docs/new-page-checklist.md がこの行を指していれば、指す先の文言と食い違わないことを確かめる
- チャット側の判断: 「語を残して閉じると欄の下に 62〜68px の空きが残る」「確定で表が絞られる型（pro/・live/）は行が入れ替わる分のずれが残る」「calendar/ は外した」「ouka/・jwrc/・wrcr/ の players/ も同じ形に変わる」は、平野さんに伝えたうえでマージの承認を得た。この指示では直さない
- チャット側が実物で見たこと（2026-12-19 01時台）: REST の compare で work/1218-eks は cloudflare に対して ahead 8・behind 193。変わるファイルは assets/league.js・live.js・pro.js・saikyo.js・suggest.js・title.js、style.css・style.min.css、テスト4（live_status.test.js・suggest.test.js・suggest_pages.test.js・test_pro_pages.py）、docs 3。どのファイルのどの部分が #781 の直しかは見ていない（手順1で Code が分ける）。プレビュー（e8b4f1eb の check-run の版）で、houou/players/ の候補が説明文の上に重なって出ること、title/ のシートが最初の面でも画面の大半を覆うことを見た。#779・#781・#785 は open
- #779 は、マージの後に平野さんが iPhone で見てから閉じる（この指示では閉じない）

## 手順
1. **#781 の直しを取り下げる。** CHAT-1218-EKS-11 のログの `## 報告` の状態の末尾に ` / 続き: CHAT-1219-EKS-12` を足す（`## 指示` 欄は変えない）。`origin/cloudflare` を取り込み、EKS-11 の差分のうち #781（絞り込みのシートの高さ）のための変更だけを、コード・CSS・テストから取り下げる（コミットを戻せるなら戻す。#779 の直しと同じコミット・同じ関数に入っているなら、その部分だけを手で戻す）。取り下げた後、pro/・live/・title/ のシートの各面の矩形と開閉の動きが、取り込んだ後の `origin/cloudflare` の版と同じ（差 0px）であることを 390px・1280px で測る。#779 の直しが取り下げの後も効いていること（EKS-11 と同じ操作で、本文の動きが EKS-11 の「直した後」と同じ）を測り直す。
2. **design.md を直し、レビューを受けてマージする。** 上の「前提」の案で docs/notes/design.md の行を置き換え、この指示の「決定」を docs/decisions の分野のファイルに足す。テスト（`python3 -m unittest discover -s scripts/tests`・`node --test scripts/tests/js/*.test.js`）を回し、取り下げを含む最終の差分を新しい文脈のサブエージェントにレビューさせる（CLAUDE.md「判断・作業の原則」）。docs/notes/branch-operations.md「マージするとき」のとおりにマージし、マージの後の check-run と自動の再生成（regenerate-page.yml）の結果、本番の対象のページ（houou/players/・pro/・pro/compare/・live/・saikyo/vs/・houou/forecast/・ouka/players/）が作業ブランチの版になったことを確かめる（docs/notes/cloudflare.md「ビルド成否と本番の確認範囲（check-runs）」）。15分たっても本番が古いままなら、判断待ちにせず「未確認の項目」に回して完了にする。
3. **issue に書く。** #781 に、取り下げた理由（上の「決定」）と、測った空きの大きさ（EKS-11 のログの値）をコメントで書いて閉じる（「状況:」ラベルが付いていれば外す）。#779 に、マージしたこと・直した後の値・残るもの（上の「前提」の3行目の4点と、EKS-11 の報告の「未確認の項目」）・平野さんに実機で見てもらうページと操作をコメントで書く（閉じない。本文・ラベルは変えない）。

## 止まる条件
- 同じ Chat-Ref のコミットがある、CHAT-1218-EKS-11 のログが作業ブランチに無い、#779 か #781 が closed
- #781 の直しと #779 の直しが分けられない（同じ規則・同じ関数が両方に要る）。分けられない箇所を書いて、マージせずに止まる
- 取り下げた後に、シートの矩形・動きが `origin/cloudflare` の版と違う、#779 の本文の動きが EKS-11 の「直した後」より悪い、テストが通らない、レビューの要修正が残る（マージせずに止まり、値を全部書く）
- 取り込みで、EKS-11 が変えたファイルの同じ箇所に cloudflare 側の変更が入り、#779 の直しがその上で効かなくなった
- docs/notes/design.md の今の行が、上の「前提」に書いた行（2026-12-18、CHAT-1218-EKS-03 の出典の「絞り込みのシートの高さ」）と違う、または check-assets.yml の文書の上限・警告域に当たった
- マージの後の check-run か自動の再生成が失敗した（戻さずに止まり、状態を書く）
- 取り込みで衝突した: 両方の変更が両立する衝突（追記どうし・隣り合う行）は両方を残して解き、解いた後の該当箇所をログに引用する。それ以外は解かずに止まる（docs/notes/branch-operations.md が解き方を決めている衝突はそれに従う）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。取り下げた変更の一覧（ファイルと箇所）、取り下げの後の計測（シートと #779）、design.md の直した行の文面、レビューの結果、マージの範囲（SHA）、check-run と再生成の結果、本番の確かめ、閉じた issue、平野さんに実機（iPhone の Safari）で見てもらう本番のページと操作を書く
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1219-EKS-12.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj f14565db）: https://github.com/retroeater/mj-logs/tree/main/guide/f14565db

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/f14565db/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6d941f93.md
