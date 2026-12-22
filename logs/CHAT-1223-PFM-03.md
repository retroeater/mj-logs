# CHAT-1223-PFM-03

- 着手日時: 2026-12-23
- 対象issue: #798
- ブランチ: work/1223-pfm
- 着手時HEAD: 4c924aef30

## 指示

【Claude作成】Claude Code 向け指示：ページの重さに目安を設けて超えたら警告し、検索データの先読みを測って効くところに入れる

Chat-Ref: CHAT-1223-PFM-03

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1223-pfm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1223-pfm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1223-pfm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
パフォーマンスの改善案（#798）の案4・案9 を進める。案4 は、ページが知らないうちに重くなるのを早めに気づけるようにする。案9 は、検索欄に触れてから結果が出るまでの待ちを減らす。あわせて、2026-12-23 に決まったことを記録する。

### 決定（平野さん。日付のないものは 2026-12-23）
- 案4（ページの重さに上限を設け、check-assets で警告する）・案9（検索データを手の空いた時間に先読みする）は採用（2026-12-22、docs/decisions/site-review.md の CHAT-1222-PFM-01 の節）
- 案2（/pro/ のトップの検索で、描く行を絞る）は「直さない」。docs/decisions/pros.md の CHAT-1213-PRP-181 の決定をそのまま残す
- 案15（/pro/ の一覧も最初の60件だけ HTML に置く）は採らない。今のまま全員を HTML に置く
- 案5（版の印と長いキャッシュ）・案6（JS の圧縮）・案11（押した反応の統一）は SRV の系列が受け持つ。PFM では指示を出さない
- CHAT-1223-PFM-02 で本番に入れた /log/ と /live/ を iPhone で見て問題なし（/log/ の写真がぼやけない、/live/ で「十段戦」と打って行が出る、行を押して戻ると欄と行が残る、の3点への返事）

### 前提（チャット側。平野さんの決定ではない）
- 案2 を直さないので、/pro/ のトップの検索は「1字ごとの描き直しは 200ms 以下」（docs/notes/self-review.md の P4）の例外になる。チャット側の計測は、CPU 6倍・390px・1回で、1字目 712ms・全消し 816ms。平野さんが iPhone の実機で重さを気にならなかったことが 12/13 の決定の理由。例外であることと理由を、P4 の行から辿れる場所（docs/notes/pro-pages.md など）に1行書く。P4 の規則そのものは変えない
- 案15 を採らない理由としてチャット側が示したもの: 選手ページへのリンクが HTML から 1,000件以上減る、絞り込みと並べ替えに全員のデータが要る
- 案4 の形（チャット側の案。実物に合わせて変えてよい）:
  - `scripts/check_asset_limits.py` に、公開される HTML の大きさ（gzip -9）の検査を足す。目安を超えたら `::warning::` を出すだけで、失敗にはしない（終了コードを変えない）。Cloudflare の上限の判定（80% で警告・100% でエラー）とは分ける
  - 目安の値の案: ふつうのページは 30,000 バイト。今の時点で超えている4ページは個別の値にする

| ページ | 今の大きさ（gzip -9、origin/cloudflare 4508355200） | 目安の案 |
|---|---:|---:|
| pro/index.html | 99,079 | 115,000 |
| live/index.html | 74,010 | 85,000 |
| saikyo/vs/index.html | 67,555 | 78,000 |
| saikyo/players/index.html | 65,092 | 75,000 |
| ほかの全ページ（今の最大は index.html の 21,135、次が rh_results_detail.html の 18,299） | — | 30,000 |

  - 値は定数にまとめ、超えたときの文に「軽くするか、増えた理由を確かめて目安を上げる」と書く
  - 4,400 枚余りを毎回圧縮しないよう、元の大きさが目安以下のページは圧縮しない
  - `regenerate.py` も最後に `check_asset_limits.main()` を呼ぶので、毎日の再生成でも警告が出る。その警告が朝の報告などで見える所に届くかは（要確認）。届かなければ、新しい仕組みは足さずに報告に書く
- 案9 の形（チャット側の案）:
  - 候補は `title/`（`assets/title.js` の `load()` が欄の focus で `title/search.json` を読む。gzip 31,694 バイト）。ほかに `calendar/`・`quiz/`・`houou/` などの、欄に触れてから `pro/search.json`（56,334 バイト）などを読むページがあれば挙げる
  - 対象にしないもの: `live/search.json`（106,322 バイト。案3 で HTML を軽くした意味が無くなる）、`log/search.json`（237,969 バイト。案13 で分割してから考える）、開いたときに既に読んでいるページ（`pro/` のトップ）
  - 先に測り、効くページにだけ入れる。検索しない人にもデータを読ませることになるので、効き目が小さいなら入れないほうがよい
  - 入れる形の案: 読み込みが済んだ後の手の空いた時間に1回だけ読む。`requestIdleCallback` は iPhone の Safari に無いことがあるので、無いときの代わりの形を持つ。`navigator.connection.saveData` が真なら読まない。先読みの失敗では画面に何も出さず、欄に触れたときに今までどおり読み直す

## 手順
1. **案4**: 検査を足し、検査のテストを足す（目安ちょうど・1バイト超え・個別の値のあるページ・終了コードが変わらないこと）。実物で流して、今の全ページで警告が 0件であること、わざと目安を下げると警告が出ること、増えた所要の時間をログに書く。説明の文書（docs/notes/static-generation.md の `check_asset_limits.py` の項など）を直す
2. **案9**: 候補のページごとに、CPU を6倍遅く・下り 1.6Mbps・RTT 150ms・390px の条件で、欄に触れてすぐ1字打ってから候補か結果が出るまでの時間を、今の形と先読みした形で各5回以上測る。中央値で 200ms 以上縮むページにだけ先読みを入れ、縮まないページは入れずに値を報告に書く（どのページも縮まなければ、案9 は「入れない」を推奨として報告する）
   - 入れたページでは、最初の表示（LCP）と、読み込みの直後の操作が遅くならないことを確かめる
   - 先読みの途中で欄に触れても二重に読まないこと、先読みが失敗しても検索が使えることを、検査に足す
3. **記録**: 上の決定を docs/decisions（site-review.md。案2・案15 は pros.md にも）に書く。#798 の表を直す（案2「直さない」、案4・9 の状態、案5・6・11「SRV が受け持つ」、案15「採らない」）。#798 と #105・#261 などほかの issue は閉じない
4. 差分のレビュー（docs/notes/self-review.md）を受け、check-assets を作業ブランチで手動実行する。見た目は変えないので、画像は要らない

## 止まる条件
- 前提の場所・作りが実物と食い違い、目的どおりに直せない（行番号のずれや、案の形が実物に合わないだけなら止まらず、同じ目的の別の形を選んで報告に書く）
- #798 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、`scripts/check_asset_limits.py`、または `assets/title.js` の `load()`・focus の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる案だけ外して進め、外したものと理由を報告に書く。両方が重なるときだけ止まる）。work/1222-uix が `assets/title.js` を変えていることは分かっている（0件の文言とボタン）
- 目安の値が、今の実物で既に超えるページを含む（表の値と実物の差が 5% を超えるときは、値を変えずに報告する）
- 新しい依存・新しいワークフロー・CSP の変更・全ページの再生成が要る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する。「判断が必要なこと」に、案4 の目安の値と、案9 をどのページに入れたか（または入れないか）を、測った値を添えて書く
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけは、CLAUDE.md「作業ログ」節のとおり cloudflare へ入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1223-PFM-03.md?v=<SHA> だけ）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 4c924aef）: https://github.com/retroeater/mj-logs/tree/main/guide/4c924aef

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/4c924aef/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/52785d34.md
