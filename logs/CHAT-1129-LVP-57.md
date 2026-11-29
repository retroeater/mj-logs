# CHAT-1129-LVP-57

- 着手日時: 2026-11-29
- 対象issue: #362
- ブランチ: work/1128-lvp-fix
- 着手時HEAD: 83a33a659

## 指示

【Claude作成】Claude Code 向け指示：LVP-56 の続き（対局者の表示を「5人までは全員、6人以上は4人＋ほか」に直し、cloudflare へマージして作り直す。番組の入口の絞り込みのバーを確かめる）
Chat-Ref: CHAT-1129-LVP-57
マージ: 承認済み（チャットで）
貼る時機: いつでも
共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/<識別子> → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1128-lvp-fix への push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。
作業ブランチ: クラウドセッションで実行する。CHAT-1128-LVP-56 の続きなので、リモートの work/1128-lvp-fix を使う（LVP-55・56 のログがある。マージ済みでないことを `git merge-base --is-ancestor origin/work/1128-lvp-fix origin/cloudflare` が偽であることで確かめる。真なら止まる）。origin/cloudflare を取り込んでから始める（手順は docs/notes/cloud-sessions.md「作業ブランチの用意」）
作業ブランチの片付け: 作業ブランチは削除しない。マージ済みなら cleanup-branches.yml が消す（docs/notes/cloud-sessions.md「ブランチの削除」）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
平野さんが LVP-56 のプレビューを見て、マージを認めた。あわせて、F（対局者を4人まで＋「ほか」）を、5人で打つ決勝があることに合わせて直す。直したうえで cloudflare へマージし、生成物を作り直す。

### 決定（2026-11-29、平野さん）
- LVP-56 の直し（A〜G・H・I・J）でマージしてよい
- F の対局者の表示を直す: **5人以下のときは全員の名前を出す。6人以上のときは4人＋「ほか」**。理由: 十段位決定戦・プロクイーン決定戦などは5人で打つ決勝がある。6人以上は A・B 卓などで8人の名前が並ぶ場合で、そのときは A 卓の全員（4人）を出すのがよい
- 作業ブランチの確かめ用の生成物（254b393f5）は戻し、マージの後に cloudflare で作り直す（前の指示と同じ）
- 番組の入口（wayhome/・mtsuku/・study/・exam/）に残る、#589 と同じ形の絞り込みのバーで、文字を大きくしたときの崩れが出るかを、このマージと一緒に確かめる（読むだけ。崩れていても直さずに報告する）

### 前提（チャット側。平野さんの決定ではない）
- `players_text()` は LVP-56 で段のカード（page_tile）と行（build_page_row）が共有している。新しい規則は両方に当てる（同じ live/ の中で揃える）。段のカードで5人の名前が入らず崩れるなら、止まる条件に当たる
- 6人以上のときに出す4人が A 卓の4人になるかは、`page.people("players")` の並びに依る。並びが卓の順になっているかを実物で確かめる（なっていなければ止まる条件）
- H の見出しの件数（`pages_by_player`）と検索の絞り込み（`data-players`）は、表示の人数と関係なく全員で数える今の形のまま（変えない）
- 番組の入口の確かめは、headless Chrome で文字を 200% にした（`font-size` を倍にするか、ズーム）375px と 1280px で、バーがはみ出す・重なる・隠れるかを見る。今ある道具だけを使う

## 手順
1. F の規則を直し、テスト（5人・6人・8人の場合）を足してテストを通す。docs/notes/live-page-design.md の該当の節と docs/decisions/live.md（LVP-57 の決定）を直す。作業ブランチで live/ を生成し、十段位決定戦かプロクイーン決定戦の5人の決勝の行・段のカードで5人が出ること、6人以上の行で A 卓の4人＋「ほか」が出ることを headless Chrome（375px と 1280px）で確かめ、結果をログの `## 経過` に書く
2. 確かめ用の生成物（254b393f5 と手順1の生成物）を戻し、cloudflare へマージして、cloudflare で live/ を作り直す（前の指示と同じ手順）。本番で、手順1の行・LVP-56 の J（検索欄の文言）が出ていることを確かめる（数ページまで、UA に `mj-internal`）。#362 にマージしたことをコメントする
3. 番組の入口の絞り込みのバーを確かめ、結果（ページ・幅・崩れの有無・スクショの名前）を表にしてログに書く。崩れがあれば、直すかの判断を「判断が必要なこと」に挙げる（issue は立てない）

## 止まる条件
- 他セッションの着手中コメントが #362 にあり、まだ終わっていない
- 段のカード（幅 160px）で5人の名前が入らず、行が崩れる・はみ出す（マージの前に止まり、スクショを付けて報告する）
- `page.people("players")` の並びが卓の順になっておらず、6人以上のときに A 卓の4人を出すには並べ替えが要る
- 未マージの work/ ブランチが今回の変更と同じ箇所を変えている、または取り込みで衝突する（`git branch -r --no-merged origin/cloudflare` の一覧から確かめる。work/1101-prp-pub の llms.txt のサイトマップの行と build_individual の近くは LVP-56 の前提のとおり止まる理由にしない）
- テスト・check-assets.yml が今回の変更で落ち、直せない（今回の変更と無関係な失敗は、原因を報告に書いて進めてよい。自分の変更で落ちると分かっているテストは直してよい）
- cloudflare への push が権限判定で拒否された（別の手段を試さずに止まる）

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- マージは冒頭の「マージ:」の行のとおり
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1129-LVP-57.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

- 着手前: 指示欄の末尾は指示文の最後の行と一致。同じ Chat-Ref のコミットなし。work/1128-lvp-fix は未マージ（`merge-base --is-ancestor` が偽）、origin/cloudflare は取り込み済み（差分なし）。#362 に他セッションの着手中なし。着手中コメントを書いた。未マージの work/ で live の生成・テスト・docs を変えるのは work/1101-prp-pub だけ（build_individual の近く。前提のとおり止まる理由にしない。players_text の近くは変えていない）。冒頭の雛形の行（Chat-Ref・マージ・貼る時機・共通手順）の欠けなし
- `page.people("players")` の並び（前提の確かめ）: 6人以上の行は 160件ほどあり、ほとんどが A・B 卓を続けて配信した8人（若獅子戦・WRC・WRC-R・RANWA のベスト16/8、日本シリーズの節など）。この8人はシートの「対局者」の並び（平野さんの入力、概要欄の順）で、Page.people は登場順のまま返す（並べ替えなし）。
  卓ごとのまとまりは、次の段に勝ち上がった人で確かめた: 若獅子戦11期 b16-a/b（前の4人から鳴海・山田、後ろの4人から吉澤・大原が b8 へ）、WRC 18期 b16-a/b・c/d、WRC-R 6期 b16-a/b などで、どれも前後の4人から2人ずつ勝ち上がり、4人ずつで卓に分かれている。
  前の4人が A 卓であることは、リポジトリにある卓の割り当てのデータ（wrcr/・jwrc/ の成績は予選だけ）では確かめられない。並べ替えが要る証拠も無いので、止まらずに進めた（「判断が必要なこと」に挙げる）
- F を直した（4160f71cf）: `players_text()` を「5人以下は全員、6人以上は先頭の4人＋ほか」に。上限は定数 `ALL_PLAYERS_SHOWN = 5`。テスト（4・5・6・8人）を足し、5人で「ほか」を期待していた2本を直した。テスト 2330件 OK。live-page-design.md（トップの行・段のカードの2か所）と decisions/live.md を直した
- 作業ブランチで live_pages を生成（run 46215473575、ed83d20d7、16ファイル 32行の入れ替え）。生成物: 十段戦43期・プロクイーン24期の決勝の行とカードが5人、若獅子戦11期 b16 の行が4人＋ほか、達人戦の6人も4人＋ほか
- プレビュー（Workers Builds 成功）で headless Chrome（375px・1280px、UA に mj-internal）:

| 確かめたこと | 375px | 1280px |
|---|---|---|
| 段のカード（第43期十段戦 十段位決定戦・第24期プロクイーン 決定戦）に5人 | 5人。160px の中で3行に折り返し、はみ出しなし（scrollWidth＝clientWidth＝160） | 同じ |
| トップの検索の行（第43期十段戦 十段位決定戦）に5人 | 5人（2行に折り返し） | 5人 |
| 6人以上の行（若獅子戦11期 ベスト16、トップと期のページ） | 先頭の4人＋ほか | 同じ |
| 横のはみ出し | なし | なし |

  スクショ（scratchpad の pw57/）: card-judan43-375.png・card-judan43-1280.png・row-judan43-375.png・row-judan43-1280.png・period-wakajishi11-375.png・period-wakajishi11-1280.png。カードは4人のとき2行、5人で3行になり、段の中でカードの高さがそろわないが、上端はそろっていて崩れ・はみ出しではないと判断した
- 気づいたこと: A 卓と B 卓のページが同じ8人の動画だけを持つとき、B 卓の行にも A 卓の4人が出る（若獅子戦11期 b16-b など）。LVP-56 から同じ（「判断が必要なこと」に挙げる）

## 報告

- 状態: 作業中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4f43e7bd）: https://github.com/retroeater/mj-logs/tree/main/guide/4f43e7bd

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4f43e7bd/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/6591c16c.md
