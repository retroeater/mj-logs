# CHAT-1220-SRV-75

- 着手日時: 2026-12-20
- 対象issue: #734
- ブランチ: work/1219-srv-img（CHAT-1219-SRV-70・73 の続き）
- 着手時HEAD: 9cef3bddbc

## 指示

【Claude作成】Claude Code 向け指示：画像3点の置き換え（CHAT-1219-SRV-70・73）を cloudflare へマージする（#734）
Chat-Ref: CHAT-1220-SRV-75
マージ: 承認済み（チャットで）
貼る時機: 平野さんが SRV-73 のプレビューを iPhone で確かめ、OK だったら
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/<識別子> の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。未マージの work/1219-srv-img を続けて使う（CHAT-1219-SRV-70・73 の変更をそのままマージするため）。`git merge-base --is-ancestor origin/cloudflare HEAD` が偽なら merge で取り込んでよい（rebase しない）。リモートに無ければ止まる（ローカルにあるときを含め手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

目的
CHAT-1219-SRV-70 で作り、SRV-73 で続けて判断待ちにした、画像3点（125_arr_hoso.png・avatar.svg・twitter.svg）の置き換えと各話の代わりの絵の取りこぼしの直しを、新しい変更を足さずに cloudflare へ入れる。
決定（2026-12-19〜20、平野さん）

* SRV-73 の判断（成績詳細の X のアイコンのホバー）: 今のまま（色を変えない。前の画像のアイコンもホバーで変わらなかったため）
* SRV-73 のプレビューを iPhone で確かめて OK。マージしてよい
* 受け持ちの外のファイルの確かめ（CHAT-1209-SRV-13 と同じ形）: 6つの系列がすべて「入れてよい」と返した（平野さん経由の伝言、2026-12-19〜20）。PRP（`generate_houou_pages.py`・`assets/league.js`）、LVP（live/）、SNU（最強戦、CHAT-1219-SNU-20）、RYO（成績詳細）、動画とタイトル戦（新しいチャットの CHAT-1220-VTR-01。受け持ちのチャットが動いていないため）

前提（チャット側。平野さんの決定ではない）

* 返事で頼まれた、マージの前に確かめること:
   * origin/cloudflare を取り込み直す。CHAT-1220-VTR-01 の見込みでは、衝突は live/ の生成物9・`sitemap-live.xml`・docs/decisions/site-review.md（末尾の節の足し合い）で、docs/notes/branch-operations.md「生成物を含む作業ブランチを取り込む・マージするとき」で解ける
   * 取り込んだ後に live_pages を作り直す（作り直さないと live/ の 10 ページに `img/avatar.svg` が残り、`test_player_parts` の2件が落ちる。衝突しない `live/tatsujin/4/f.html` も含む。VTR-01）
   * cloudflare に最強戦の生成物の変更が入っていたら、saikyo_pages を作り直す（SNU-20）。動画の4番組は、cloudflare 側に動画の生成物の変更が入っていたときだけ作り直す（VTR-01）。title/ は作り直さなくてよい
   * `git diff --name-only origin/cloudflare...origin/work/1103-ryo5` に `generate_rh_results_detail.py`・`img/twitter.svg` が出ないことを確かめる（RYO の条件。チャット側が 2026-12-20 に確かめて0件。出てもマージは止めず、ログに書く）
* 返事で出た直す点（この指示では直さない。新しい変更を足さないため、次の SRV の指示でドキュメントのみで直す）: docs/notes/video-study.md 15行目と docs/notes/title-pages.md 19行目の「代わりの絵（アバター）」の記述を、名前の頭の1字に合わせる（VTR-01）。`scripts/tests/js/suggest_pages.test.js` の 434 行の `dataset: { avatarFallback: '' }`（読む側が無くなった取り付け具。SNU-20）
* check-assets.yml は、取り込みの後に手順どおり実行する（SRV-70・73 の未確認の項目）

手順

1. #734 に着手のコメントを書く（本文・状態・ラベルは変えない）。work/1219-srv-img の HEAD が SRV-73 の報告の後に変わっていないか（報告の後のコミットがログだけか）を確かめる。CHAT-1219-SRV-73 のログの `## 報告` の状態の末尾に `/ 続き: CHAT-1220-SRV-75` を足す
2. origin/cloudflare を取り込み、上の「前提」の作り直しと確かめを行う。テスト（Python と node）をすべて流し、check-assets.yml を実行する。直していないページの撮り比べを SRV-70 と同じ方法でやり直す。上の「決定」を docs/decisions に記録する（SRV-73 の記録の節の後、ドキュメントのみ）
3. cloudflare へマージし、本番で、帰り道の一覧（読めないサムネイルが灰色の枠）・live の卓（写真の無い人が頭の1字）・成績詳細（X のアイコンが字の色）を確かめる。本番の反映が15分たっても確かめられなければ、判断待ちにせず「未確認の項目」に書いて完了にする。#734 に結果をコメントする

止まる条件

* #734 が閉じている、他セッションの着手中コメントがある
* work/1219-srv-img に、SRV-73 の報告の後にログのほかのコミットがある
* 取り込みの衝突が、上の「前提」に挙げたもののほかで出て、docs/notes/branch-operations.md の規則で解けない
* 取り込み・作り直しの後に、テストが1件でも通らない
* 撮り比べで、既知のノイズ（CHAT-1213-SRV-55 などのログのとおり）のほかの違いが出た
* 受け持ちの外のファイルの差分が、各系列に見てもらった差分（SRV-70 のログ「受け持ちの外のファイルと差分の要点（伝言用）」）から変わった（取り込みによる行番号のずれと、作り直した生成物は除く）
* cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

完了条件

* ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
* マージは冒頭の「マージ:」の行のとおり（止まる条件に当たったらマージしない）
* ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1220-SRV-75.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 023bc190）: https://github.com/retroeater/mj-logs/tree/main/guide/023bc190

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/023bc190/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/023bc190/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/023bc190/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/023bc190/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/023bc190/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/023bc190/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/023bc190.md
