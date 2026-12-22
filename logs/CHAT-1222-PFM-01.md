# CHAT-1222-PFM-01

- 着手日時: 2026-12-22
- 対象issue: #256（新規の issue は手順3で起票）
- ブランチ: work/1222-pfm
- 着手時HEAD: 183fb8427f

## 指示

【Claude作成】Claude Code 向け指示：/log/ の写真を小さい版にし、/live/ のトップの検索用の文字を HTML から別ファイルへ移す

Chat-Ref: CHAT-1222-PFM-01

マージ: 判断待ちで止まる

貼る時機: いつでも

共通手順: CLAUDE.md「Chat-Ref」「ブランチ運用」「作業ログ」節のとおり（識別子確認 → work/1222-pfm を用意〈手順は docs/notes/cloud-sessions.md「作業ブランチの用意」〉 → ログ先行push → 最終報告は状態と公開ログの URL の2行）。平野さんは、この指示のための作業ブランチ work/1222-pfm の作成と push を許可している（セッションに割り当てられた claude/… のブランチは使わない）。

作業ブランチ: クラウドセッションで実行する。work/1222-pfm を使う。用意と止まる場合は docs/notes/cloud-sessions.md「作業ブランチの用意」のとおり（`checkout -B` は使わない）

0. 着手前に、このログの「指示」欄の末尾が、この指示文の末尾（最後の行）と一致しているか確認し、一致しなければ作業せず報告する。

## 目的
重いページの転送量を減らし、表示を軽くする。対象は /log/ の写真と /live/ のトップの HTML の2つ。あわせて、採用された改善案の受け皿の issue を1件作る。

### 決定（2026-12-22、平野さん）
- パフォーマンス・体感速度の改善案20個のうち、案1〜14・17〜20 を採用、案15・16 は検討（採否は未定）。案の中身は手順3の表
- 最初の指示として、案1（/log/ の写真を小さい版にする）と案3（/live/ の検索用の文字 data-info を HTML から外す、#256）を進める

### 前提（チャット側。平野さんの決定ではない）
- 案2（/pro/ のトップの検索で描く行を絞る）は、この指示では扱わない。docs/decisions/pros.md の CHAT-1213-PRP-181 の節（行の数の上限は採らない）と食い違うのに、チャット側が案を出すときに示していなかった。置き換えるかを平野さんに伺っている。`assets/pro.js` は変えない
- 実物で見た場所は、origin/cloudflare 183fb842ea 前後のもの
- 案1:
  - 入口の写真は `scripts/generate_log_pages.py` 469行のあたり（`mj-log-card-photo`、160×90、今 30枚）、検索の結果の写真は `assets/log.js` の `photo(post)`（120×68、`post[POST.image]`）。どちらも `https://pbs.twimg.com/media/<名前>.jpg` をそのまま読む
  - /log/ の読み込み全体は 5,016,934 バイト（CHAT-1222-SRV-93 のログの 2-1 の表。大半が写真と見られる）
  - `scripts/convert_x_posts.py` の `photo_url()` が、同じ写真を `?name=small`（長い辺 680px）で取っている。160px の枠は3倍の画面で 480px なので足りる見込み
  - チャット側の判断: 小さくするのは読む URL だけで、シート・`log/search.json` の値は変えない。`photo_url()` と同じ規則（pbs.twimg.com の /media/ で、クエリの無い URL にだけ付ける）にする。Python の側で共通にできるならまとめてよい
- 案3:
  - `data-info` は `scripts/generate_live_pages.py` の `build_page_row()`（中身は `search_text()`）が出し、`assets/live.js` は `cards` を作る所の `card.dataset.info` だけで読む。`data-info` を使うほかのページ（帰り道など）は対象外
  - チャット側の計測（gzip -9）: `live/index.html` は 975行で 190,726 バイト、`data-info` を除くと 73,999 バイト。外した文字だけの JSON は 101,261 バイト
  - 絞り込み・`?player=`・`?staff=` は、行の `data-players` などを使い、`data-info` は使わない
  - チャット側の案（実物に合わせて変えてよい）: `live/search.json` に、行の href を鍵にして検索用の文字を持つ（並び順で合わせない。HTML と JSON の版がずれても別の行に当たらないため）。検索欄に触れたときに読み、`?q=`（と旧 `?name=`）付きで開いたとき・戻る（bfcache）で語があるときはすぐ読む
  - 読み終える前に打った語は、読み終えたら今の欄の語で描き直す。読み終えるまでは「該当する対局はありません」を出さない。読めなかったときは黙って0件にせず、次に触れたときに読み直せるようにする。文言が要るなら既存の「読めない」ときの文に合わせ、新しい文を作ったら報告に書く
  - docs/notes/live-page-design.md「2-8」の「埋め込みでトップが大きくなるのは了承済み（判断 LV-19）」は、検索用の文字については今回の決定で置き換わる。行そのものの埋め込みは今のまま
- どちらも、見え方と検索の結果は変えない

## 手順
1. **案1**: 生成と `assets/log.js` の両方で、小さい版を読む形にする。
   - 30枚について、直す前と後の写真のバイト数の合計と、実寸（幅×高さ）の最小を測る。セッションから pbs.twimg.com に届かなければ、測れなかったと「未確認の項目」に書いて進める（止まらない）
   - 小さい版が読めないときに、今と同じ代わりの表示（枠の灰色）になることを確かめる。クエリのある URL・ほかのホスト・空の値を変えないことを、検査に1本ずつ足す
2. **案3**: `data-info` を `live/index.html` から外し、別ファイルを生成して、検索欄で読む形にする。
   - 同じ生成物で、直す前と後の検索の結果（出る行の href の一覧）が一致することを確かめる。語は、漢字の名前・ひらがな・カタカナ・ローマ字・タイトル戦の名前・`2024-05`・`2024年5月`・空白区切りの2語・当たらない語を1つずつ以上
   - 次の場面を検査か実際のブラウザで確かめる: 読む前にすぐ打つ、遅い読み込み、読み込みの失敗と読み直し、`?q=` で開く、`?player=`・`?staff=` で開く、絞り込みとの重ね掛け、個別ページから戻る、欄を消す
   - 直す前と後の HTML の大きさ（そのまま・gzip・brotli）と、CPU を6倍遅くした 390px の画面での1字ごとの描き直しの時間を測る（200ms 以下。docs/notes/self-review.md の P4 の行）
   - 新しいファイルが `scripts/regenerate.py` の出力先・check-assets・定期の再生成のコミットの対象に入ることを確かめる
   - 関係する設計メモ（docs/notes/live-page-design.md「2-8」、docs/notes/log-page.md の写真の記述）を直す
3. **issue**: 同じ論点の issue をクローズ済みも含めて検索し、無ければ「パフォーマンス・体感速度の改善（2026-12-22 の採用分）」を起票する（ラベル「分野: パフォーマンス」「対象: 全ページ」）。本文に次の表と、`docs/notes/perf-baseline.md` への参照を書く。#256 には着手中のコメントと結果のコメントを書く（#256 は閉じない。ほかのページの `data-info` が残るため）

| 案 | 中身 | 採否 | 関係する issue・受け持ちの案（チャット側の案） |
|---|---|---|---|
| 1 | /log/ の写真を小さい版にする | 採用 | この指示 |
| 2 | /pro/ のトップの検索で、描く行を最初の60行に絞る | 採用（既決 CHAT-1213-PRP-181 の置き換えを確認中） | #752 の経過を参照 |
| 3 | /live/ の data-info を HTML から外す | 採用 | この指示、#256 |
| 4 | ページの重さに上限を設け、check-assets で警告する | 採用 | |
| 5 | CSS・JS に版の印を付け、長くキャッシュする | 採用 | #734 の段4（SRV） |
| 6 | JS を圧縮する | 採用（方式は CHAT-1222-SRV-93 の判断待ち） | #734 の段4（SRV） |
| 7 | 最初に見える写真だけ遅延読み込みを外す | 採用 | #261 |
| 8 | 写真の配信元へ先に接続する（preconnect） | 採用 | |
| 9 | 検索データを手の空いた時間に先読みする | 採用 | |
| 10 | 共通ナビの続けて待つ読み込みを減らす | 採用 | #280 |
| 11 | 押した瞬間の反応を全ページでそろえる | 採用 | #734 の段7。UI の改善案（系列 UIX）でも採用済みなので、そちらで行う |
| 12 | リンクに触れた時点で次のページを先読みする | 採用 | #105 |
| 13 | /log/ の検索データを分割する | 採用 | |
| 14 | /live/ の一覧を最初の60件だけ HTML に置く | 採用（案3の効果を見てから形を決める） | |
| 15 | /pro/ も同じ形にする | 検討 | SEO の確認が要る |
| 16 | ページ移動をなめらかにつなぐ（View Transitions） | 検討 | プレビューでの判断が要る |
| 17 | /saikyo/players/ の埋め込みデータを別ファイルにする | 採用 | |
| 18 | 実測値をページ別に記録する | 採用 | #262 |
| 19 | CSS をページの種類ごとに分ける | 採用（優先度は低い） | |
| 20 | 成績詳細の表のずれを直す | 採用（優先度は低い） | #593 |

4. 差分のレビュー（docs/notes/self-review.md）を受け、生成物を作業ブランチに入れ、check-assets を手動実行する。最終報告に確認用の URL を書く（ログ・issue には書かない）。
   - 直した所の画像（/log/ の入口と検索の結果、/live/ のトップと検索の結果。幅 390 と 1280）を `docs/logs/CHAT-1222-PFM-01/` に置く。人の名前と属性が並ぶ画像は置かない
   - 平野さんに iPhone で見てもらう操作と「正しいときに見える形」を、「判断が必要なこと」に書く

## 止まる条件
- 前提の場所・作りが実物と食い違い、目的どおりに直せない（行番号のずれや、案の形が実物に合わないだけなら止まらず、同じ目的の別の形を選んで報告に書く）
- 同じ論点の issue がある、または #256 に他セッションの着手中コメントがある
- 未マージの work/ ブランチが、`assets/live.js` の検索の部分・`assets/log.js` の `photo()`・`scripts/generate_live_pages.py` の `build_page_row()`・`scripts/generate_log_pages.py` の写真の行を変えている（同じファイルの別の箇所の変更では止まらず、ログに書く。重なる案だけ外して進め、外したものと理由を報告に書く。案1・案3の両方が重なるときだけ止まる）
- 直す前と後で検索の結果が1件でも食い違い、原因を直せない
- 1字ごとの描き直しが 200ms を超え、直す前より遅くなる
- 新しい依存・新しいワークフロー・CSP の変更が要る

## 完了条件
- ログの「## 報告」を CLAUDE.md「作業ログ」節のとおりに書いて push する
- 決定を docs/decisions の分野のファイルに足す（案の全体は site-review.md、案3 は live.md。CHAT-1213-PRP-181 の決定は書き換えない）
- マージは冒頭の「マージ:」の行のとおり（ログと決定だけは、CLAUDE.md「作業ログ」節のとおり cloudflare へ入れてよい）
- ターミナルへの最終報告は docs/logs/_template.md「ターミナルへ返す最終報告」の形（1行目に状態、2行目に https://github.com/retroeater/mj-logs/blob/main/logs/CHAT-1222-PFM-01.md?v=<SHA> だけ。確認用の URL の書き方は同じ節に従う）で書く

不明な点があれば、着手前に質問してください。この行が指示文の最後の行です。

## 経過

## 報告

- 状態: 対応中

<!-- guide-links -->
---

ガイド文書（この版を写した時点の最新、mj 43ce22eb）: https://github.com/retroeater/mj-logs/tree/main/guide/43ce22eb

- CLAUDE.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/CLAUDE.md
- docs/handover.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/handover.md
- docs/instruction-template.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/instruction-template.md
- docs/notes/chat-side-operations.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/chat-side-operations.md
- docs/notes/cloudflare.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/notes/cloudflare.md
- docs/decisions/README.md: https://github.com/retroeater/mj-logs/blob/main/guide/43ce22eb/docs/decisions/README.md
- 使用済みの Chat-Ref 識別子: https://github.com/retroeater/mj-logs/blob/main/chat-ids/43ce22eb.md
